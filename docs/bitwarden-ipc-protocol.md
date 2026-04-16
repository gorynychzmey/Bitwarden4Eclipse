# Bitwarden Desktop IPC Protocol - Complete Reference

Research based on analysis of the [bitwarden/clients](https://github.com/bitwarden/clients) repository (main branch, April 2026).

## 1. Transport Layer

### Named Pipe / Unix Socket Path

The IPC server is created with endpoint name `"bw"` via `ipc.NativeIpcServer.listen("bw", callback)`.

**Path resolution** (from `apps/desktop/desktop_native/core/src/ipc/mod.rs`):

- **Windows**: `\\.\pipe\{HASH}.s.bw`
  - `HASH` = URL-safe Base64 (no padding) of SHA-256 of the user's home directory path
  - Example: if home is `C:\Users\alice`, the pipe name is `\\.\pipe\<base64_sha256_of_home>.s.bw`

- **macOS** (unsandboxed): `~/Library/Application Support/com.bitwarden.desktop/desktop.sock`
  - (sandboxed): Uses App Group directory: `/Users/<user>/Library/Group Containers/LTZ2PFU5D6.com.bitwarden.desktop/desktop.sock`

- **Linux**: `~/.cache/com.bitwarden.desktop/desktop.sock`

Source: [`apps/desktop/desktop_native/core/src/ipc/mod.rs`](https://github.com/bitwarden/clients/blob/main/apps/desktop/desktop_native/core/src/ipc/mod.rs)

### Framing Protocol

Messages are framed using **length-delimited codec** with **native endian** byte order:

```rust
fn internal_ipc_codec<T: AsyncRead + AsyncWrite>(inner: T) -> Framed<T, LengthDelimitedCodec> {
    LengthDelimitedCodec::builder()
        .max_frame_length(NATIVE_MESSAGING_BUFFER_SIZE)  // 1MB = 1024 * 1024
        .native_endian()
        .new_framed(inner)
}
```

This means each message is preceded by a **4-byte length prefix in native endian** (little-endian on x86/x64), followed by the JSON payload as UTF-8 bytes.

**Maximum message size**: 1,048,576 bytes (1 MB).

Source: [`apps/desktop/desktop_native/core/src/ipc/mod.rs`](https://github.com/bitwarden/clients/blob/main/apps/desktop/desktop_native/core/src/ipc/mod.rs)

### Connection Lifecycle

When a client connects/disconnects, the Rust server emits `Connected`/`Disconnected` messages internally. When a `Message` type is received, it is parsed as JSON and forwarded to the Electron renderer process via `webContents.send("nativeMessaging", msgJson)`.

Source: [`apps/desktop/src/main/native-messaging.main.ts`](https://github.com/bitwarden/clients/blob/main/apps/desktop/src/main/native-messaging.main.ts)

## 2. Protocol Routing

The renderer-side `NativeMessagingService` dispatches messages based on the presence of a `version` field:

```typescript
private async messageHandler(msg: LegacyMessageWrapper | Message) {
    const outerMessage = msg as Message;
    if (outerMessage.version) {
        // DuckDuckGo protocol (new protocol with bw-handshake)
        await this.duckduckgoMessageHandler.handleMessage(outerMessage);
    } else {
        // Legacy browser extension protocol (setupEncryption)
        await this.biometricMessageHandler.handleMessage(msg as LegacyMessageWrapper);
    }
}
```

Source: [`apps/desktop/src/services/native-messaging.service.ts`](https://github.com/bitwarden/clients/blob/main/apps/desktop/src/services/native-messaging.service.ts)

## 3. DDG Protocol - Message Types

### Common Fields (MessageCommon)

All messages include:
```typescript
interface MessageCommon {
    version: number;     // Must be 1 (NativeMessagingVersion.Latest = 1)
    messageId: string;   // Unique identifier for request/response correlation
}
```

Source: [`apps/desktop/src/models/native-messaging/message-common.ts`](https://github.com/bitwarden/clients/blob/main/apps/desktop/src/models/native-messaging/message-common.ts)

### UnencryptedMessage (handshake only)

```typescript
type UnencryptedMessage = MessageCommon & {
    command: "bw-handshake";
    payload: {
        publicKey: string;         // Base64-encoded RSA-2048 public key (SPKI/DER format)
        applicationName: string;   // Display name shown in approval dialog (e.g. "DuckDuckGo")
    };
};
```

Source: [`apps/desktop/src/models/native-messaging/unencrypted-message.ts`](https://github.com/bitwarden/clients/blob/main/apps/desktop/src/models/native-messaging/unencrypted-message.ts)

### EncryptedMessage (post-handshake)

```typescript
type EncryptedMessage = MessageCommon & {
    encryptedCommand: EncString;  // Serialized as "2.B64IV|B64DATA|B64MAC"
    // Decrypts to a DecryptedCommandData object
};

type DecryptedCommandData = {
    command: EncryptedCommand;   // "bw-status" | "bw-credential-retrieval" | etc.
    payload?: any;               // Command-specific payload
};
```

Source: [`apps/desktop/src/models/native-messaging/encrypted-message.ts`](https://github.com/bitwarden/clients/blob/main/apps/desktop/src/models/native-messaging/encrypted-message.ts)

### Available Encrypted Commands

```typescript
type EncryptedCommand =
    | "bw-status"
    | "bw-credential-retrieval"
    | "bw-credential-create"
    | "bw-credential-update"
    | "bw-generate-password";
```

Source: [`apps/desktop/src/models/native-messaging/encrypted-command.ts`](https://github.com/bitwarden/clients/blob/main/apps/desktop/src/models/native-messaging/encrypted-command.ts)

## 4. Handshake Flow (`bw-handshake`)

### Step 1: Client sends handshake request

```json
{
    "version": 1,
    "messageId": "<unique-id>",
    "command": "bw-handshake",
    "payload": {
        "publicKey": "<base64-encoded-RSA-2048-public-key>",
        "applicationName": "MyApp"
    }
}
```

### Step 2: Desktop app processes handshake

The `DuckDuckGoMessageHandlerService.handleDecryptedMessage()` method:

1. Validates `publicKey` is present
2. **Optionally shows approval dialog** - If `desktopAutofillSettingsService` has DuckDuckGo native integration enabled, it shows a `VerifyNativeMessagingDialogComponent` asking the user to approve the connection, displaying the `applicationName`
3. **Generates a 64-byte random shared secret**: `cryptoFunctionService.randomBytes(64)`
4. **Creates a SymmetricCryptoKey** from those 64 bytes:
   - First 32 bytes = AES-256-CBC encryption key
   - Last 32 bytes = HMAC-SHA256 authentication key
5. **RSA-encrypts the shared secret** using the client's public key:
   ```typescript
   const encryptedSecret = await cryptoFunctionService.rsaEncrypt(
       secret,           // 64 random bytes
       remotePublicKey,   // decoded from base64
       "sha1"            // RSA-OAEP with SHA-1 hash
   );
   ```
6. **Persists the shared key** via `stateService.setDuckDuckGoSharedKey(sharedKeyB64)`
7. **Sends success response**

Source: [`apps/desktop/src/services/duckduckgo-message-handler.service.ts`](https://github.com/bitwarden/clients/blob/main/apps/desktop/src/services/duckduckgo-message-handler.service.ts)

### Step 3: Desktop sends handshake response

**Success response** (`UnencryptedMessageResponse`):
```json
{
    "version": 1,
    "messageId": "<same-message-id-from-request>",
    "payload": {
        "status": "success",
        "sharedKey": "<base64-encoded-RSA-OAEP-SHA1-encrypted-64-byte-secret>"
    }
}
```

**Error responses**:
```json
{
    "version": 1,
    "messageId": "<message-id>",
    "payload": {
        "error": "canceled"
    }
}
```

Possible error values: `"canceled"` | `"locked"` | `"cannot-decrypt"` | `"version-discrepancy"`

Source: [`apps/desktop/src/models/native-messaging/unencrypted-message-response.ts`](https://github.com/bitwarden/clients/blob/main/apps/desktop/src/models/native-messaging/unencrypted-message-response.ts)

### Step 4: Client decrypts shared key

The client RSA-decrypts `sharedKey` with its private key to obtain the 64-byte shared secret. This becomes the symmetric key for all subsequent communication.

## 5. Message Encryption (Post-Handshake)

### Encryption Algorithm

**AES-256-CBC with HMAC-SHA256** (Bitwarden EncryptionType = 2, `AesCbc256_HmacSha256_B64`)

### Key Derivation

The 64-byte shared secret is split directly (no HKDF):
- **Bytes 0-31**: AES-256-CBC encryption key (256-bit)
- **Bytes 32-63**: HMAC-SHA256 authentication key (256-bit)

### EncString Format

Serialized as a string: `"2.B64IV|B64DATA|B64MAC"`

Where:
- `2` = EncryptionType.AesCbc256_HmacSha256_B64
- `B64IV` = Base64-encoded 16-byte random IV
- `B64DATA` = Base64-encoded AES-256-CBC ciphertext
- `B64MAC` = Base64-encoded HMAC-SHA256 over (IV + ciphertext)

### Encryption Process (Bitwarden standard)

1. Generate random 16-byte IV
2. Encrypt plaintext with AES-256-CBC using the encryption key and IV (PKCS7 padding)
3. Compute HMAC-SHA256 over `IV || ciphertext` using the authentication key
4. Serialize as `"2." + base64(IV) + "|" + base64(ciphertext) + "|" + base64(MAC)`

### DuckDuckGo Padding Quirk

**Important**: DuckDuckGo's client implementation does NOT use PKCS7 padding. Instead, it fills the last CBC block with null bytes. This is handled on the Bitwarden side by the `DANGEROUS_aesDecryptDuckDuckGoNoPaddingAes256CbcHmac` function which strips trailing null bytes after decryption.

For a **non-DuckDuckGo** client, you should use standard PKCS7 padding (the Bitwarden standard `encryptService.encryptString` and `encryptService.decryptString` use PKCS7). The desktop app first tries the DuckDuckGo no-padding decrypt; if implementing a new client, use standard PKCS7 and the standard decrypt path will work.

Source: [`libs/common/src/key-management/crypto/dangerous/dangerous_duckduckgo_crypto.ts`](https://github.com/bitwarden/clients/blob/main/libs/common/src/key-management/crypto/dangerous/dangerous_duckduckgo_crypto.ts)

### Sending Encrypted Commands (Client -> Desktop)

```json
{
    "version": 1,
    "messageId": "<unique-id>",
    "encryptedCommand": "2.B64IV|B64DATA|B64MAC"
}
```

Where `encryptedCommand` decrypts to:
```json
{
    "command": "bw-credential-retrieval",
    "payload": { ... }
}
```

### Receiving Encrypted Responses (Desktop -> Client)

**Success (encrypted)**:
```json
{
    "version": 1,
    "messageId": "<same-message-id>",
    "encryptedPayload": "2.B64IV|B64DATA|B64MAC"
}
```

Where `encryptedPayload` decrypts to the command's response data (JSON).

**Error (unencrypted)**:
```json
{
    "version": 1,
    "messageId": "<message-id>",
    "payload": {
        "error": "cannot-decrypt"
    }
}
```

Source: [`apps/desktop/src/models/native-messaging/encrypted-message-response.ts`](https://github.com/bitwarden/clients/blob/main/apps/desktop/src/models/native-messaging/encrypted-message-response.ts)

## 6. Command Details

### `bw-status`

**Request payload**: None (empty/null)

**Response** (array of `AccountStatusResponse`):
```json
[
    {
        "id": "<user-uuid>",
        "email": "user@example.com",
        "status": "unlocked",
        "active": true
    },
    {
        "id": "<another-user-uuid>",
        "email": "other@example.com",
        "status": "locked",
        "active": false
    }
]
```

- `status`: `"locked"` or `"unlocked"`
- `active`: whether this is the currently active user

Source: [`apps/desktop/src/services/encrypted-message-handler.service.ts`](https://github.com/bitwarden/clients/blob/main/apps/desktop/src/services/encrypted-message-handler.service.ts)

### `bw-credential-retrieval`

**Request payload** (`CredentialRetrievePayload`):
```json
{
    "userId": "<user-uuid>",
    "uri": "https://example.com"
}
```

**Response** (array of `CipherResponse`):
```json
[
    {
        "userId": "<user-uuid>",
        "credentialId": "<cipher-uuid>",
        "userName": "myusername",
        "password": "mypassword",
        "name": "Example Login"
    }
]
```

The search uses `cipherService.getAllDecryptedForUrl(payload.uri, activeUserId)` which performs URI-matching against the cipher's login URIs. Results are sorted by last-used-then-name.

**Error responses**:
- If `payload.uri` is null: returns empty array `[]`
- If the specified `userId` is not the active user: returns `{ "error": "not-active-user" }`
- If the user is not authenticated/unlocked: returns `{ "error": "locked" }`

Source: [`apps/desktop/src/models/native-messaging/encrypted-message-payloads/credential-retrieve-payload.ts`](https://github.com/bitwarden/clients/blob/main/apps/desktop/src/models/native-messaging/encrypted-message-payloads/credential-retrieve-payload.ts)

### `bw-credential-create`

**Request payload** (`CredentialCreatePayload`):
```json
{
    "userId": "<user-uuid>",
    "userName": "newuser",
    "password": "newpassword",
    "name": "New Login",
    "uri": "https://example.com"
}
```

**Response**: `{ "status": "success" }` or `{ "status": "failure" }`

Note: Personal vault export policy is checked; if disabled, credential creation fails.

### `bw-credential-update`

**Request payload** (`CredentialUpdatePayload`):
```json
{
    "userId": "<user-uuid>",
    "userName": "updateduser",
    "password": "updatedpassword",
    "name": "Updated Login",
    "uri": "https://example.com",
    "credentialId": "<cipher-uuid>"
}
```

**Response**: `{ "status": "success" }` or `{ "status": "failure" }`

### `bw-generate-password`

**Request payload** (`PasswordGeneratePayload`):
```json
{
    "userId": "<user-uuid>"
}
```

**Response** (`GenerateResponse`):
```json
{
    "password": "g3n3r4t3d-P@ssw0rd!"
}
```

## 7. Connection Approval

The approval flow for the DuckDuckGo protocol is simpler than the legacy browser extension protocol:

1. When `bw-handshake` is received, the desktop app checks if DDG native integration is enabled
2. If enabled, it shows a `VerifyNativeMessagingDialogComponent` dialog to the user
3. The dialog displays the `applicationName` from the handshake payload
4. User can approve or deny
5. If denied, a `"canceled"` error response is sent
6. If approved, the handshake proceeds with key exchange

**No fingerprint verification** is used in the DDG protocol (unlike the legacy browser extension protocol which uses fingerprint-based verification).

Source: [`apps/desktop/src/app/components/verify-native-messaging-dialog.component.ts`](https://github.com/bitwarden/clients/blob/main/apps/desktop/src/app/components/verify-native-messaging-dialog.component.ts)

## 8. Legacy Browser Extension Protocol (for reference)

The legacy protocol (used by the browser extension) differs:
- Messages are wrapped in `LegacyMessageWrapper` with `{ appId: string, message: LegacyMessage | EncString }`
- Handshake uses `setupEncryption` command instead of `bw-handshake`
- Uses RSA public key exchange similar to DDG but with `appId`-based connection tracking
- Supports fingerprint verification via `BrowserSyncVerificationDialogComponent`
- Stores per-app session secrets in ephemeral store (keyed by `appId`)

## 9. Complete Flow Example

### Handshake

```
Client                                          Desktop
  |                                                |
  |-- Connect to named pipe -----------------------|
  |                                                |
  |-- [4-byte LE length][JSON] ------------------->|
  |   {                                            |
  |     "version": 1,                              |
  |     "messageId": "uuid-1",                     |
  |     "command": "bw-handshake",                 |
  |     "payload": {                               |
  |       "publicKey": "<RSA-2048-pub-b64>",       |
  |       "applicationName": "MyApp"               |
  |     }                                          |
  |   }                                            |
  |                                                |
  |                      [User approves if needed] |
  |                                                |
  |<-- [4-byte LE length][JSON] -------------------|
  |   {                                            |
  |     "version": 1,                              |
  |     "messageId": "uuid-1",                     |
  |     "payload": {                               |
  |       "status": "success",                     |
  |       "sharedKey": "<RSA-OAEP-SHA1-            |
  |          encrypted-64-byte-secret-b64>"        |
  |     }                                          |
  |   }                                            |
  |                                                |
  | Client RSA-decrypts sharedKey to get           |
  | 64-byte secret:                                |
  |   encKey = bytes[0:32]                         |
  |   macKey = bytes[32:64]                        |
```

### Credential Retrieval

```
Client                                          Desktop
  |                                                |
  | Encrypt {"command":"bw-credential-retrieval",  |
  |   "payload":{"userId":"...","uri":"..."}}      |
  | with AES-256-CBC (encKey) + HMAC-SHA256        |
  | (macKey) -> "2.iv|data|mac"                    |
  |                                                |
  |-- [4-byte LE length][JSON] ------------------->|
  |   {                                            |
  |     "version": 1,                              |
  |     "messageId": "uuid-2",                     |
  |     "encryptedCommand": "2.B64IV|B64DATA|MAC"  |
  |   }                                            |
  |                                                |
  |<-- [4-byte LE length][JSON] -------------------|
  |   {                                            |
  |     "version": 1,                              |
  |     "messageId": "uuid-2",                     |
  |     "encryptedPayload": "2.B64IV|B64DATA|MAC"  |
  |   }                                            |
  |                                                |
  | Client decrypts encryptedPayload to get:       |
  | [{"userId":"...","credentialId":"...",          |
  |   "userName":"...","password":"...",            |
  |   "name":"..."}]                               |
```

## 10. Key Source Files

| File | Purpose |
|------|---------|
| `apps/desktop/desktop_native/core/src/ipc/mod.rs` | IPC path resolution, framing codec |
| `apps/desktop/desktop_native/core/src/ipc/server.rs` | Rust IPC server implementation |
| `apps/desktop/desktop_native/core/src/ipc/client.rs` | Rust IPC client implementation |
| `apps/desktop/desktop_native/napi/src/ipc.rs` | Node.js NAPI bindings for IPC |
| `apps/desktop/src/main/native-messaging.main.ts` | Electron main process - starts IPC server, routes messages |
| `apps/desktop/src/services/native-messaging.service.ts` | Routes messages to DDG or legacy handler |
| `apps/desktop/src/services/duckduckgo-message-handler.service.ts` | DDG protocol handler (handshake + encrypted commands) |
| `apps/desktop/src/services/encrypted-message-handler.service.ts` | Processes decrypted commands (status, retrieval, etc.) |
| `apps/desktop/src/services/biometric-message-handler.service.ts` | Legacy browser extension protocol handler |
| `apps/desktop/src/models/native-messaging/` | All message type definitions |
| `libs/common/src/key-management/crypto/models/enc-string.ts` | EncString format |
| `libs/common/src/platform/models/domain/symmetric-crypto-key.ts` | Symmetric key structure |
| `libs/common/src/platform/enums/encryption-type.enum.ts` | Encryption type enum values |
| `libs/common/src/key-management/crypto/dangerous/dangerous_duckduckgo_crypto.ts` | DDG-specific no-padding AES decrypt |
