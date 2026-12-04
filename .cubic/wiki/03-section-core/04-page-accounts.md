---
title: "Account Management System"
wiki_page_id: "page-accounts"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/accounts.py](mailmaster/accounts.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/templates/index.html](mailmaster/templates/index.html)
- [README.md](README.md)
</details>

# Account Management System

The Account Management System handles the configuration, authentication, and persistence of email accounts within MailMaster. It supports multiple provider types, including Microsoft (Outlook/Hotmail/Office 365) and standard IMAP providers such as Gmail, iCloud, and Yahoo. The system manages sensitive credentials by utilizing platform-specific secure storage where available.

This system coordinates between the frontend user interface, the backend Flask API, and specialized provider modules to ensure that account data remains local to the user's machine. It facilitates account creation, credential retrieval, and account removal without affecting the actual emails on the remote servers.

Sources: [README.md:16-20](README.md#L16-L20), [mailmaster/app.py:53-65](mailmaster/app.py#L53-L65), [mailmaster/accounts.py:1-5](mailmaster/accounts.py#L1-L5)

## Account Architecture and Storage

The system stores account metadata in a local JSON file and delegates password management to the operating system's secure credential store.

### Data Persistence
Account configurations are saved in `accounts.json` located in the application's data directory. On macOS, this is `~/Library/Application Support/MailMaster`, and on Windows, it is `%APPDATA%\MailMaster`. The system uses a thread lock to ensure atomic writes to this file.

Sources: [mailmaster/config.py:20-37](mailmaster/config.py#L20-L37), [mailmaster/accounts.py:8-12](mailmaster/accounts.py#L8-L12), [mailmaster/accounts.py:30-36](mailmaster/accounts.py#L30-L36)

### Credential Security
For IMAP-based accounts, the system attempts to store passwords in the macOS Keychain or Windows Credential Manager using the `keyring` library. If secure storage is unavailable, it falls back to storing the password in the `accounts.json` file. Microsoft accounts utilize an OAuth-based token cache managed by MSAL.

Sources: [mailmaster/accounts.py:50-70](mailmaster/accounts.py#L50-L70), [mailmaster/config.py:48-50](mailmaster/config.py#L48-L50), [README.md:104-108](README.md#L104-L108)

### Account Data Model
| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | String | Unique identifier generated via SHA1 hash of account details. |
| `type` | String | The provider type (e.g., `microsoft` or `imap`). |
| `email` | String | The primary email address for the account. |
| `name` | String | A user-friendly label for the account. |
| `password_in` | String | Indicates if the password is in `keychain` or `file`. |
| `imap_host` | String | The IMAP server address (IMAP accounts only). |
| `imap_port` | Integer | The IMAP server port (IMAP accounts only). |

Sources: [mailmaster/accounts.py:15-16](mailmaster/accounts.py#L15-L16), [mailmaster/app.py:269-282](mailmaster/app.py#L269-L282), [mailmaster/accounts.py:73-75](mailmaster/accounts.py#L73-L75)

## Authentication Flows

The system implements distinct authentication paths for Microsoft Graph and IMAP-based providers.

### Microsoft (OAuth 2.0)
Microsoft accounts use the Authorization Code Flow. The application initiates the login by opening the system's default web browser. Once the user authenticates with Microsoft, the browser redirects to a local callback endpoint (`/auth/callback`) to finalize the session.

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant API as Flask API
    participant Browser as Web Browser
    participant MS as Microsoft Entra ID
    
    UI->>API: POST /api/ms-login/start
    API->>Browser: Open MS Auth URL
    Browser->>MS: User Authenticates
    MS-->>Browser: Redirect with Auth Code
    Browser->>API: GET /auth/callback?code=...
    API->>API: Process Token & Save Account
    Note over UI,API: UI polls /api/accounts to detect new account
```

Sources: [mailmaster/app.py:171-224](mailmaster/app.py#L171-L224), [mailmaster/static/app.js:154-171](mailmaster/static/app.js#L154-L171), [README.md:144-150](README.md#L144-L150)

### IMAP (App Passwords)
For Gmail, Yahoo, and iCloud, the system requires "App Passwords" rather than standard account passwords. The `imap_provider.py` module validates credentials by attempting a connection to the specified IMAP host before saving the account.

Sources: [mailmaster/imap_provider.py:34-40](mailmaster/imap_provider.py#L34-L40), [mailmaster/app.py:283-290](mailmaster/app.py#L283-L290), [README.md:58-69](README.md#L58-L69)

## API Endpoints

The `mailmaster/app.py` file defines the RESTful interface for managing accounts.

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/api/accounts` | GET | Returns a list of all configured accounts (excluding passwords). |
| `/api/accounts/imap` | POST | Validates and adds a new IMAP-based account. |
| `/api/ms-login/start`| POST | Triggers the Microsoft OAuth flow in the browser. |
| `/api/accounts/<id>` | DELETE | Removes the account and its associated credentials. |
| `/api/saved-password` | POST | Attempts to find existing credentials in the OS keychain. |

Sources: [mailmaster/app.py:228-232](mailmaster/app.py#L228-L232), [mailmaster/app.py:266-267](mailmaster/app.py#L266-L267), [mailmaster/app.py:307-313](mailmaster/app.py#L307-L313)

## Account Discovery and Configuration
The system includes helper functions to automate the setup process, specifically for finding saved passwords and parsing connection strings.

### Saved Password Retrieval
The `saved_passwords` module allows the application to search the local computer for existing email credentials. This feature is exposed via the `Use saved password` button in the UI.

```mermaid
flowchart TD
    Start[User Clicks 'Use saved password'] --> GetEmail[Retrieve Email from Form]
    GetEmail --> Search[Search OS Keychain/Credential Manager]
    Search --> Found{Password Found?}
    Found -- Yes --> Fill[Auto-fill Password Field]
    Found -- No --> Notify[Display 'Not Found' Message]
```

Sources: [mailmaster/static/app.js:139-152](mailmaster/static/app.js#L139-L152), [mailmaster/app.py:293-304](mailmaster/app.py#L293-L304), [CHANGELOG.md:16-17](CHANGELOG.md#L16-L17)

### Configuration Presets
The system maintains a set of predefined IMAP and SMTP configurations for major providers to simplify manual setup.

```python
# mailmaster/imap_provider.py:14-19
PRESETS = {
    "gmail":  {"label": "Gmail",  "imap_host": "imap.gmail.com",      "imap_port": 993, "smtp_host": "smtp.gmail.com",      "smtp_port": 465},
    "icloud": {"label": "iCloud", "imap_host": "imap.mail.me.com",    "imap_port": 993, "smtp_host": "smtp.mail.me.com",    "smtp_port": 587},
    "yahoo":  {"label": "Yahoo",  "imap_host": "imap.mail.yahoo.com", "imap_port": 993, "smtp_host": "smtp.mail.yahoo.com", "smtp_port": 465},
    "other":  {"label": "IMAP",   "imap_host": "",                    "imap_port": 993, "smtp_host": "",                    "smtp_port": 465},
}
```

Sources: [mailmaster/imap_provider.py:14-19](mailmaster/imap_provider.py#L14-L19)

## Implementation Summary
The Account Management System ensures a unified interface for disparate email providers. By combining local metadata storage in `accounts.json` with secure system-level credential management via `keyring`, it maintains a high security posture while keeping all user data strictly local.

Sources: [mailmaster/accounts.py:8-12](mailmaster/accounts.py#L8-L12), [mailmaster/app.py:38-48](mailmaster/app.py#L38-L48), [README.md:100-103](README.md#L100-L103)
