---
title: "Account Management"
wiki_page_id: "page-account-mgmt"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/accounts.py](mailmaster/accounts.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/ms_provider.py](mailmaster/ms_provider.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [README.md](README.md)
</details>

# Account Management

Account Management in MailMaster handles the lifecycle of email account connections, including registration, authentication, storage, and removal. The system supports multiple providers, primarily categorized into Microsoft (Outlook, Hotmail, Microsoft 365) and IMAP-based services (Gmail, iCloud, Yahoo, and others). All account data remains on the user's local machine, utilizing local storage for account metadata and system-level credential managers for sensitive passwords.

Sources: [README.md:14-16](README.md#L14-L16), [mailmaster/app.py:1-5](mailmaster/app.py#L1-L5)

## Account Architecture

MailMaster uses a provider-based architecture to abstract the differences between Microsoft Graph API and standard IMAP/SMTP protocols. The `accounts.py` module serves as the central manager for account persistence, while `app.py` routes requests to the appropriate provider implementation.

```mermaid
flowchart TD
    UI[Frontend UI] --> API[Flask API]
    API --> AM[Account Manager]
    AM --> JSON[(accounts.json)]
    AM --> PW[Credential Manager]
    API --> MSP[Microsoft Provider]
    API --> IMAP[IMAP Provider]
    MSP --> MSGraph[Microsoft Graph]
    IMAP --> MailServer[Remote IMAP Server]
```

The diagram above shows the flow from the user interface through the API to the specialized providers and local storage.
Sources: [mailmaster/app.py:65-75](mailmaster/app.py#L65-L75), [mailmaster/accounts.py:10-15](mailmaster/accounts.py#L10-L15), [mailmaster/static/app.js:100-110](mailmaster/static/app.js#L100-L110)

### Account Data Model

Accounts are represented as JSON objects. Sensitive information is excluded from public-facing API responses.

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | String | Unique identifier generated via SHA1 hash of email and host. |
| `type` | String | Either `microsoft` or `imap`. |
| `provider` | String | Specific service name (e.g., `outlook`, `gmail`, `other`). |
| `email` | String | Primary email address. |
| `name` | String | User-defined label for the account. |
| `password_in`| String | Location of stored password (`keychain` or `file`). |
| `imap_host` | String | Address of the IMAP server (for IMAP accounts). |

Sources: [mailmaster/accounts.py:12-14](mailmaster/accounts.py#L12-L14), [mailmaster/accounts.py:80-82](mailmaster/accounts.py#L80-L82), [mailmaster/app.py:270-280](mailmaster/app.py#L270-L280)

## Authentication Flows

The application implements two distinct authentication paths based on the account type.

### Microsoft OAuth 2.0
Microsoft accounts utilize an OAuth 2.0 flow. The application opens the user's default system browser to perform authentication via Microsoft Entra (formerly Azure AD). This allows the application to reuse existing browser-based logins.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Web Browser
    participant A as MailMaster App
    participant M as Microsoft Identity
    U->>A: Click "Add Outlook"
    A->>B: Open Auth URL
    B->>M: Authenticate User
    M-->>B: Redirect with Code/State
    B->>A: Callback to http://localhost:3500/auth/callback
    A->>M: Exchange Code for Token
    M-->>A: Access & Refresh Tokens
    A->>A: Save Account Metadata
```

Sources: [mailmaster/app.py:145-160](mailmaster/app.py#L145-L160), [mailmaster/app.py:195-210](mailmaster/app.py#L195-L210), [README.md:120-130](README.md#L120-L130)

### IMAP Credentials
For Gmail, iCloud, Yahoo, and standard IMAP providers, the application requires an email address and a password (often an "App Password"). The `imap_provider.py` module validates these credentials by attempting a test login before saving the account.

1.  **Validation**: `imap_provider.test_login` attempts to connect and logout.
2.  **Storage**: If successful, `accounts.set_password` stores the credential.
3.  **Persistence**: The account metadata is added to `accounts.json`.

Sources: [mailmaster/imap_provider.py:35-42](mailmaster/imap_provider.py#L35-L42), [mailmaster/app.py:265-285](mailmaster/app.py#L265-L285)

## Security and Credential Storage

MailMaster prioritizes local security by avoiding centralized servers and leveraging platform-native secure storage.

### Password Security
Passwords are never stored in plain text within the main configuration file if a system-level credential manager is available.
- **macOS**: Uses the System Keychain via the `keyring` library.
- **Windows**: Uses Windows Credential Manager.
- **Fallback**: If `keyring` is unavailable, the password is saved in `accounts.json`, and the file permissions are set to `0o600` (owner read/write only).

Sources: [mailmaster/accounts.py:56-66](mailmaster/accounts.py#L56-L66), [README.md:95-105](README.md#L95-L105), [mailmaster/config.py:35-45](mailmaster/config.py#L35-L45)

### Local Request Protection
The local Flask server implements a guard to prevent Cross-Site Request Forgery (CSRF). It verifies that requests originate from `localhost` or `127.0.0.1` and requires a custom header `X-MailMaster: 1` for all state-changing operations (POST, PUT, DELETE).

Sources: [mailmaster/app.py:45-55](mailmaster/app.py#L45-L55), [CHANGELOG.md:40-42](CHANGELOG.md#L40-L42)

## Account Management Operations

### Adding Accounts
The frontend provides a multi-step form for IMAP accounts, including presets for major providers. A "Paste all settings" feature parses copied connection strings to automatically fill form fields like `imap_host`, `smtp_port`, and `username`.

Sources: [mailmaster/static/app.js:65-85](mailmaster/static/app.js#L65-L85), [mailmaster/templates/index.html:60-80](mailmaster/templates/index.html#L60-L80)

### Removing Accounts
Removing an account disconnects the link in MailMaster but does not delete emails from the remote server.
- The entry is removed from `accounts.json`.
- The corresponding password is deleted from the system Keychain/Credential Manager.
- For Microsoft accounts, the local token cache is cleared for that specific identity.

Sources: [mailmaster/accounts.py:48-54](mailmaster/accounts.py#L48-L54), [mailmaster/app.py:315-325](mailmaster/app.py#L315-L325), [mailmaster/static/app.js:205-210](mailmaster/static/app.js#L205-L210)

## Configuration

Configuration values are managed through environment variables or a `.env` file located in the user's application data directory.

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | 3500 | The local port for the Flask server and UI. |
| `DEMO_MODE`| 0 | Enables sample data for testing without accounts. |
| `DATA_DIR` | System dependent | Path to `accounts.json` and `token_cache.json`. |

Sources: [mailmaster/config.py:15-30](mailmaster/config.py#L15-L30), [mailmaster/config.py:50-60](mailmaster/config.py#L50-L60)

## Summary
Account Management in MailMaster facilitates secure, local-only email connectivity. By leveraging platform-specific credential managers and provider-specific abstractions, it ensures that users can manage multiple disparate email services (Outlook, Gmail, IMAP) within a single unified interface while maintaining strict privacy standards.
