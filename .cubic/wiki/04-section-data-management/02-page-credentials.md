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
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [README.md](README.md)
</details>

# Password and Keychain Management

Password and Keychain Management handles the secure storage, retrieval, and discovery of email account credentials. The system prioritizes using OS-native secure storage, such as the macOS Keychain and Windows Credential Manager, to protect sensitive user information.

This module manages two distinct workflows: the storage of passwords for accounts already added to MailMaster and the discovery of existing passwords saved by other applications (e.g., Apple Mail) to simplify the onboarding process for new accounts.

## Secure Storage Architecture

MailMaster stores IMAP passwords in the system keychain whenever possible. If the `keyring` library is available and functional, the application stores credentials under the service name `MailMaster`. If secure storage fails, the system falls back to storing passwords in plain text within `accounts.json` with restricted file permissions.

### Storage Logic Flow

The storage process determines the storage medium based on the availability of the `keyring` module.

```mermaid
flowchart TD
    Start[Set Password] --> KeyringCheck{Keyring available?}
    KeyringCheck -- Yes --> SetKeychain[Save to OS Keychain]
    SetKeychain --> MarkKeychain[Set password_in='keychain']
    MarkKeychain --> RemovePlain[Remove password from dict]
    KeyringCheck -- No --> SetFile[Save to accounts.json]
    SetFile --> MarkFile[Set password_in='file']
    MarkKeychain --> End[Save accounts.json]
    MarkFile --> End
```

Sources: [mailmaster/accounts.py:44-55](mailmaster/accounts.py#L44-L55), [README.md:91-95](README.md#L91-L95)

### Key Functions
| Function | Description | Source |
| :--- | :--- | :--- |
| `set_password(acc, password)` | Attempts to save a password to the OS Keychain; falls back to the local JSON file. | [mailmaster/accounts.py:44-55](mailmaster/accounts.py#L44-L55) |
| `get_password(acc)` | Retrieves a password based on the `password_in` flag stored in the account metadata. | [mailmaster/accounts.py:58-62](mailmaster/accounts.py#L58-L62) |
| `remove(acc_id)` | Deletes the account from the JSON file and attempts to remove the corresponding Keychain entry. | [mailmaster/accounts.py:34-42](mailmaster/accounts.py#L34-L42) |

## Saved Password Discovery

The "Use saved password" feature allows users to import credentials already stored on their computer by other mail clients. The system searches for existing internet or generic password entries matching the provided email address and IMAP/SMTP hostnames.

### OS-Specific Discovery Methods

*  **macOS**: Uses the `security` command-line tool to search the Keychain. It attempts to find internet passwords (`find-internet-password`) or generic passwords (`find-generic-password`) matching the host and account. Sources: [mailmaster/saved_passwords.py:12-25](mailmaster/saved_passwords.py#L12-L25)
*  **Windows**: Uses the `keyring` library to query the Windows Credential Manager using hostnames as service names and the email/username as the account identifier. Sources: [mailmaster/saved_passwords.py:28-42](mailmaster/saved_passwords.py#L28-L42)

### Discovery Sequence Diagram

The following diagram illustrates the interaction between the UI, the local server, and the OS secure storage during password discovery.

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant API as Flask Server
    participant SP as saved_passwords.py
    participant OS as OS Keychain/Vault
    
    UI->>API: POST /api/saved-password
    API->>SP: find(email, username, hosts)
    Note over SP: Identify platform (Darwin/NT)
    SP->>OS: Query credentials (subprocess/keyring)
    OS-->>SP: Return Password (or Not Found)
    SP-->>API: (password, source_info)
    API-->>UI: JSON {found: true, password: "...", message: "..."}
```

Sources: [mailmaster/static/app.js:207-220](mailmaster/static/app.js#L207-L220), [mailmaster/app.py:246-257](mailmaster/app.py#L246-L257), [mailmaster/saved_passwords.py:45-66](mailmaster/saved_passwords.py#L45-L66)

## API Implementation

The backend exposes endpoints to facilitate password discovery and account management. The server enforces security by only accepting requests from `localhost` and requiring a custom `X-MailMaster` header for state-changing operations.

### Relevant Endpoints
| Endpoint | Method | Description | Source |
| :--- | :--- | :--- | :--- |
| `/api/saved-password` | `POST` | Triggers the discovery of existing OS passwords for a new account setup. | [mailmaster/app.py:246-257](mailmaster/app.py#L246-L257) |
| `/api/accounts/imap` | `POST` | Validates IMAP credentials and stores them securely via `accounts.set_password`. | [mailmaster/app.py:221-244](mailmaster/app.py#L221-L244) |

### Security Measures
MailMaster implements a request guard to prevent Cross-Site Request Forgery (CSRF) and DNS rebinding attacks. It validates that the `Host` header is `localhost` or `127.0.0.1` and ensures that all modification requests (POST, DELETE, etc.) include a specific header.
Sources: [mailmaster/app.py:43-52](mailmaster/app.py#L43-L52)

```python
@app.before_request
def guard_local_requests():
    if request.host.split(":")[0] not in ("localhost", "127.0.0.1"):
        return "Forbidden", 403
    if request.method in ("POST", "PUT", "PATCH", "DELETE") and request.headers.get("X-MailMaster") != "1":
        return jsonify({"error": "Request not allowed."}), 403
    return None
```

Sources: [mailmaster/app.py:46-51](mailmaster/app.py#L46-L51)

## User Interface Integration

The frontend provides specialized controls for handling passwords, including visibility toggles and the discovery trigger.

*  **Paste Management**: The UI includes individual "Paste" buttons for every field and a "Paste all settings" feature that parses account details from the clipboard. Sources: [mailmaster/static/app.js:189-205](mailmaster/static/app.js#L189-L205)
*  **Password Visibility**: A toggle allows users to switch the password input type between `password` and `text`. Sources: [mailmaster/static/app.js:337](mailmaster/static/app.js#L337)
*  **Discovery Feedback**: The interface displays specific hints and status messages (e.g., "Looking… approve the request from your computer") during the Keychain search process. Sources: [mailmaster/static/app.js:210-218](mailmaster/static/app.js#L210-L218)

Password and Keychain Management ensures that user credentials remain local to the machine, utilizing OS-level security features to protect data while providing a convenient discovery mechanism for existing account details.
