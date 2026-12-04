---
title: "Troubleshooting"
wiki_page_id: "page-troubleshoot"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)

</details>

# Troubleshooting

The troubleshooting system in MailMaster addresses connectivity, startup, and security issues across its local desktop environment and various email providers. It utilizes a combination of local log files, built-in diagnostic pings, and specific error messaging within the user interface to help you resolve common problems.

Reliable operation depends on the local Flask server correctly binding to its designated port and establishing secure IMAP or Microsoft Graph connections. Errors are categorized into startup failures, account-specific connection issues, and security-related blocks.

## Startup and Port Issues

MailMaster requires a specific local port (default 3500) to host its internal API and web interface. If this port is occupied, the application cannot start its local server.

### Conflict Resolution
If you see the error **"Port 3500 is being used by another program"**, you must either close the conflicting application or reconfigure MailMaster to use a different port. To change the port:
1. Locate the data folder for your operating system.
2. Create or edit a `.env` file in that folder.
3. Add the line `PORT=3600` (or any other available port).
4. Restart the application.

Sources: [README.md:104-106](README.md#L104-L106), [mailmaster/config.py:44](mailmaster/config.py#L44)

### Startup Verification Flow
The desktop entry point performs several checks before launching the interface.

```mermaid
flowchart TD
    Start[Launch MailMaster] --> PingCheck{Is server running?}
    PingCheck -- Yes --> OpenUI[Open Window/Browser]
    PingCheck -- No --> PortCheck{Is port free?}
    PortCheck -- No --> ErrorDisp[Show Port Error]
    PortCheck -- Yes --> StartSrv[Start Local Flask Server]
    StartSrv --> Wait{Wait for Ping}
    Wait -- Success --> OpenUI
    Wait -- Timeout --> ErrorDisp
```

The application uses a `_ping()` function to verify if an existing MailMaster instance is already responding on the configured port. Sources: [mailmaster/desktop.py:73-81](mailmaster/desktop.py#L73-L81), [mailmaster/desktop.py:84-91](mailmaster/desktop.py#L84-L91)

## Connection and Account Failures

Account connection issues usually stem from incorrect credentials or provider-specific security requirements. MailMaster distinguishes between IMAP failures and Microsoft authentication flows.

### Provider-Specific Requirements
Most modern providers block standard passwords. You must use an **App Password** for the following providers:
*  **Gmail**: Requires 2-Step Verification and a generated App Password.
*  **iCloud**: Requires an App-Specific Password.
*  **Yahoo**: Requires a generated App Password.

Sources: [README.md:65-72](README.md#L65-L72), [mailmaster/static/app.js:5-10](mailmaster/static/app.js#L5-L10)

### Diagnostic Information
The application provides feedback through several channels:
*  **UI Banners**: Errors detected during mail fetching appear at the top of the main window.
*  **Account List**: The "Accounts" modal shows the specific error message returned by the provider for each account.
*  **Logs**: Detailed technical errors are recorded in `mailmaster.log`.

| OS | Log File Location |
| :--- | :--- |
| **macOS** | `~/Library/Application Support/MailMaster/mailmaster.log` |
| **Windows** | `%APPDATA%\MailMaster\mailmaster.log` |

Sources: [README.md:89-91](README.md#L89-L91), [mailmaster/static/app.js:207-210](mailmaster/static/app.js#L207-L210), [mailmaster/config.py:59](mailmaster/config.py#L59)

### Connection Logic

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant Srv as Local Server
    participant Prov as Email Provider
    UI->>Srv: POST /api/accounts/imap
    Srv->>Prov: IMAP SSL Connect/Login
    Note right of Prov: Validates App Password
    Prov-->>Srv: OK / NO (Authentication Failed)
    Srv-->>UI: Success or 400 Error + Hint
```

Sources: [mailmaster/app.py:257-279](mailmaster/app.py#L257-L279), [mailmaster/imap_provider.py:30-41](mailmaster/imap_provider.py#L30-L41)

## Security and Browser Blocks

MailMaster includes protection mechanisms to prevent unauthorized access from external websites and to handle browser-related limitations.

### Request Guarding
To prevent Cross-Site Request Forgery (CSRF) or DNS-rebinding attacks, the local server validates every request:
1. It verifies the `Host` header is either `localhost` or `127.0.0.1`.
2. It requires a custom `X-MailMaster: 1` header for all state-changing methods (POST, PUT, DELETE).

If these conditions are not met, the server returns a `403 Forbidden` response. Sources: [mailmaster/app.py:40-49](mailmaster/app.py#L40-L49)

### Browser Environment Issues
When running in a standard web browser instead of the native desktop window:
*  **Clipboard Access**: Browsers may block `navigator.clipboard.readText()`. If blocked, the UI prompts you to use keyboard shortcuts (Cmd+V/Ctrl+V).
*  **Window Interaction**: The `--browser` flag allows you to bypass native window issues if the desktop environment fails to render the application.

Sources: [mailmaster/static/app.js:37-43](mailmaster/static/app.js#L37-L43), [mailmaster/desktop.py:129-138](mailmaster/desktop.py#L129-L138)

## Unsubscribe Troubleshooting

Unsubscribe actions can fail if the sender does not provide standard headers or if the provider rejects the automated request.

| Result Status | Meaning | Action Required |
| :--- | :--- | :--- |
| `done` | Successfully sent email or POST request. | No further action. |
| `open_link` | Sender requires manual confirmation. | Click the "Confirm on their site" button. |
| `failed` | No headers found or network error. | Use the manual link inside the email body. |

Sources: [mailmaster/unsubscribe.py:52-73](mailmaster/unsubscribe.py#L52-L73), [mailmaster/static/app.js:341-352](mailmaster/static/app.js#L341-L352)

### SSRF Protection
The unsubscribe module prevents Server-Side Request Forgery (SSRF) by verifying that unsubscribe URLs resolve to public IP addresses. It blocks requests to private, loopback, or link-local networks to ensure the application does not probe your local network. Sources: [mailmaster/unsubscribe.py:31-45](mailmaster/unsubscribe.py#L31-L45)

Effective troubleshooting involves checking the `mailmaster.log` for specific tracebacks and ensuring that provider-specific security settings, such as App Passwords, are correctly configured. By default, the application stores all configuration and logs in the local `DATA_DIR` to maintain user privacy. Sources: [README.md:108](README.md#L108), [mailmaster/config.py:27-37](mailmaster/config.py#L27-L37)
