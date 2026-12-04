---
title: "High-Level Architecture"
wiki_page_id: "page-arch"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/classifier.py](mailmaster/classifier.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [README.md](README.md)
</details>

# High-Level Architecture

MailMaster is a desktop-based email management application that centralizes multiple email accounts into a single interface for sorting, cleaning, and unsubscribing. The application operates entirely on the user's local machine, connecting directly to email providers via IMAP or Microsoft Graph without an intermediate MailMaster server.

Sources: [README.md:1-12](README.md#L1-L12), [mailmaster/app.py:1-5](mailmaster/app.py#L1-L5)

## System Overview

The architecture consists of a Python-based backend serving a local Flask web application, which is then rendered either in a native OS window using `pywebview` or in a standard web browser. The system is divided into three primary layers: the Desktop Wrapper, the Local Web Server (API), and the Provider Integration layer.

### Core Component Architecture

```mermaid
flowchart TD
    subgraph Desktop_Layer [Desktop Layer]
        DW[Desktop Wrapper: desktop.py]
        UI[User Interface: templates/ & static/]
    end

    subgraph Server_Layer [Server Layer]
        App[Flask App: app.py]
        Config[Config: config.py]
        Store[(Local Memory Store)]
    end

    subgraph Logic_Layer [Logic Layer]
        Cls[Classifier: classifier.py]
        Unsub[Unsubscribe: unsubscribe.py]
    end

    subgraph Provider_Layer [Provider Layer]
        IMAP[IMAP Provider: imap_provider.py]
        MS[MS Provider: ms_provider.py]
    end

    DW --> App
    UI <--> App
    App --> Cls
    App --> Unsub
    App --> IMAP
    App --> MS
    IMAP --> External[External Email Servers]
    MS --> External
```

The diagram above illustrates how the desktop wrapper initializes the local server, which then orchestrates logic between the user interface and the external email providers.
Sources: [mailmaster/desktop.py:12-96](mailmaster/desktop.py#L12-L96), [mailmaster/app.py:27-130](mailmaster/app.py#L27-L130), [README.md:144-158](README.md#L144-L158)

## Desktop and Server Management

The entry point for the application is `desktop.py`. It initializes logging and checks if the local server port (default 3500) is available. If free, it starts the Flask application in a background thread.

### Desktop Execution Flow
1. **Logging Setup**: Redirects output to `mailmaster.log` in the application data folder.
2. **Server Check**: Pings `localhost:3500/api/ping` to see if an instance is already running.
3. **Server Initialization**: Starts the Flask server as a daemon thread.
4. **Window Management**: Uses `webview.create_window` to launch the application interface. It provides a `ClipboardApi` to bridge system clipboard operations to the web view.

Sources: [mailmaster/desktop.py:15-23](mailmaster/desktop.py#L15-L23), [mailmaster/desktop.py:53-73](mailmaster/desktop.py#L53-L73), [mailmaster/desktop.py:88-115](mailmaster/desktop.py#L88-L115)

### Application Security
The local server implements a protection mechanism to prevent CSRF and DNS rebinding attacks. It verifies that the `Host` header is `localhost` or `127.0.0.1` and requires a custom `X-MailMaster: 1` header for all state-changing requests (POST, PUT, DELETE).

Sources: [mailmaster/app.py:44-53](mailmaster/app.py#L44-L53), [tests/test_app_demo.py:53-60](tests/test_app_demo.py#L53-L60)

## Data Processing and Categorization

MailMaster does not use a persistent database for emails. Instead, it maintains a temporary in-memory `STORE` that maps a unique key (`accountId|nativeId`) to normalized message objects.

### The Classification Pipeline
When messages are fetched, they pass through the `classifier.py` module. The classifier applies a sequence of rules to assign one of eight categories: Priority, Transactions, Updates, Promotions, Mailing List, Unclassified, Junk, or Deleted Mail.

| Category | Primary Logic / Keywords |
| :--- | :--- |
| **Priority** | High importance flag, or messages from a person. |
| **Transactions** | Keywords like "receipt", "invoice", "shipped", "tracking". |
| **Updates** | Keywords like "security alert", "password", "verification". |
| **Promotions** | Keywords like "% off", "sale", "discount", "deal". |
| **Mailing List** | Presence of `List-Unsubscribe` or `List-ID` headers. |
| **Junk** | Items located in the provider's Junk/Spam folder. |
| **Deleted Mail** | Items located in the provider's Trash/Deleted Items folder. |
| **Unclassified** | Automated senders with no clear topic match. |

Sources: [mailmaster/classifier.py:7-75](mailmaster/classifier.py#L7-L75), [mailmaster/app.py:86-90](mailmaster/app.py#L86-L90)

## Unsubscribe System

The unsubscribe functionality supports three distinct methods defined in `unsubscribe.py`:
- **One-Click**: Sends a POST request to the provider's one-click URL (RFC 8058).
- **Email**: Sends a pre-formatted email to a specific address (RFC 2369).
- **Link**: Provides a web link for manual confirmation.

### Unsubscribe Sequence

```mermaid
sequenceDiagram
    participant JS as Frontend (app.js)
    participant API as Flask API (app.py)
    participant U as Unsubscribe Logic
    participant P as IMAP/MS Provider

    JS->>API: POST /api/unsubscribe (id)
    API->>U: parse headers & perform(opts)
    alt is One-Click
        U->>External: HTTP POST (One-Click)
    else is Mailto
        U->>P: send_for_account(to, sub, body)
        P->>External: SMTP Send
    else is Link
        U-->>JS: status: open_link (url)
    end
    U-->>API: Result status
    API-->>JS: JSON status + deleted ids
```

The diagram shows the logic flow for unsubscribing, demonstrating how different header types trigger different backend actions.
Sources: [mailmaster/unsubscribe.py:10-70](mailmaster/unsubscribe.py#L10-L70), [mailmaster/app.py:339-383](mailmaster/app.py#L339-L383), [mailmaster/static/app.js:246-285](mailmaster/static/app.js#L246-L285)

## Provider Integration

Integration with email providers is abstracted through specialized modules. Each provider must implement `fetch`, `fetch_deleted`, `delete`, and `send`.

### IMAP Provider (`imap_provider.py`)
- **Connection**: Uses `imaplib.IMAP4_SSL`.
- **Folder Discovery**: Dynamically identifies Junk and Trash folders by checking special-use flags (e.g., `\Junk`, `\Trash`) or matching common names like "Spam" or "Deleted Items".
- **Batch Deletion**: Processes large delete requests in chunks of 500 UIDs to maintain stability.

Sources: [mailmaster/imap_provider.py:20-56](mailmaster/imap_provider.py#L20-L56), [mailmaster/imap_provider.py:169-188](mailmaster/imap_provider.py#L169-L188)

### Configuration and Storage
Application configuration is managed via environment variables and `.env` files.

| Configuration | Description | File Path |
| :--- | :--- | :--- |
| **ACCOUNTS_FILE** | `accounts.json` storing account metadata. | `DATA_DIR/accounts.json` |
| **TOKEN_CACHE_FILE** | `token_cache.json` for Microsoft OAuth tokens. | `DATA_DIR/token_cache.json` |
| **LOG_FILE** | `mailmaster.log` for execution logs. | `DATA_DIR/mailmaster.log` |
| **Passwords** | System Keychain (Mac) or Credential Manager (Windows). | N/A |

Sources: [mailmaster/config.py:48-58](mailmaster/config.py#L48-L58), [README.md:94-100](README.md#L94-L100)

## Conclusion
The MailMaster architecture prioritizes user privacy by maintaining all data locally and facilitating direct peer-to-peer communication with email servers. By combining a Python/Flask backend with a simplified keyword-based classification system, it provides a performant solution for managing high volumes of email across diverse providers.
