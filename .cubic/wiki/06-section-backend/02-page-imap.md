---
title: "IMAP Provider Integration"
wiki_page_id: "page-imap"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/classifier.py](mailmaster/classifier.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [tests/test_imap.py](tests/test_imap.py)
- [mailmaster/templates/index.html](mailmaster/templates/index.html)
- [README.md](README.md)
</details>

# IMAP Provider Integration

The IMAP Provider Integration manages communication between MailMaster and standard email services including Gmail, iCloud, Yahoo, and generic IMAP servers. It handles secure connections, folder discovery, message fetching, and synchronization of mail actions such as deletion and sending.

This component acts as a backend service for the local Flask application, translating web-based user requests into IMAP and SMTP commands. It ensures that mail remains on the local machine and interacts directly with the email provider's servers.

Sources: [mailmaster/imap_provider.py:1-12](mailmaster/imap_provider.py#L1-L12), [README.md:14-16](README.md#L14-L16)

## Architecture and Connection Logic

MailMaster utilizes the `imaplib` and `smtplib` libraries to interact with email servers. The system provides pre-configured settings for major providers while allowing manual configuration for others.

### Provider Presets
The integration includes a `PRESETS` dictionary containing default hostnames and ports for common services.

| Provider | IMAP Host | IMAP Port | SMTP Host | SMTP Port |
| :--- | :--- | :--- | :--- | :--- |
| Gmail | imap.gmail.com | 993 | smtp.gmail.com | 465 |
| iCloud | imap.mail.me.com | 993 | smtp.mail.me.com | 587 |
| Yahoo | imap.mail.yahoo.com | 993 | smtp.mail.yahoo.com | 465 |
| Other | (user defined) | 993 | (user defined) | 465 |

Sources: [mailmaster/imap_provider.py:15-20](mailmaster/imap_provider.py#L15-L20)

### Connection Flow
The `connect` function establishes an `IMAP4_SSL` session. It uses the provided email or username and retrieves the password from the local credential store if not provided explicitly.

```mermaid
flowchart TD
    A[Request Connection] --> B{Provider Type?}
    B -->|Gmail/iCloud/Yahoo| C[Load Presets]
    B -->|Other| D[Use Custom Config]
    C --> E[Initialize IMAP4_SSL]
    D --> E
    E --> F[M.login]
    F --> G[Return IMAP Session]
```

Sources: [mailmaster/imap_provider.py:27-31](mailmaster/imap_provider.py#L27-L31), [mailmaster/app.py:65-70](mailmaster/app.py#L65-L70)

## Message Fetching and Parsing

The `fetch` operation retrieves messages from specific folders (Inbox, Junk, and Deleted). It normalizes raw IMAP responses into a standard dictionary format used by the MailMaster UI and [classifier.py](#).

### Data Normalization
The `_normalize` function converts IMAP headers and body snippets into a consistent schema. This includes parsing the `From` address, `Date` (converted to ISO format), `Subject`, and `Preview`. It also identifies if a message has been read or flagged.

| Field | Source / Logic |
| :--- | :--- |
| `id` | Formatted as `folder_key:uid` |
| `fromAddress` | Extracted via `email.utils.parseaddr` |
| `importance` | Derived from `X-Priority` or `Importance` headers |
| `webLink` | Generated for Gmail using `message-id` and search URL |

Sources: [mailmaster/imap_provider.py:114-142](mailmaster/imap_provider.py#L114-L142)

### Fetch Sequence
When fetching, the provider selects the target folder and performs a `UID SEARCH ALL`. It then retrieves headers and body parts in chunks of 100 to optimize performance.

```mermaid
sequenceDiagram
    participant App as app.py
    participant IMAP as imap_provider.py
    participant Srv as Email Server
    App->>IMAP: fetch(acc, limits)
    IMAP->>Srv: LIST folders
    IMAP->>Srv: SELECT "INBOX"
    IMAP->>Srv: UID SEARCH ALL
    Srv-->>IMAP: List of UIDs
    loop Per 100 UIDs
        IMAP->>Srv: UID FETCH (HEADERS, BODY[TEXT])
        Srv-->>IMAP: Raw Message Data
    end
    IMAP-->>App: List of Normalized Messages
```

Sources: [mailmaster/imap_provider.py:165-184](mailmaster/imap_provider.py#L165-L184), [tests/test_imap.py:84-88](tests/test_imap.py#L84-L88)

## Folder Management

MailMaster must identify specific functional folders across different providers that use varied naming conventions.

### Special Folder Discovery
The `special_folders` function identifies **Junk** and **Trash** folders. It first checks for IMAP special-use flags (e.g., `\Junk`, `\Trash`). If flags are absent, it matches against common names defined in `JUNK_NAMES` and `TRASH_NAMES`.

- **Junk Names:** `[Gmail]/Spam`, `Junk`, `Spam`, `Bulk Mail`.
- **Trash Names:** `[Gmail]/Trash`, `Trash`, `Deleted Items`, `Bin`.

Sources: [mailmaster/imap_provider.py:22-25](mailmaster/imap_provider.py#L22-L25), [mailmaster/imap_provider.py:46-67](mailmaster/imap_provider.py#L46-L67)

## Mail Operations: Delete and Send

The integration supports moving emails to the Trash or deleting them permanently.

### Deletion Logic
The `delete` function handles multi-account and multi-folder deletions. 
1. If the email is not in the Trash and a Trash folder exists, it moves the email there (using `MOVE` if supported, or `COPY` + `STORE \Deleted` + `EXPUNGE`).
2. If the email is already in Trash or the `permanent` flag is set, it marks the email with `\Deleted` and expunges it.
3. Operations are processed in batches of 500 UIDs to prevent command overflow.

Sources: [mailmaster/imap_provider.py:195-214](mailmaster/imap_provider.py#L195-L214), [mailmaster/imap_provider.py:231-248](mailmaster/imap_provider.py#L231-L248)

### SMTP Sending
The `send` function delivers messages (primarily for unsubscribing). It supports:
- **SSL/TLS (Port 465):** Uses `smtplib.SMTP_SSL`.
- **STARTTLS (Other ports):** Uses `smtplib.SMTP` followed by `s.starttls()`.

Sources: [mailmaster/imap_provider.py:251-267](mailmaster/imap_provider.py#L251-L267)

## Summary

The IMAP Provider Integration provides the core connectivity layer of MailMaster. It abstracts the complexities of the IMAP protocol, such as UID management, special folder naming, and batching, into a simple API consumed by the Flask application. This allows the system to aggregate multiple disparate accounts into a single unified interface while maintaining local privacy.

Sources: [mailmaster/app.py:210-215](mailmaster/app.py#L210-L215), [README.md:8-12](README.md#L8-L12)
