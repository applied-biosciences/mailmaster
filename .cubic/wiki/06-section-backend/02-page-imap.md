---
title: "IMAP and SMTP Integration"
wiki_page_id: "page-imap"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/graph.py](mailmaster/graph.py)
- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
</details>

# IMAP and SMTP Integration

MailMaster integrates with external email providers through standard IMAP and SMTP protocols, as well as the Microsoft Graph API. The system enables multi-account management by connecting directly to mail servers from the user's local machine to fetch, classify, delete, and send messages.

The integration supports major providers like Gmail, iCloud, and Yahoo using pre-defined server settings and app-specific passwords. It also provides a generic IMAP implementation for other providers. Microsoft-based accounts (Outlook, Hotmail, Microsoft 365) utilize OAuth2 flows and the Graph API instead of traditional IMAP/SMTP.

## Architecture and Provider Management

The application uses a provider-based architecture to abstract the differences between protocol-based access and API-based access. The `app.py` module determines the appropriate provider based on the account type.

```mermaid
flowchart TD
    A[app.py] --> B{Account Type}
    B -- "imap" --> C[imap_provider.py]
    B -- "microsoft" --> D[ms_provider.py]
    C --> E[Python imaplib]
    C --> F[Python smtplib]
    D --> G[Graph API]
    G --> H[graph.py]
```

The architecture separates the web server and API layer from the underlying communication logic.
Sources: `[mailmaster/app.py:47-49](mailmaster/app.py#L47-L49), [mailmaster/imap_provider.py:1-12](mailmaster/imap_provider.py#L1-L12)`

### Connection Parameters
For IMAP/SMTP accounts, MailMaster maintains a set of presets for common providers. These presets include hostnames and port configurations.

| Provider | IMAP Host | IMAP Port | SMTP Host | SMTP Port |
| :--- | :--- | :--- | :--- | :--- |
| Gmail | `imap.gmail.com` | 993 | `smtp.gmail.com` | 465 |
| iCloud | `imap.mail.me.com` | 993 | `smtp.mail.me.com` | 587 |
| Yahoo | `imap.mail.yahoo.com` | 993 | `smtp.mail.yahoo.com` | 465 |
| Other | User-defined | 993 (default) | User-defined | 465 (default) |

Sources: `[mailmaster/imap_provider.py:14-19](mailmaster/imap_provider.py#L14-L19), [mailmaster/static/app.js:5-10](mailmaster/static/app.js#L5-L10)`

## IMAP Protocol Implementation

The `imap_provider.py` module handles all interactions with standard IMAP servers. It performs three primary roles: folder discovery, message fetching, and message deletion.

### Folder Discovery
MailMaster identifies specific functional folders (Junk and Trash) by checking IMAP special-use flags. If flags are unavailable, the system matches folder names against a list of common strings like `[Gmail]/Spam`, `Junk`, or `Deleted Items`.
Sources: `[mailmaster/imap_provider.py:22-25](mailmaster/imap_provider.py#L22-L25), [mailmaster/imap_provider.py:44-67](mailmaster/imap_provider.py#L44-L67)`

### Fetching and Normalization
The system fetches messages in batches of 100 UIDs. It retrieves specific headers required for classification (e.g., `LIST-UNSUBSCRIBE`, `FROM`, `SUBJECT`) and a small snippet of the body for preview generation.

```mermaid
sequenceDiagram
    participant MM as MailMaster
    participant Srv as IMAP Server
    MM->>Srv: SELECT "INBOX" (ReadOnly)
    Srv-->>MM: OK
    MM->>Srv: UID SEARCH ALL
    Srv-->>MM: UID List
    loop For each chunk of 100 UIDs
        MM->>Srv: UID FETCH (FLAGS HEADER.FIELDS TEXT<0.2000>)
        Srv-->>MM: RFC822 Data
    end
```

Fetched data is normalized into a standard dictionary format used throughout the application.
Sources: `[mailmaster/imap_provider.py:126-155](mailmaster/imap_provider.py#L126-L155), [mailmaster/imap_provider.py:99-122](mailmaster/imap_provider.py#L99-L122)`

### Deletion Logic
The `delete` function handles both moving messages to the Trash folder and permanent deletion.
1. **Move to Trash**: If a Trash folder is identified and the operation is not marked as permanent, the system uses the IMAP `MOVE` command (or `COPY` and `STORE +FLAGS \Deleted` as a fallback).
2. **Permanent Delete**: The system applies the `\Deleted` flag to the message and issues an `EXPUNGE` command.
3. **Chunking**: Large delete operations are split into batches of 500 UIDs to prevent server timeouts.
Sources: `[mailmaster/imap_provider.py:158-185](mailmaster/imap_provider.py#L158-L185), [mailmaster/imap_provider.py:23](mailmaster/imap_provider.py#L23)`

## SMTP and Email Sending

MailMaster uses SMTP primarily for unsubscribing from mailing lists via the "mailto" method.

### SMTP Connection Flow
The `send` function in `imap_provider.py` establishes a connection based on the configured SMTP port:
* **Port 465**: Connects using `smtplib.SMTP_SSL`.
* **Other Ports**: Connects via `smtplib.SMTP` and upgrades the connection using `starttls()`.

The system authenticates using the account's username and the password retrieved from the local credential manager.
Sources: `[mailmaster/imap_provider.py:205-220](mailmaster/imap_provider.py#L205-L220), [mailmaster/unsubscribe.py:61-68](mailmaster/unsubscribe.py#L61-L68)`

## Microsoft Graph API Integration

Microsoft accounts bypass IMAP/SMTP in favor of the Graph API. The `graph.py` module wraps REST API calls to perform equivalent actions.

### API Operations
* **Fetching**: The `list_messages` function calls `/me/mailFolders/{folder}/messages` with `$select` and `$top` parameters. It supports pagination via `@odata.nextLink`.
* **Deletion**: The `delete_messages` function uses the Graph `$batch` endpoint to process up to 20 messages per request, either moving them to `deleteditems` or calling `/permanentDelete`.
* **Sending**: Uses the `/me/sendMail` endpoint with a JSON payload containing the message body and recipients.
Sources: `[mailmaster/graph.py:38-50](mailmaster/graph.py#L38-L50), [mailmaster/graph.py:53-70](mailmaster/graph.py#L53-L70), [mailmaster/graph.py:73-79](mailmaster/graph.py#L73-L79)`

## Security and Local Execution

To protect user data and mail server credentials, the integration runs entirely on the user's local machine.

* **Local Host Lockdown**: The Flask server only accepts requests where `request.host` is `localhost` or `127.0.0.1`.
* **CSRF Protection**: All state-changing API requests (POST, DELETE) must include a custom header `X-MailMaster`. This prevents malicious websites from triggering actions via the user's browser.
* **Credential Storage**: Passwords for IMAP/SMTP accounts are stored in the macOS Keychain or Windows Credential Manager, rather than in application configuration files.
Sources: `[mailmaster/app.py:38-44](mailmaster/app.py#L38-L44), [mailmaster/config.py:21-33](mailmaster/config.py#L21-L33), [mailmaster/static/app.js:52-53](mailmaster/static/app.js#L52-L53)`

## Conclusion

The IMAP and SMTP integration provides a robust foundation for MailMaster's multi-account capabilities. By combining traditional protocols with modern APIs and strict local-only security measures, the system allows users to consolidate diverse email services into a single, unified cleaning interface without exposing credentials to a third-party server.
