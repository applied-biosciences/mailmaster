---
title: "Security and Privacy Model"
wiki_page_id: "page-security"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [mailmaster/config.py](mailmaster/config.py)
- [README.md](README.md)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
</details>

# Security and Privacy Model

MailMaster operates as a local-first email client where all mail processing occurs on your computer. The application connects directly to email providers without an intermediary MailMaster server. It stores account lists, sign-in tokens, and settings in local application data folders, while sensitive credentials like passwords reside in the operating system's native secure storage.

Sources: [README.md:21-21](README.md#L21), [README.md:65-65](README.md#L65)

## Local-Only Architecture

The application runs a local Flask server on `127.0.0.1` (localhost). This architecture ensures that email data stays on the user's machine. By default, the server binds only to the loopback interface to prevent other devices on the same network from accessing the mailboxes.

Sources: [mailmaster/app.py:339-341](mailmaster/app.py#L339-L341), [mailmaster/desktop.py:19-19](mailmaster/desktop.py#L19)

### Request Protection Mechanism
The local server implements a `guard_local_requests` function that executes before every request. This function enforces two primary security constraints:
1. It rejects any request where the `Host` header is not `localhost` or `127.0.0.1`. This mitigates DNS rebinding attacks.
2. It requires a custom header `X-MailMaster: 1` for all state-changing methods (POST, PUT, PATCH, DELETE). This prevents Cross-Site Request Forgery (CSRF) from websites open in the user's browser.

Sources: [mailmaster/app.py:42-50](mailmaster/app.py#L42-L50), [CHANGELOG.md:46-48](CHANGELOG.md#L46-L48)

```mermaid
flowchart TD
    A[Incoming Request] --> B{Host is localhost?}
    B -- No --> C[Return 403 Forbidden]
    B -- Yes --> D{Method is POST/PUT/DELETE?}
    D -- No --> E[Process Request]
    D -- Yes --> F{Header X-MailMaster == 1?}
    F -- No --> G[Return 403 Forbidden]
    F -- Yes --> E
```

The diagram shows the request validation logic implemented in `app.py`. Sources: [mailmaster/app.py:42-50](mailmaster/app.py#L42-L50)

## Data Storage and Sensitive Information

MailMaster differentiates between application state and sensitive credentials. The application uses the following storage locations:

| Data Type | Storage Mechanism | Location Example (Mac) |
| :--- | :--- | :--- |
| **Account Metadata** | `accounts.json` | `~/Library/Application Support/MailMaster/` |
| **Microsoft Tokens** | `token_cache.json` | `~/Library/Application Support/MailMaster/` |
| **App Settings** | `settings.json` | `~/Library/Application Support/MailMaster/` |
| **Passwords** | OS Keychain | macOS Keychain / Windows Credential Manager |

Sources: [README.md:65-71](README.md#L65-L71), [mailmaster/config.py:27-31](mailmaster/config.py#L27-L31), [mailmaster/config.py:59-61](mailmaster/config.py#L59-L61)

### Credential Handling
For IMAP providers (Gmail, iCloud, Yahoo), users are instructed to use "App Passwords" rather than primary account passwords. When a user chooses "Use saved password," the application attempts to retrieve credentials from the system's secure storage after the operating system prompts the user for biometric or password approval.

Sources: [README.md:42-50](README.md#L42-L50), [mailmaster/static/app.js:205-217](mailmaster/static/app.js#L205-L217), [CHANGELOG.md:14-17](CHANGELOG.md#L14-L17)

## OAuth and Third-Party Integrations

Outlook and Microsoft 365 accounts utilize OAuth 2.0 via a public client flow. 

### Microsoft Sign-in Flow
The sign-in process opens in the user's default system web browser rather than an embedded view. This allows the reuse of existing sessions in the browser and ensures the application never handles the user's primary Microsoft credentials directly.

Sources: [CHANGELOG.md:19-21](CHANGELOG.md#L19-L21), [mailmaster/app.py:129-135](mailmaster/app.py#L129-L135)

```mermaid
sequenceDiagram
    participant User as User Browser
    participant App as MailMaster App
    participant MS as Microsoft Entra ID
    
    App->>User: Open Auth URI in Browser
    User->>MS: Sign-in / Pick Account
    MS-->>User: Redirect to localhost:3500/auth/callback?state=...
    User->>App: GET /auth/callback
    App->>MS: Exchange code for Token
    MS-->>App: Access & Refresh Tokens
    Note over App: Store tokens in token_cache.json
```

The diagram illustrates the OAuth flow where the browser handles the authentication. Sources: [mailmaster/app.py:136-161](mailmaster/app.py#L136-L161), [mailmaster/config.py:59-59](mailmaster/config.py#L59)

## External Link Safety

MailMaster manages how the application interacts with external web content to prevent unauthorized data exposure:

- **Unsubscribe Link Safety**: The `_is_public_host` function validates URLs before the application performs automated HTTP POST requests for "One-Click" unsubscribing. It blocks requests directed at private, loopback, or reserved IP ranges to prevent Server-Side Request Forgery (SSRF) against the user's internal network.
- **External Link Handling**: Since the desktop window is restricted, the `/api/open-url` endpoint ensures that web links (like unsubscribe pages or help documents) open exclusively in the user's default web browser.

Sources: [mailmaster/unsubscribe.py:32-46](mailmaster/unsubscribe.py#L32-L46), [mailmaster/app.py:108-116](mailmaster/app.py#L108-L116), [mailmaster/static/app.js:31-38](mailmaster/static/app.js#L31-L38)

## Summary

The MailMaster Security and Privacy Model prioritizes local data sovereignty. By binding the application server to `localhost`, implementing strict header validation, and leveraging OS-level secure storage for passwords, the system ensures that email data remains under the user's physical control. The use of App Passwords and OAuth 2.0 flows further minimizes the risk of primary credential exposure.
