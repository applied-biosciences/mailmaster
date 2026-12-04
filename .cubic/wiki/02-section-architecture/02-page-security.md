---
title: "Security and Privacy Model"
wiki_page_id: "page-security"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [tests/test_app_demo.py](tests/test_app_demo.py)
</details>

# Security and Privacy Model

MailMaster implements a local-first security model. The application processes and stores all email data exclusively on your computer. It connects directly to email providers without an intermediary MailMaster server.

## Local Data Residency and Encryption

The application stores configuration and sensitive data in OS-specific application data folders. It protects passwords by using system-native secure storage rather than plain text files.

### Storage Locations
Files such as `accounts.json`, `token_cache.json`, and `settings.json` reside in the following directories:
*  **macOS**: `~/Library/Application Support/MailMaster/`
*  **Windows**: `%APPDATA%\MailMaster\`
Sources: [README.md:65-68](README.md#L65-L68), [mailmaster/config.py:22-31](mailmaster/config.py#L22-L31)

### Credential Management
MailMaster secures credentials based on the account type:
*  **IMAP Accounts (Gmail, iCloud, Yahoo)**: Passwords are kept in the **macOS Keychain** or **Windows Credential Manager**.
*  **Outlook/Microsoft 365**: Uses OAuth tokens stored in `token_cache.json`.
Sources: [README.md:70-72](README.md#L70-L72), [CHANGELOG.md:58-60](CHANGELOG.md#L58-L60)

## Network Security and Request Guarding

The application runs a local Flask server on `localhost` (default port 3500). It implements specific guards to prevent external websites from interacting with the local API.

### Request Validation
The `guard_local_requests` function validates every incoming request to the local server. It enforces two primary restrictions:
1.  **Host Validation**: Rejects any request where the host is not `localhost` or `127.0.0.1`. This prevents DNS rebinding attacks.
2.  **Custom Header Requirement**: All state-changing methods (POST, PUT, PATCH, DELETE) must include a custom `X-MailMaster: 1` header. This prevents Cross-Site Request Forgery (CSRF) because standard web forms and scripts from other origins cannot set custom headers.
Sources: [mailmaster/app.py:46-56](mailmaster/app.py#L46-L56), [tests/test_app_demo.py:8-8](tests/test_app_demo.py#L8), [tests/test_app_demo.py:53-59](tests/test_app_demo.py#L53-L59)

```mermaid
flowchart TD
    Req[Incoming Request] --> HostCheck{Host is localhost?}
    HostCheck -- No --> Deny403[Return 403 Forbidden]
    HostCheck -- Yes --> MethodCheck{Is POST/PUT/DELETE?}
    MethodCheck -- No --> Allow[Allow Request]
    MethodCheck -- Yes --> HeaderCheck{Header X-MailMaster == 1?}
    HeaderCheck -- No --> Deny403_2[Return 403 Forbidden]
    HeaderCheck -- Yes --> Allow
```

The diagram shows the logic used by the local server to verify that requests originate from the MailMaster interface. Sources: [mailmaster/app.py:46-56](mailmaster/app.py#L46-L56)

## Authentication Flow

MailMaster uses different authentication mechanisms depending on the provider's security requirements.

### Microsoft OAuth
Outlook and Microsoft 365 accounts use a public client flow (OAuth 2.0).
*  **No Client Secret**: The desktop app uses a public client ID and does not require a secret.
*  **Browser-Based Login**: The sign-in process opens in the user's default web browser to reuse existing sessions.
*  **Redirect**: Successful authentication redirects to a local callback URL: `http://localhost:3500/auth/callback`.
Sources: [README.md:86-90](README.md#L86-L90), [mailmaster/app.py:128-150](mailmaster/app.py#L128-L150), [CHANGELOG.md:41-44](CHANGELOG.md#L41-L44)

### IMAP App Passwords
For providers like Gmail, iCloud, and Yahoo, the application mandates the use of **App Passwords** rather than primary account passwords. This provides a layer of isolation for the application's access.
Sources: [README.md:36-41](README.md#L36-L41), [mailmaster/static/app.js:5-10](mailmaster/static/app.js#L5-L10)

## Unsubscribe Safety

The unsubscription module implements security checks to prevent Server-Side Request Forgery (SSRF) when interacting with links found in untrusted emails.

### Host Verification
Before performing a "one-click" unsubscribe (HTTP POST), the system validates the target URL. The `_is_public_host` function checks the hostname to ensure the IP address is not private, loopback, or reserved. This prevents malicious emails from triggering requests to other services on the user's local network.
Sources: [mailmaster/unsubscribe.py:33-48](mailmaster/unsubscribe.py#L33-L48)

```mermaid
sequenceDiagram
    participant U as User
    participant A as App Server
    participant E as External Provider
    U->>A: Click Unsubscribe
    A->>A: Parse List-Unsubscribe Header
    A->>A: Validate Host (is public IP?)
    alt Host is Public
        A->>E: POST (One-Click)
        E-->>A: 200 OK
        A-->>U: Success Toast
    else Host is Private/Local
        A-->>U: Block Request (Security)
    end
```

The sequence diagram illustrates the safety check performed before an automated HTTP unsubscription. Sources: [mailmaster/unsubscribe.py:54-65](mailmaster/unsubscribe.py#L54-L65)

## Security Configuration Summary

| Feature | Implementation | Source |
| :--- | :--- | :--- |
| **Local Server Binding** | Binds only to `127.0.0.1` | [mailmaster/app.py:288](mailmaster/app.py#L288) |
| **CSRF Protection** | `X-MailMaster` custom header check | [mailmaster/app.py:53](mailmaster/app.py#L53) |
| **Credential Storage** | OS Keychain / Credential Manager | [mailmaster/config.py:70](mailmaster/config.py#L70) |
| **SSRF Prevention** | Private IP blocking in `unsubscribe.py` | [mailmaster/unsubscribe.py:33](mailmaster/unsubscribe.py#L33) |
| **OAuth Security** | Public client flow, no client secret | [mailmaster/config.py:51](mailmaster/config.py#L51) |

MailMaster ensures privacy by keeping all mail data on the local machine and protects the local API from browser-based attacks through strict host and header validation.
