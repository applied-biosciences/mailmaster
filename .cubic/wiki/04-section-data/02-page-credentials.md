---
title: "Password and Keychain Management"
wiki_page_id: "page-credentials"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/saved_passwords.py](mailmaster/saved_passwords.py)
- [mailmaster/accounts.py](mailmaster/accounts.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
</details>

# Password and Keychain Management

Password and Keychain Management handles the secure storage, retrieval, and discovery of email account credentials within MailMaster. This system prioritizes OS-native secure storage, such as the macOS Keychain and Windows Credential Manager, to ensure user passwords remain on the local machine and are protected by system-level security.

The module supports two primary workflows: discovering existing passwords already saved on the user's computer to simplify account setup and securely persisting credentials for connected IMAP accounts. For Microsoft-based accounts, the system manages tokens rather than passwords, though the underlying storage mechanisms remain consistent.

Sources: [README.md](README.md), [mailmaster/saved_passwords.py:1-10](mailmaster/saved_passwords.py#L1-L10), [mailmaster/accounts.py:1-5](mailmaster/accounts.py#L1-L5)

## Secure Storage Architecture

MailMaster stores credentials using a tiered approach. It attempts to use the system's secure keychain via the `keyring` library. If secure storage is unavailable, it falls back to local file storage with restricted permissions.

### Storage Mechanisms

*  **macOS Keychain:** Uses the `security` command-line tool to interact with the system keychain. It specifically searches for "internet" and "generic" passwords.
*  **Windows Credential Manager:** Leverages the `keyring` Python library to interface with the native Windows credential store.
*  **Local File Fallback:** If keychain access fails, passwords reside in `accounts.json` within the application data directory. The system attempts to set file permissions to `0o600` (read/write for owner only) to mitigate exposure.

Sources: [mailmaster/saved_passwords.py:13-40](mailmaster/saved_passwords.py#L13-L40), [mailmaster/accounts.py:28-44](mailmaster/accounts.py#L28-L44), [mailmaster/config.py:24-35](mailmaster/config.py#L24-L35)

### Data Flow for Credential Persistence

The following diagram illustrates how the system decides where to store a password when a new IMAP account is added.

```mermaid
flowchart TD
    Start[Add IMAP Account] --> SetPW[accounts.set_password]
    SetPW --> TryKeyring{Try keyring.set_password}
    TryKeyring -- Success --> Keychain[Store in Keychain]
    Keychain --> MarkKeychain[Set password_in = 'keychain']
    TryKeyring -- Failure --> FileStore[Store in accounts.json]
    FileStore --> MarkFile[Set password_in = 'file']
    MarkKeychain --> Save[Save accounts.json]
    MarkFile --> Save
```

Sources: [mailmaster/accounts.py:47-60](mailmaster/accounts.py#L47-L60)

## Password Discovery (Use Saved Password)

The "Use saved password" feature allows users to import credentials from other mail clients or system settings. The `mailmaster/saved_passwords.py` module iterates through provided hostnames (IMAP/SMTP) and account identifiers (email/username) to find matching entries in the OS keychain.

### Discovery Logic

1.  The frontend sends the email, username, and provider-specific hosts to the `/api/saved-password` endpoint.
2.  The backend normalizes hostnames and account strings.
3.  On macOS, it executes `security find-internet-password` or `find-generic-password`.
4.  On Windows, it calls `keyring.get_password`.
5.  If a password is found, it returns the string and the source description to the frontend.

Sources: [mailmaster/saved_passwords.py:43-65](mailmaster/saved_passwords.py#L43-L65), [mailmaster/app.py:236-248](mailmaster/app.py#L236-L248), [mailmaster/static/app.js:156-170](mailmaster/static/app.js#L156-L170)

### Discovery Sequence

```mermaid
sequenceDiagram
    participant UI as "User Interface (app.js)"
    participant API as "API Server (app.py)"
    participant SP as "saved_passwords.py"
    participant OS as "OS Keychain / Credential Manager"
    
    UI->>API: POST /api/saved-password
    API->>SP: find(email, username, hosts)
    SP->>OS: Query credentials for hosts/accounts
    OS-->>SP: Return password (if found)
    SP-->>API: (password, source_description)
    API-->>UI: JSON {found: true, password: "...", message: "..."}
```

Sources: [mailmaster/static/app.js:161-168](mailmaster/static/app.js#L161-L168), [mailmaster/app.py:245-248](mailmaster/app.py#L245-L248)

## API and Configuration Reference

### Credential-Related API Endpoints

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/api/accounts/imap` | POST | Connects a new IMAP account and persists the password. |
| `/api/saved-password` | POST | Searches for a password in the system keychain for discovery. |
| `/api/accounts/<id>` | DELETE | Removes an account and its associated password from the keychain. |

Sources: [mailmaster/app.py:210-258](mailmaster/app.py#L210-L258)

### Key Data Structures

**Account Dictionary (accounts.json excerpt):**

```json
{
  "id": "imap-abc1234567",
  "type": "imap",
  "email": "user@example.com",
  "password_in": "keychain",
  "imap_host": "imap.example.com"
}
```

*Note: The `password` field is omitted if `password_in` is set to `"keychain"`.*
Sources: [mailmaster/accounts.py:47-68](mailmaster/accounts.py#L47-L68)

## Security and Permissions

### Local Server Protection
The application implements a guard to prevent Cross-Site Request Forgery (CSRF). The `guard_local_requests` function ensures that only requests originating from the local machine and carrying the `X-MailMaster: 1` header can perform state-changing operations like modifying account passwords.
Sources: [mailmaster/app.py:44-52](mailmaster/app.py#L44-L52)

### OS Approval
When accessing the macOS Keychain, the operating system triggers a native prompt requiring the user to authenticate via system password or Touch ID before the `security` tool releases the credential.
Sources: [mailmaster/saved_passwords.py:4-7](mailmaster/saved_passwords.py#L4-L7), [mailmaster/static/app.js:159-160](mailmaster/static/app.js#L159-L160)

Password management in MailMaster ensures that sensitive credentials never leave the user's device. By integrating with native OS keychains and implementing strict local request guarding, the system balances user convenience through password discovery with robust data protection.
