---
title: "Introduction to MailMaster"
wiki_page_id: "page-intro"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/classifier.py](mailmaster/classifier.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
</details>

# Introduction to MailMaster

MailMaster is a cross-platform desktop application that consolidates and organizes email from multiple providers into a single interface. It connects directly to email providers without an intermediary server, ensuring all mail data remains on the user's local computer. The application supports Outlook, Gmail, iCloud, Yahoo, and standard IMAP accounts, offering features such as automated classification, bulk deletion, and one-click unsubscription. 

Sources: [README.md:1-15](README.md#L1-L15), [mailmaster/app.py:1-5](mailmaster/app.py#L1-L5), [mailmaster/desktop.py:1-5](mailmaster/desktop.py#L1-L5)

## System Architecture

MailMaster utilizes a hybrid architecture combining a Python-based backend server with a web-based frontend. The application consists of a local Flask web server and a native desktop window (provided by `pywebview`) that renders the interface.

```mermaid
flowchart TD
    subgraph Desktop_Client["Desktop Client (Local Computer)"]
        UI[Web Interface / pywebview]
        Server[Flask Web Server]
        Storage[Local File Storage / OS Keychain]
    end

    subgraph Providers["Email Providers"]
        MS[Microsoft Graph API]
        IMAP[IMAP/SMTP Servers]
    end

    UI <-->|Local API Requests| Server
    Server <-->|OAuth/IMAP/SMTP| Providers
    Server <-->|Store Accounts/Settings| Storage
```

This diagram illustrates the local execution environment of MailMaster and its direct connections to external email services.
Sources: [mailmaster/desktop.py:6-14](mailmaster/desktop.py#L6-L14), [mailmaster/app.py:27-32](mailmaster/app.py#L27-L32), [README.md:11-13](README.md#L11-L13)

### Core Components

The application logic is distributed across several specialized modules:

| Component | Responsibility |
|---|---|
| `desktop.py` | Entry point. Starts the local server and manages the application window. |
| `app.py` | Web server and internal REST API handler. |
| `classifier.py` | Provides sorting rules to categorize emails based on keywords and headers. |
| `imap_provider.py` | Handles communication with Gmail, iCloud, Yahoo, and IMAP servers. |
| `ms_provider.py` | Interfaces with Microsoft Graph for Outlook/Microsoft 365 accounts. |
| `unsubscribe.py` | Processes List-Unsubscribe headers for automated unsubscription logic. |

Sources: [README.md:135-146](README.md#L135-L146), [mailmaster/app.py:10-25](mailmaster/app.py#L10-L25)

## Data Flow and Storage

MailMaster does not store full email contents permanently; it maintains a localized state of fetched messages in memory.

### Application Initialization
When you start `desktop.py`, the system checks if the predefined port (default 3500) is free. If the port is available, it starts a daemonized Flask thread. The desktop window initializes and points to `http://localhost:3500`.

Sources: [mailmaster/desktop.py:68-84](mailmaster/desktop.py#L68-L84), [mailmaster/config.py:53](mailmaster/config.py#L53)

### Storage Locations
Sensitive data like passwords are stored in system-level managers rather than plain text.

*  **Configuration Files:** Accounts (`accounts.json`), settings (`settings.json`), and logs (`mailmaster.log`) are stored in the application data folder (`~/Library/Application Support/MailMaster/` on macOS or `%APPDATA%\MailMaster\` on Windows).
*  **Credentials:** Gmail/IMAP passwords reside in the macOS Keychain or Windows Credential Manager.
*  **Tokens:** Microsoft OAuth tokens are cached in `token_cache.json`.

Sources: [README.md:73-81](README.md#L73-L81), [mailmaster/config.py:22-38](mailmaster/config.py#L22-L38)

## Email Classification Logic

The `classifier.py` module sorts incoming messages into eight distinct categories. It analyzes the subject line, message headers (like `List-ID`), and a body preview.

```mermaid
flowchart TD
    A[New Message] --> B{In Junk Folder?}
    B -- Yes --> Junk[Junk]
    B -- No --> C{In Trash Folder?}
    C -- Yes --> Trash[Deleted Mail]
    C -- No --> D{Important/Flagged?}
    D -- Yes --> Priority[Priority]
    D -- No --> E{Match Transaction Keywords?}
    E -- Yes --> Trans[Transactions]
    E -- No --> F{Match Promo Keywords?}
    F -- Yes --> Promo[Promotions]
    F -- No --> G{Has Unsubscribe Header?}
    G -- Yes --> List[Mailing List]
    G -- No --> H[Unclassified]
```

The classification flow prioritizes folder status and explicit user priority flags before applying keyword-based rules.
Sources: [mailmaster/classifier.py:5-48](mailmaster/classifier.py#L5-L48)

### Classification Criteria examples
*  **Transactions:** Triggered by words like "receipt", "invoice", "shipped", or "statement".
*  **Updates:** Triggered by "security alert", "password", or "verify" from automated senders.
*  **Promotions:** Triggered by "% off", "sale", or "coupon".

Sources: [mailmaster/classifier.py:10-26](mailmaster/classifier.py#L10-L26)

## Unsubscribe Module

The `unsubscribe.py` module supports RFC 2369 and RFC 8058 standards to provide a unified unsubscription experience.

1.  **Parsing:** The system extracts URLs and mailto links from the `List-Unsubscribe` and `List-Unsubscribe-Post` headers.
2.  **Method Selection:** It prioritizes the "one-click" method, followed by "email" (mailto), and finally the "link" method.
3.  **Execution:**
  *  **One-Click:** Sends a POST request with the required headers.
  *  **Email:** Dispatches an automated email to the provider's unsubscribe address.
  *  **Link:** Opens the provider's unsubscription page in the user's default browser.

Sources: [mailmaster/unsubscribe.py:1-68](mailmaster/unsubscribe.py#L1-L68), [mailmaster/app.py:177-183](mailmaster/app.py#L177-L183)

## Configuration and Environment

MailMaster uses a hierarchical configuration system, loading settings from environment variables, `.env` files, and built-in defaults.

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3500` | The local port for the Flask server. |
| `DATA_DIR` | OS Dependent | Root directory for application data and configuration. |
| `MAX_MESSAGES`| `300` | Maximum inbox messages to fetch per account. |
| `DEMO_MODE` | `0` | If set to `1`, loads sample accounts for demonstration. |
| `CLIENT_ID` | (Built-in) | The Microsoft Application ID used for Outlook sign-ins. |

Sources: [mailmaster/config.py:48-60](mailmaster/config.py#L48-L60), [README.md:85-88](README.md#L85-L88)

## Security and Privacy

A fundamental architectural constraint of MailMaster is the local processing of data.

*  **No Central Server:** Email credentials and message data are never transmitted to MailMaster developers.
*  **Request Guarding:** The Flask backend includes a `guard_local_requests` function. This validates that incoming requests originate from `localhost` and include a custom `X-MailMaster` header to prevent Cross-Site Request Forgery (CSRF).
*  **SSRF Protection:** The unsubscribe module validates that HTTP unsubscription hosts are public. It blocks requests to private or loopback IP ranges to prevent Server-Side Request Forgery.

Sources: [mailmaster/app.py:33-40](mailmaster/app.py#L33-L40), [mailmaster/unsubscribe.py:33-47](mailmaster/unsubscribe.py#L33-L47), [README.md:71-72](README.md#L71-L72)

## Summary

MailMaster serves as a local productivity tool for email management, emphasizing privacy by keeping data on the user's machine. Its architecture leverages standard protocols (IMAP/SMTP/OAuth) and modern web technologies to provide an integrated experience across diverse email providers. Through automated classification and unified unsubscription, it simplifies the process of organizing and cleaning large volumes of email.
