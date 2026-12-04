---
title: "Settings and Local Storage"
wiki_page_id: "page-settings"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [README.md](README.md)
</details>

# Settings and Local Storage

MailMaster operates as a localized email client where all sensitive data and configurations remain on the user's computer. The system manages account metadata, authentication tokens, application settings, and logs through a dedicated local data directory. It leverages platform-specific secure storage for credentials to ensure privacy and security.

The storage architecture ensures that no MailMaster server mediates the connection between the client and email providers. Instead, the application connects directly to IMAP/SMTP or Microsoft Graph endpoints using locally stored configurations and secrets.

Sources: [README.md:16-17](README.md#L16-L17), [mailmaster/config.py:17-18](mailmaster/config.py#L17-L18)

## Data Directory Architecture

The application stores persistent data in a platform-specific directory, identified as `DATA_DIR`. This directory holds the core JSON configuration files and log files required for the application's lifecycle.

The following flowchart illustrates how the application determines the data storage path:

```mermaid
flowchart TD
    Start[Initialization] --> EnvCheck{MAILMASTER_DATA set?}
    EnvCheck -- Yes --> CustomDir[Use Environment Variable Path]
    EnvCheck -- No --> FrozenCheck{Is App Frozen/Packaged?}
    FrozenCheck -- No --> SourceDir[Use Code Root Directory]
    FrozenCheck -- Yes --> PlatformCheck{Detect OS}
    PlatformCheck -- macOS --> MacOSPath[~/Library/Application Support/MailMaster]
    PlatformCheck -- Windows --> WinPath[%APPDATA%/MailMaster]
    PlatformCheck -- Linux/Other --> LinuxPath[~/.config/mailmaster]
    CustomDir --> Final[Create Directory & Initialize Files]
    SourceDir --> Final
    MacOSPath --> Final
    WinPath --> Final
    LinuxPath --> Final
```

The application creates the directory if it does not exist and loads any existing `.env` files located within it.
Sources: [mailmaster/config.py:21-41](mailmaster/config.py#L21-L41), [README.md:65-68](README.md#L65-L68)

### Core Storage Files

| File Name | Purpose |
| :--- | :--- |
| `accounts.json` | Stores the list of connected accounts and their metadata (IMAP hosts, ports, types). |
| `token_cache.json` | Caches Microsoft OAuth 2.0 tokens for Outlook/O365 accounts. |
| `settings.json` | Stores user-defined synchronization limits (e.g., max emails to load). |
| `mailmaster.log` | Records application runtime information and errors. |
| `.env` | Stores optional runtime configurations like custom ports. |

Sources: [README.md:69-71](README.md#L69-L71), [mailmaster/config.py:64-67](mailmaster/config.py#L64-L67)

## Credential Management

MailMaster separates general account metadata from sensitive authentication credentials. While account details are stored in `accounts.json`, passwords for Gmail, iCloud, Yahoo, and other IMAP providers are stored in the operating system's native credential manager.

*  **macOS**: Uses the System Keychain.
*  **Windows**: Uses the Credential Manager.

```mermaid
sequenceDiagram
    participant JS as UI (app.js)
    participant API as Flask API (app.py)
    participant CM as OS Credential Manager
    JS->>API: POST /api/accounts/imap
    Note right of API: Validates connection first
    API->>CM: Store Password (set_password)
    API->>API: Write account metadata to accounts.json
    API-->>JS: Return Success
```

The "Use saved password" feature allows the application to search these same native managers for existing credentials (e.g., from Apple Mail) to simplify account setup.
Sources: [README.md:52-54](README.md#L52-L54), [mailmaster/app.py:198-210](mailmaster/app.py#L198-L210), [mailmaster/static/app.js:154-165](mailmaster/static/app.js#L154-L165)

## Synchronization Settings

The application allows users to configure the depth of email synchronization per account. These settings are persisted in `settings.json` and retrieved via the `/api/settings` endpoint.

### Configuration Options

| Option | Environment Variable | Default Value | Description |
| :--- | :--- | :--- | :--- |
| Max Inbox | `MAX_MESSAGES` | 300 | Maximum emails to load from the Inbox per account. |
| Max Junk | `MAX_JUNK` | 100 | Maximum emails to load from the Junk/Spam folder. |
| Max Deleted | `MAX_DELETED` | 100 | Maximum emails to load from the Trash/Deleted Mail folder. |

Users can set these values to "Max" (represented as `0` in the backend logic) to load all available emails in a folder.
Sources: [mailmaster/config.py:53-56](mailmaster/config.py#L53-L56), [mailmaster/static/app.js:203-220](mailmaster/static/app.js#L203-L220), [README.md:73-75](README.md#L73-L75)

### Settings Application Flow

```mermaid
flowchart TD
    User[User Interface] --> Save[Save Settings API]
    Save --> Logic[Update settings.json]
    Logic --> Refresh[Clear Global STORE]
    Refresh --> Load[Reload Email Summary]
    Load --> Provider[Provider Fetch with New Limits]
```

Changing synchronization limits triggers an immediate cache invalidation and a re-fetch from providers.
Sources: [mailmaster/app.py:220-229](mailmaster/app.py#L220-L229), [mailmaster/static/app.js:216-220](mailmaster/static/app.js#L216-L220)

## Global State and Cache

The application maintains an in-memory cache called `STORE` within `app.py`. This cache maps unique IDs to normalized message objects, account information, and classification categories.

*  **Store Keys**: Formatted as `accountId|nativeId`.
*  **Cache Invalidation**: The store is cleared whenever accounts are added/removed, settings are updated, or a manual "Refresh" is triggered.
*  **Safety Guards**: The Flask API implements a `guard_local_requests` function that verifies the `Host` header is `localhost` or `127.0.0.1` and checks for a custom `X-MailMaster` header on mutating requests.

Sources: [mailmaster/app.py:38-51](mailmaster/app.py#L38-L51), [mailmaster/app.py:84-95](mailmaster/app.py#L84-L95)

## Desktop Application Integration

When running as a packaged desktop app (controlled by `desktop.py`), the application redirects standard output and error streams to `mailmaster.log` in the data folder. It also exposes a `ClipboardApi` to the web-view window to bridge the gap between the JavaScript frontend and the operating system's clipboard, particularly for macOS compatibility.

```python
# mailmaster/desktop.py:24-30
def _setup_logging():
    """A packaged (windowed) app has no console, so send output to a log file in the data folder."""
    if config.FROZEN or sys.stdout is None or sys.stderr is None:
        log = open(config.LOG_FILE, "a", buffering=1, encoding="utf-8")  # noqa: SIM115
        sys.stdout = sys.stderr = log
```

Sources: [mailmaster/desktop.py:24-30](mailmaster/desktop.py#L24-L30), [mailmaster/desktop.py:33-58](mailmaster/desktop.py#L33-L58)

Settings and Local Storage in MailMaster prioritize data sovereignty by utilizing local JSON files for non-sensitive configuration and secure OS-level storage for authentication credentials, ensuring that the application remains a private, serverless email management tool.
