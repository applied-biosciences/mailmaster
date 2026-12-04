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
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [mailmaster/config.py](mailmaster/config.py)
</details>

# Introduction to MailMaster

MailMaster is a desktop application that consolidates multiple email accounts—including Outlook, Gmail, iCloud, and Yahoo—into a single interface for cleaning and organization. The application connects directly to email providers from the user's computer, ensuring that mail data is not stored on external MailMaster servers. Key functionalities include automated mail sorting, bulk deletion, and simplified unsubscription from mailing lists.

Sources: [README.md:1-15](README.md#L1-L15), [mailmaster/app.py:1-4](mailmaster/app.py#L1-L4)

The system follows a local client-server architecture. A Python-based backend server runs on `localhost:3500` (by default) and provides a REST API to a frontend interface rendered in a native desktop window or a standard web browser.

Sources: [mailmaster/desktop.py:17-18](mailmaster/desktop.py#L17-L18), [mailmaster/app.py:1-6](mailmaster/app.py#L1-L6)

## System Architecture

MailMaster operates as a local web service. The `desktop.py` module initializes the application by starting a Flask-based server and opening a GUI window using `pywebview`. If a native window cannot be created, it falls back to the system's default web browser.

Sources: [mailmaster/desktop.py:110-130](mailmaster/desktop.py#L110-L130), [mailmaster/app.py:24-26](mailmaster/app.py#L24-L26)

### Component Overview

| Component | Responsibility |
| :--- | :--- |
| **Desktop Wrapper** (`desktop.py`) | Manages the application lifecycle, starts the local server, and provides a native window interface. |
| **API Server** (`app.py`) | Handles HTTP requests, manages the `STORE` of cached messages, and coordinates between providers. |
| **Providers** (`imap_provider.py`, `ms_provider.py`) | Interface with specific mail protocols (IMAP/SMTP) or APIs (Microsoft Graph) to fetch and modify mail. |
| **Classifier** (`classifier.py`) | Applies heuristic rules to categorize incoming emails based on headers and content. |
| **Unsubscribe Engine** (`unsubscribe.py`) | Parses `List-Unsubscribe` headers and executes unsubscription via HTTP or mailto links. |

Sources: [README.md:162-175](README.md#L162-L175), [mailmaster/app.py:1-20](mailmaster/app.py#L1-L20)

### Application Startup Flow

The following diagram illustrates the startup sequence when a user launches the application:

```mermaid
sequenceDiagram
    participant User
    participant Desktop as desktop.py
    participant Server as app.py
    participant WebView as pywebview Window

    User->>Desktop: Launch App
    Desktop->>Desktop: Setup Logging
    Desktop->>Desktop: Check Port 3500
    Desktop->>Server: Start Flask Server
    Server->>Server: Initialize API Routes
    Desktop->>Desktop: Ping /api/ping
    Desktop->>WebView: Create Window (URL: localhost:3500)
    WebView->>Server: GET /
    Server-->>WebView: Render index.html
```

Sources: [mailmaster/desktop.py:90-135](mailmaster/desktop.py#L90-L135), [mailmaster/app.py:340-345](mailmaster/app.py#L340-L345)

## Mail Classification Logic

The `classifier.py` module automatically sorts messages into eight specific categories. It evaluates the `folder` metadata, `headers`, `subject`, and `preview` text of each normalized message.

Sources: [mailmaster/classifier.py:1-7](mailmaster/classifier.py#L1-L7)

### Categorization Rules

Classification follows a hierarchical priority:
1.  **Folder-based**: Messages in "Trash" become `Deleted Mail`; messages in "Spam" become `Junk`.
2.  **Importance**: Flagged messages or those with "high" importance headers become `Priority`.
3.  **Keywords**: The system searches for specific strings in the subject and body.
  *  **Transactions**: Keywords like "receipt", "invoice", "order".
  *  **Promotions**: Keywords like "% off", "sale", "discount".
4.  **Structural Headers**: Messages containing `list-unsubscribe` or `list-id` headers are categorized as `Mailing List`.
5.  **Automated Patterns**: If the sender address matches patterns like `no-reply@` or `notifications@`, the email is marked as `Updates` (if keywords match) or `Unclassified`.

Sources: [mailmaster/classifier.py:38-75](mailmaster/classifier.py#L38-L75)

## Data Connectivity and Providers

MailMaster connects to accounts via two primary methods: the Microsoft Graph API for Outlook accounts and the IMAP/SMTP protocols for Gmail, iCloud, Yahoo, and other providers.

Sources: [README.md:20-30](README.md#L20-L30), [mailmaster/app.py:50-55](mailmaster/app.py#L50-L55)

### IMAP Provider Implementation
The `imap_provider.py` module uses `imaplib` to fetch messages and `smtplib` to send unsubscription emails. It includes presets for common providers to simplify configuration.

```python
PRESETS = {
    "gmail":  {"label": "Gmail",  "imap_host": "imap.gmail.com",      "imap_port": 993, "smtp_host": "smtp.gmail.com",      "smtp_port": 465},
    "icloud": {"label": "iCloud", "imap_host": "imap.mail.me.com",    "imap_port": 993, "smtp_host": "smtp.mail.me.com",    "smtp_port": 587},
    "yahoo":  {"label": "Yahoo",  "imap_host": "imap.mail.yahoo.com", "imap_port": 993, "smtp_host": "smtp.mail.yahoo.com", "smtp_port": 465},
}
```

Sources: [mailmaster/imap_provider.py:14-19](mailmaster/imap_provider.py#L14-L19)

### Authentication and Security
*  **Microsoft Sign-in**: Reuses existing browser sessions for OAuth2 authentication. It requires a `CLIENT_ID` registered in the Microsoft Entra portal.
*  **App Passwords**: For Gmail, iCloud, and Yahoo, the system requires "app-specific passwords" rather than primary account passwords.
*  **Local Security**: The Flask server validates the `X-MailMaster: 1` header on all mutation requests (POST/DELETE) to prevent Cross-Site Request Forgery (CSRF) from external browser tabs.

Sources: [README.md:31-45](README.md#L31-L45), [mailmaster/app.py:34-45](mailmaster/app.py#L34-L45), [CHANGELOG.md:40-42](CHANGELOG.md#L40-L42)

## Unsubscribe Module

The `unsubscribe.py` module implements RFC 2369 and RFC 8058 standards to provide a unified unsubscription experience.

Sources: [mailmaster/unsubscribe.py:1-5](mailmaster/unsubscribe.py#L1-L5)

### Unsubscribe Methods
The system identifies three unsubscription methods based on email headers:

| Method | Header Requirement | Action |
| :--- | :--- | :--- |
| **One-Click** | `list-unsubscribe-post: list-unsubscribe=one-click` | Sends a POST request to the provided URL. |
| **Email** | `list-unsubscribe: <mailto:...>` | Sends an automated email from the user's account to the sender. |
| **Link** | `list-unsubscribe: <http...>` | Provides a button that opens the sender's unsubscription page in the browser. |

Sources: [mailmaster/unsubscribe.py:10-25](mailmaster/unsubscribe.py#L10-L25), [mailmaster/unsubscribe.py:65-85](mailmaster/unsubscribe.py#L65-L85)

### Request Validation
To prevent Server-Side Request Forgery (SSRF), the unsubscription engine validates the destination host. It blocks requests to private, loopback, or reserved IP addresses.

Sources: [mailmaster/unsubscribe.py:38-55](mailmaster/unsubscribe.py#L38-L55)

## Configuration and Storage

MailMaster stores all configuration and cached data locally on the user's filesystem.

Sources: [README.md:75-80](README.md#L75-L80), [mailmaster/config.py:19-35](mailmaster/config.py#L19-L35)

### File Locations
*  **Mac**: `~/Library/Application Support/MailMaster/`
*  **Windows**: `%APPDATA%\MailMaster\`

### Key Configuration Files
| File | Purpose |
| :--- | :--- |
| `accounts.json` | Stores the list of connected accounts and server settings. |
| `token_cache.json` | Caches Microsoft OAuth tokens for persistent login. |
| `settings.json` | Stores user preferences, such as the number of emails to load per folder. |
| `mailmaster.log` | Records application events and errors for troubleshooting. |

Sources: [README.md:81-85](README.md#L81-L85), [mailmaster/config.py:60-65](mailmaster/config.py#L60-L65)

## Conclusion

MailMaster provides a secure, local-first environment for managing fragmented email identities. By utilizing a local Flask server and protocol-specific providers, it enables complex actions like bulk unsubscription and intelligent classification without exposing user data to third-party servers. The architecture emphasizes privacy by storing credentials in native system keychains and restricting API access to the local application window.

Sources: [README.md:15](README.md#L15), [CHANGELOG.md:40-50](CHANGELOG.md#L40-L50), [mailmaster/app.py:35-40](mailmaster/app.py#L35-L40)
