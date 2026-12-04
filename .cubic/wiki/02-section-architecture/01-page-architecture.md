---
title: "High-Level Architecture"
wiki_page_id: "page-architecture"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/classifier.py](mailmaster/classifier.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [README.md](README.md)
</details>

# High-Level Architecture

MailMaster is a desktop-based email management application that aggregates multiple email accounts—including Outlook, Gmail, iCloud, and IMAP—into a single interface. It provides local classification, bulk unsubscribe capabilities, and sender-based grouping without relying on a centralized MailMaster server.

The system operates as a local web application. A Python-based backend serves a Flask API and manages email provider connections, while a frontend built with HTML, CSS, and vanilla JavaScript provides the user interface. The application is packaged for desktop use using `pywebview`, which renders the local web app in a native window.

Sources: [README.md:1-20](README.md#L1-L20), [mailmaster/desktop.py:10-15](mailmaster/desktop.py#L10-L15), [mailmaster/app.py:1-10](mailmaster/app.py#L1-L10)

## System Components

MailMaster consists of three primary layers: the Desktop Wrapper, the Local API Server, and the Frontend Interface.

### Component Overview

| Component | Responsibility | Key Files |
| :--- | :--- | :--- |
| **Desktop Wrapper** | Bootstraps the local server, manages the native window, and provides system-level API access (clipboard). | `desktop.py`, `config.py` |
| **Local API Server** | Handles authentication, fetches emails from providers, performs local classification, and executes mail actions (delete/unsubscribe). | `app.py`, `imap_provider.py`, `classifier.py` |
| **Frontend** | Renders the dashboard, manages local state, and interacts with the API server. | `app.js`, `index.html`, `style.css` |

Sources: [mailmaster/desktop.py:86-118](mailmaster/desktop.py#L86-L118), [mailmaster/app.py:27-50](mailmaster/app.py#L27-L50), [README.md:144-156](README.md#L144-L156)

### Component Relationship Diagram
The following diagram illustrates how the desktop entry point initializes the local infrastructure.

```mermaid
flowchart TD
    Start[Main Entry Point] --> Log[Setup Logging]
    Log --> Ping{Server Running?}
    Ping -- No --> StartSrv[Start Flask Server]
    Ping -- Yes --> Window{Use Browser?}
    StartSrv --> Window
    Window -- No --> Webview[Create pywebview Window]
    Window -- Yes --> Browser[Open System Browser]
    Webview --> API[Local API Server]
    Browser --> API
    API --> Providers[Email Providers]
```

Sources: [mailmaster/desktop.py:86-118](mailmaster/desktop.py#L86-L118)

## Data Flow and API Management

The application follows a request-response model where the frontend polls or triggers actions against the local Flask server. To ensure security, the server validates that requests originate from `localhost` and include a specific `X-MailMaster` header to prevent CSRF attacks from external browsers.

Sources: [mailmaster/app.py:42-50](mailmaster/app.py#L42-L50)

### Email Fetching and Classification
When the user triggers a refresh, the backend fetches messages in parallel across all configured accounts. Each message is processed by the local classifier before being stored in the volatile `STORE` dictionary.

1. **Fetch**: `app.py` uses a `ThreadPoolExecutor` to call provider-specific fetch methods (IMAP or Microsoft Graph).
2. **Normalize**: Raw email data is converted into a standard internal format.
3. **Classify**: The `classifier.py` module assigns a category (e.g., Priority, Transactions, Junk) based on keywords and headers.
4. **Serve**: The frontend requests `/api/summary` to receive the categorized list.

Sources: [mailmaster/app.py:73-95](mailmaster/app.py#L73-L95), [mailmaster/classifier.py:37-75](mailmaster/classifier.py#L37-L75)

### Classification Logic Flow
The classifier uses a specific order of precedence to determine the category of an email.

```mermaid
flowchart TD
    M[New Message] --> Folder{Folder?}
    Folder -- Junk --> Junk[Junk Category]
    Folder -- Deleted --> Del[Deleted Mail Category]
    Folder -- Inbox --> Prio{Flagged/High?}
    Prio -- Yes --> Priority[Priority Category]
    Prio -- No --> Trans{Transaction Keywords?}
    Trans -- Yes --> Transactions[Transactions Category]
    Trans -- No --> Promo{Promo Keywords?}
    Promo -- Yes --> Promotions[Promotions Category]
    Promo -- No --> Bulk{List Headers?}
    Bulk -- Yes --> List[Mailing List Category]
    Bulk -- No --> Auto{Automated Sender?}
    Auto -- Yes --> Unclass[Unclassified Category]
    Auto -- No --> Priority
```

Sources: [mailmaster/classifier.py:37-75](mailmaster/classifier.py#L37-L75)

## Provider Integration

MailMaster supports two primary communication protocols for email management.

### IMAP/SMTP Provider
The `imap_provider.py` module handles standard IMAP accounts (Gmail, iCloud, Yahoo). It uses `imaplib` for fetching and `smtplib` for sending unsubscribe requests. It features a "special-use" detection logic to find folders like Trash and Junk across different providers.
Sources: [mailmaster/imap_provider.py:1-60](mailmaster/imap_provider.py#L1-L60)

### Microsoft Graph Provider
Outlook and Microsoft 365 accounts are handled via the Microsoft Graph API. The architecture uses a Public Client flow, requiring a `CLIENT_ID` but no client secret, allowing users to sign in via their system web browser.
Sources: [mailmaster/app.py:136-150](mailmaster/app.py#L136-L150), [README.md:112-126](README.md#L112-L126)

## Security and Storage

MailMaster adheres to a "local-only" data principle. No data is sent to MailMaster-owned servers.

*  **Account Credentials**: Passwords for IMAP accounts are stored in the system's secure storage (macOS Keychain or Windows Credential Manager).
*  **OAuth Tokens**: Microsoft authentication tokens are cached locally in `token_cache.json`.
*  **Configuration**: Settings and account metadata are stored in `settings.json` and `accounts.json` within the application data directory.
*  **Request Guarding**: The backend restricts incoming traffic to the loopback interface (`127.0.0.1`).

Sources: [mailmaster/config.py:22-40](mailmaster/config.py#L22-L40), [mailmaster/app.py:42-50](mailmaster/app.py#L42-L50), [README.md:92-102](README.md#L92-L102)

## Unsubscribe System

The unsubscribe feature identifies multiple methods for removing a user from a mailing list based on RFC 2369 and RFC 8058 headers.

```mermaid
sequenceDiagram
    participant UI as Frontend
    participant API as Local API
    participant US as Unsubscribe Module
    participant Prov as Email Provider
    UI->>API: POST /api/unsubscribe
    API->>US: perform(options)
    alt One-Click (RFC 8058)
        US->>API: POST to one_click_url
        API-->>UI: Status: Done
    else Mailto
        US->>Prov: Send SMTP Unsubscribe
        Prov-->>UI: Status: Done
    else Link-Based
        US-->>UI: Status: open_link (Open Browser)
    end
```

Sources: [mailmaster/unsubscribe.py:46-73](mailmaster/unsubscribe.py#L46-L73), [mailmaster/static/app.js:296-320](mailmaster/static/app.js#L296-L320)

## Summary
The MailMaster architecture is a decentralized, local-first system that combines a Python backend for complex mail operations with a modern web frontend. By leveraging local classification and native system integration for credential storage, it provides a unified email management experience while maintaining user privacy and data security.
