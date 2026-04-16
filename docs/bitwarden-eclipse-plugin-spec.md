# Спецификация: Eclipse Plugin — Bitwarden Credential Provider for SAP ADT

## 1. Цель и контекст

Eclipse-плагин, автоматически подставляющий пароли из Bitwarden Desktop в диалог логона SAP ADT. При подключении к SAP-системе плагин перехватывает запрос credentials через extension point SAP ADT, запрашивает пароль из Bitwarden Desktop по IPC и подставляет его без показа диалога. Если Bitwarden недоступен — fallback на стандартный диалог ручного ввода.

**Целевое окружение:**
- Eclipse 2026-03 (4.39.0), Java 21
- Windows 11, Bitwarden Desktop 2026.1.0
- SAP ADT (ABAP Development Tools)

---

## 2. Механизм интеграции с SAP ADT

SAP ADT **не использует** Eclipse Secure Storage для хранения паролей. Вместо этого ADT предоставляет extension point `com.sap.adt.destinations.ui.httpAuthenticationHandlerUi` для подключения кастомных обработчиков аутентификации.

### Extension point

Плагин реализует интерфейс `IHttpAuthenticationHandlerUi` и регистрируется для `authenticationKind="basicAuth"`, заменяя дефолтный `HttpBasicAuthHandlerUi` (который показывает диалог ввода пароля).

```xml
<extension point="com.sap.adt.destinations.ui.httpAuthenticationHandlerUi">
  <handler
    authenticationKind="basicAuth"
    class="com.bitwarden.eclipse.adt.BitwardenAuthHandlerUi"/>
</extension>
```

### Интерфейс

```java
public interface IHttpAuthenticationHandlerUi {
    IStatus handleLogon(
        IHttpBaseDestinationProperties baseProperties,
        Properties domainSpecificVolatileProperties,
        Properties sessionProperties,
        Shell shell,
        IRunnableContext runnableContext
    );
}
```

`baseProperties` предоставляет: `getSystemId()`, `getClient()`, `getUser()`, `getLanguage()`.

### Fallback

При любой ошибке Bitwarden плагин создаёт экземпляр оригинального `HttpBasicAuthHandlerUi` и делегирует ему `handleLogon()` (Wrapper с делегированием).

---

## 3. Интеграция с Bitwarden Desktop (IPC)

Bitwarden Desktop реализует IPC через named pipe (Windows) / unix socket (Linux/macOS). Протокол — тот же, что используется для DuckDuckGo-интеграции.

### Команды протокола

- `bw-handshake` — установка зашифрованного сессионного ключа (RSA-2048 + RSA-OAEP-SHA1)
- `bw-status` — проверить, залогинен ли и разлочен ли vault, получить userId
- `bw-credential-retrieval` — получить credentials по URI

### Транспорт

- Windows: Named pipe `\\.\pipe\{base64url_sha256(homedir)}.s.bw`
- Linux: `~/.cache/com.bitwarden.desktop/desktop.sock`
- macOS: `~/Library/Application Support/com.bitwarden.desktop/desktop.sock`
- Framing: 4-байтный length prefix (little-endian) + JSON UTF-8. Макс. фрейм: 1 MB.

### Шифрование

- Клиент генерирует RSA-2048 key pair
- `bw-handshake` передаёт public key (SPKI/DER, base64) + `applicationName: "Eclipse ADT"`
- Desktop генерирует 64 случайных байта, шифрует RSA-OAEP-SHA1, возвращает как `sharedKey`
- Клиент расшифровывает → bytes 0-31 = AES-256-CBC key, bytes 32-63 = HMAC-SHA256 key
- Все последующие сообщения: EncString формат `"2.B64IV|B64DATA|B64MAC"` (AES-256-CBC + HMAC-SHA256, PKCS7 padding)

> Полная спецификация IPC-протокола: [bitwarden-ipc-protocol.md](bitwarden-ipc-protocol.md)

---

## 4. Поиск credentials в Bitwarden

Eclipse ADT использует имена проектов в формате `<SID>_<Client>_<User>_<Lang>` (например `D40_100_VVOSTRIK_EN`).

Команда `bw-credential-retrieval` ищет записи по URI. Пользователь должен добавить к записям в Bitwarden URI в формате `sap://<имя_проекта>` (например `sap://D40_100_VVOSTRIK_EN`). Поиск case insensitive.

**Логика:**

1. Из `baseProperties` получить systemId, client, user, language
2. Сформировать project name: `D40_100_VVOSTRIK_EN`
3. Сформировать URI: `sap://D40_100_VVOSTRIK_EN`
4. `bw-status` → получить userId активного unlocked аккаунта
5. `bw-credential-retrieval` с `{userId, uri}` → массив credentials
6. Из первого результата взять `password`

---

## 5. Управление IPC-сессией

### Жизненный цикл

- Сессия устанавливается при первом запросе credentials после старта Eclipse
- RSA-2048 keypair + 64-byte shared key **персистируются в Eclipse Secure Storage**
- При старте Eclipse — загрузка keypair + shared key, проверка валидности через `bw-status`
- Если сессия невалидна (`cannot-decrypt`, обрыв pipe) — генерация нового keypair, новый handshake, сохранение
- Подтверждение в Bitwarden Desktop — **один раз**, до отзыва пользователем в настройках Bitwarden

### Обработка lock/unlock vault

- При lock vault — `bw-credential-retrieval` возвращает `"locked"`, кеш инвалидируется
- При unlock — следующий запрос автоматически работает (сессия остаётся валидной)

---

## 6. Credential Cache

- In-memory, не персистируется на диск
- TTL: настраивается, дефолт 15 минут
- Ключ кеша: project name (например `D40_100_VVOSTRIK_EN`) → `password`
- При ошибке `"locked"` — весь кеш инвалидируется

---

## 7. Обработка ошибок и уведомления

**Принцип:** при любой ошибке Bitwarden — fallback на ручной ввод. Плагин никогда не блокирует работу.

**Уведомления через Eclipse Status Line** (~10 секунд) + Error Log (для деталей):

| Сценарий | Status Line сообщение |
|---|---|
| Bitwarden Desktop не запущен | "Bitwarden: Desktop app not running" |
| Vault заблокирован | "Bitwarden: Vault is locked — unlock in Bitwarden Desktop" |
| Handshake отклонён | "Bitwarden: Connection denied — approve in Bitwarden Desktop" |
| Credential не найден | "Bitwarden: No entry found for sap://D40_100_VVOSTRIK_EN" |
| Сессия невалидна | "Bitwarden: Session expired — approve new connection in Bitwarden Desktop" |
| IPC таймаут (5 сек) | "Bitwarden: Desktop app not responding" |

---

## 8. Preferences UI

Страница `Eclipse → Preferences → Bitwarden`:

| Параметр | Тип | Дефолт |
|---|---|---|
| Enable Bitwarden integration | Checkbox | true |
| IPC pipe/socket path override | Text | (auto-detect) |
| Cache TTL (minutes) | Spinner | 15 |
| Application name | Text | Eclipse ADT |

Если интеграция выключена — handler сразу делегирует оригинальному `HttpBasicAuthHandlerUi`.

---

## 9. Архитектура плагина

### Bundle ID: `com.bitwarden.eclipse.adt`

### Структура

```
com.bitwarden.eclipse.adt/
├── plugin.xml
├── META-INF/MANIFEST.MF
├── pom.xml                                  # Tycho, packaging: eclipse-plugin
├── src/com/bitwarden/eclipse/adt/
│   ├── BitwardenAuthHandlerUi.java          # IHttpAuthenticationHandlerUi impl
│   ├── ipc/
│   │   ├── BitwardenIpcClient.java           # Named pipe transport + framing
│   │   ├── BitwardenIpcSession.java          # Handshake, session lifecycle, key persistence
│   │   └── BitwardenIpcCrypto.java           # AES-256-CBC + HMAC-SHA256, EncString
│   ├── cache/
│   │   └── CredentialCache.java              # In-memory TTL cache
│   └── preferences/
│       └── BitwardenPreferencePage.java      # Eclipse Preferences UI
```

### Extension Points в plugin.xml

```xml
<extension point="com.sap.adt.destinations.ui.httpAuthenticationHandlerUi">
  <handler
    authenticationKind="basicAuth"
    class="com.bitwarden.eclipse.adt.BitwardenAuthHandlerUi"/>
</extension>

<extension point="org.eclipse.ui.preferencePages">
  <page
    id="com.bitwarden.eclipse.adt.preferences"
    class="com.bitwarden.eclipse.adt.preferences.BitwardenPreferencePage"
    name="Bitwarden"/>
</extension>
```

### Логика BitwardenAuthHandlerUi.handleLogon()

```
1. Если интеграция выключена → делегировать оригинальному handler
2. Из baseProperties: systemId, client, user, language → project name
3. Проверить CredentialCache → если есть, установить пароль → OK_STATUS
4. Получить/создать BitwardenIpcSession (загрузка из Secure Storage или новый handshake)
5. bw-status → проверить unlocked, получить userId
6. bw-credential-retrieval с URI "sap://<projectName>"
7. Если найден → закешировать, установить пароль в domainSpecificVolatileProperties → OK_STATUS
8. Если ошибка → показать Status Line сообщение, делегировать оригинальному handler
```

---

## 10. Зависимости

### OSGi (MANIFEST.MF)

```
Require-Bundle:
  com.sap.adt.destinations.model,
  com.sap.adt.destinations.ui,
  org.eclipse.core.runtime,
  org.eclipse.jface,
  org.eclipse.swt,
  org.eclipse.equinox.security
```

### Внешние библиотеки

- `com.google.gson` — парсинг JSON IPC-сообщений
- Crypto: стандартный JCE (RSA-2048, AES-256-CBC, HMAC-SHA256) — Java 21, внешние библиотеки не нужны

---

## 11. Сборка и упаковка

**Тип проекта:** Eclipse Plug-in Project (PDE) + Maven/Tycho

**Target Platform:** Eclipse 4.39+, Java 21

**Дистрибуция:**
- JAR в `<eclipse>/dropins/`
- Или через `Help → Install New Software` из локального p2 repo

---

## 12. Настройка Bitwarden (инструкция для пользователя)

Для каждой SAP-системы в Bitwarden:

1. Открыть или создать запись с credentials SAP-системы
2. Добавить URI: `sap://D40_100_VVOSTRIK_EN` (формат: `sap://<SID>_<Client>_<User>_<Lang>`)
3. Убедиться, что поле Password заполнено

При первом подключении Eclipse к Bitwarden — подтвердить соединение в диалоге Bitwarden Desktop ("Allow connection from Eclipse ADT").
