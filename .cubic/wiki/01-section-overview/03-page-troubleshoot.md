---
title: "Troubleshooting Guide"
wiki_page_id: "page-troubleshoot"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)

</details>

# Troubleshooting Guide

This Troubleshooting Guide provides solutions for common issues encountered while using or developing MailMaster. It covers network connectivity, account authentication failures, and environment configuration errors.

The guide identifies specific symptoms and maps them to architectural components such as the local Flask server, the `imap_provider` module, and the desktop window management.

## Connection and Port Issues

MailMaster operates as a local web server, usually on port 3500. If this port is occupied, the application cannot start its background service.

### Port Conflicts
If you see the error **"Port 3500 is being used by another program"**, the application failed the `_port_free()` check in `desktop.py`. To resolve this:
1. Identify and close the program using the port.
2. Alternatively, change the port by setting the `PORT` environment variable in a `.env` file located in the `DATA_DIR`.
3. If the port changes, you must update the Microsoft redirect URI to match the new port (e.g., `http://localhost:3600/auth/callback`).

Sources: [README.md:95-97](README.md#L95-L97), [mailmaster/desktop.py:101-104](mailmaster/desktop.py#L101-L104), [mailmaster/config.py:53](mailmaster/config.py#L53)

### Local Server Security
MailMaster implements a guard to prevent Cross-Site Request Forgery (CSRF) and DNS rebinding attacks. Requests are rejected if:
- The `Host` header is not `localhost` or `127.0.0.1`.
- State-changing requests (POST, PUT, DELETE) lack the `X-MailMaster: 1` header.

Sources: [mailmaster/app.py:44-52](mailmaster/app.py#L44-L52)

```mermaid
flowchart TD
    Req[Incoming Request] --> Guard{guard_local_requests}
    Guard -- Host not localhost --> Deny[Return 403 Forbidden]
    Guard -- Method POST/PUT/DELETE --> Header{X-MailMaster Header?}
    Header -- No --> Deny
    Header -- Yes --> Allow[Process API Request]
    Guard -- Host OK & GET --> Allow
```

The diagram shows the request validation logic performed by the local Flask server. Sources: [mailmaster/app.py:44-52](mailmaster/app.py#L44-L52)

## Account Authentication Failures

Authentication issues typically stem from incorrect credential types or missing provider configurations.

### App Password Requirements
Standard account passwords often fail for providers like Gmail, iCloud, and Yahoo. These services require **App Passwords** when 2-Step Verification is enabled.

| Provider | Requirement | Setup Link / Location |
| :--- | :--- | :--- |
| **Gmail** | App Password | [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords) |
| **iCloud** | App-specific Password | [account.apple.com](https://account.apple.com) Sign-In & Security |
| **Yahoo** | App Password | Yahoo Account Security → Generate app password |

Sources: [README.md:46-51](README.md#L46-L51), [mailmaster/static/app.js:5-8](mailmaster/static/app.js#L5-L8)

### Microsoft / Outlook Sign-in Issues
If the Outlook button is disabled or fails, check the `CLIENT_ID` configuration.
- Official builds include a built-in `CLIENT_ID`.
- Custom builds require a `CLIENT_ID` in `mailmaster/build_info.py` or as an environment variable.
- Sign-in happens in the system browser to reuse existing sessions. If the browser does not open, check the logs.

Sources: [README.md:83-93](README.md#L83-L93), [mailmaster/app.py:130-135](mailmaster/app.py#L130-L135), [mailmaster/config.py:46-50](mailmaster/config.py#L46-L50)

## Application Data and Logs

When reporting issues that aren't solved by credential checks, you must examine the application logs and data files.

### Data Locations
MailMaster stores its configuration, logs, and token caches in platform-specific folders.

- **macOS:** `~/Library/Application Support/MailMaster/`
- **Windows:** `%APPDATA%\MailMaster\`
- **Linux/Source:** Project root or `~/.config/mailmaster`

Sources: [README.md:73-77](README.md#L73-L77), [mailmaster/config.py:32-41](mailmaster/config.py#L32-L41)

### Key Data Files
| File | Purpose |
| :--- | :--- |
| `mailmaster.log` | Records application errors and startup sequences. |
| `accounts.json` | Stores the list of connected accounts (excluding passwords). |
| `settings.json` | Stores message load limits (Max Inbox/Junk/Deleted). |
| `token_cache.json` | Stores Microsoft OAuth session tokens. |

Sources: [README.md:73-81](README.md#L73-L81), [mailmaster/config.py:58-61](mailmaster/config.py#L58-L61)

## IMAP Provider Errors

Connectivity errors during mail synchronization are handled in `imap_provider.py`. Common errors include timeout or folder discovery failures.

### Folder Discovery
MailMaster attempts to find Junk and Trash folders using IMAP flags (e.g., `\Junk`, `\Trash`) and then by common names. If a folder is missing, synchronization for that category will skip.
Sources: [mailmaster/imap_provider.py:65-90](mailmaster/imap_provider.py#L65-L90)

### Connection Sequence
The following sequence diagram illustrates the connection and folder discovery flow for an IMAP account.

```mermaid
sequenceDiagram
    participant App as app.py
    participant Prov as imap_provider.py
    participant Srv as IMAP Server
    App->>Prov: connect(acc)
    Prov->>Srv: IMAP4_SSL Connect
    Srv-->>Prov: Connection OK
    Prov->>Srv: login(user, pass)
    Srv-->>Prov: Auth Success
    App->>Prov: special_folders(M)
    Prov->>Srv: LIST "" "*"
    Srv-->>Prov: List of folders + flags
    Note right of Prov: Matches flags or names<br/>(Junk, Trash, etc.)
```

Sources: [mailmaster/imap_provider.py:39-90](mailmaster/imap_provider.py#L39-L90)

## Diagnostic Procedures

If the application behavior is inconsistent, follow these steps:

1. **Check Version:** Verify the version in the UI header matches the latest release.
2. **Run with Browser:** If the window fails to render on Windows, run `MailMaster.exe --browser` to force the UI into your default web browser.
3. **Inspect Logs:** Open `mailmaster.log` in the data directory and look for `ERROR` or `WARNING` entries related to `werkzeug` or `imaplib`.
4. **Test Demo Mode:** Set `DEMO_MODE=1` in your `.env` file to verify if the UI and local server function correctly without external network dependencies.

Sources: [README.md:98-100](README.md#L98-L100), [mailmaster/desktop.py:114-118](mailmaster/desktop.py#L114-L118), [mailmaster/config.py:56](mailmaster/config.py#L56)

MailMaster relies on local storage and direct provider connections. Resolving port conflicts and ensuring the use of App Passwords fixes the majority of user-facing issues.
