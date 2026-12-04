---
title: "Unsubscribe Flow (RFC 2369 & 8058)"
wiki_page_id: "page-unsubscribe"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [tests/test_unsubscribe.py](tests/test_unsubscribe.py)
- [mailmaster/templates/index.html](mailmaster/templates/index.html)
- [README.md](README.md)
</details>

# Unsubscribe Flow (RFC 2369 & 8058)

The Unsubscribe Flow manages the identification and execution of unsubscription requests from mailing lists. It automates the process by parsing standard email headers and providing users with options to unsubscribe via one-click HTTP POST requests, automated emails, or external web links.

This system centralizes the management of newsletter subscriptions across different email providers (Outlook, Gmail, and IMAP) and allows for single or bulk actions. It also supports optional post-unsubscription cleanup by deleting related emails from the user's inbox.

Sources: [mailmaster/unsubscribe.py:1-4](mailmaster/unsubscribe.py#L1-L4), [README.md:12-16](README.md#L12-L16)

## Header Parsing and Method Identification

The system identifies unsubscription options by inspecting the `List-Unsubscribe` and `List-Unsubscribe-Post` headers of a normalized message.

### Unsubscribe Methods
MailMaster categorizes the unsubscription mechanism into three distinct methods:

| Method | Trigger Header/Condition | Logic |
| :--- | :--- | :--- |
| **One-Click** | `List-Unsubscribe-Post` contains `List-Unsubscribe=One-Click` | Sends a background HTTPS POST request to the provider. |
| **Email** | `List-Unsubscribe` contains a `mailto:` link | Sends an automated email from the user's account to the provider. |
| **Link** | `List-Unsubscribe` contains an `http(s)://` link | Opens the provider's unsubscription page in the user's browser. |

Sources: [mailmaster/unsubscribe.py:7-22](mailmaster/unsubscribe.py#L7-L22), [mailmaster/unsubscribe.py:25-33](mailmaster/unsubscribe.py#L25-L33), [tests/test_unsubscribe.py:5-15](tests/test_unsubscribe.py#L5-L15)

### Logical Flow of Header Detection
The following diagram illustrates how the system determines which unsubscription method to prioritize:

```mermaid
flowchart TD
    Start[Analyze Headers] --> LU{list-unsubscribe exists?}
    LU -- No --> None[No Option]
    LU -- Yes --> OC{one-click in list-unsubscribe-post?}
    OC -- Yes --> OneClick[Method: one-click]
    OC -- No --> Mailto{mailto: link present?}
    Mailto -- Yes --> Email[Method: email]
    Mailto -- No --> HTTP{http link present?}
    HTTP -- Yes --> Link[Method: link]
    HTTP -- No --> None
```

Sources: [mailmaster/unsubscribe.py:7-33](mailmaster/unsubscribe.py#L7-L33)

## Execution Logic

The `perform` function in `unsubscribe.py` executes the actual unsubscription based on the parsed options.

### Security and Validation
Before performing an automated HTTP request, the system validates that the host is public. The `_is_public_host` function prevents Server-Side Request Forgery (SSRF) by blocking requests to private, loopback, or reserved IP addresses.
Sources: [mailmaster/unsubscribe.py:36-50](mailmaster/unsubscribe.py#L36-L50), [tests/test_unsubscribe.py:22-25](tests/test_unsubscribe.py#L22-L25)

### Execution Steps
1. **One-Click Execution**: If `one_click_url` is present, the system sends an HTTP POST with the header `{"List-Unsubscribe": "One-Click"}`.
2. **Email Execution**: If one-click fails or is unavailable, and `mailto` exists, the system uses a provided `send_mail_fn` to dispatch an unsubscription email.
3. **Link Fallback**: If neither automated method succeeds, the system returns an `open_link` status, signaling the frontend to open a browser tab.

Sources: [mailmaster/unsubscribe.py:60-84](mailmaster/unsubscribe.py#L60-L84), [mailmaster/app.py:326-342](mailmaster/app.py#L326-L342)

```mermaid
sequenceDiagram
    participant UI as "User Interface"
    participant API as "Flask API (/api/unsubscribe)"
    participant US as "unsubscribe.py"
    participant Provider as "External Mail Provider"

    UI->>API: POST {id, deleteAll, permanent}
    API->>US: perform(opts, send_mail_fn)
    alt One-Click Path
        US->>Provider: POST (List-Unsubscribe: One-Click)
        Provider-->>US: 200 OK
        US-->>API: status: "done"
    else Email Path
        US->>API: send_mail_fn(to, sub, body)
        API->>Provider: SMTP/Graph Send
        US-->>API: status: "done"
    else Link Path
        US-->>API: status: "open_link", url: "..."
    end
    API-->>UI: Result JSON (message, status, deleted)
```

Sources: [mailmaster/app.py:326-342](mailmaster/app.py#L326-L342), [mailmaster/unsubscribe.py:60-84](mailmaster/unsubscribe.py#L60-L84)

## Bulk Unsubscribe Flow

The bulk unsubscribe feature allows users to process multiple senders simultaneously. The `api_unsubscribe_bulk` endpoint handles this by identifying unique senders in the selection and mapping them to their respective unsubscription options.

### Bulk Process Details
- **De-duplication**: The system extracts one message per unique sender from the selected IDs.
- **Concurrency**: It utilizes a `ThreadPoolExecutor` with a maximum of 5 workers to process unsubscriptions in parallel.
- **Optional Cleanup**: If the `deleteAll` flag is set, the system identifies all emails from the successfully unsubscribed senders and deletes them across all accounts.

Sources: [mailmaster/app.py:345-360](mailmaster/app.py#L345-L360), [mailmaster/static/app.js:296-319](mailmaster/static/app.js#L296-L319)

## API Endpoints

| Endpoint | Method | Purpose |
| :--- | :--- | :--- |
| `/api/unsubscribe` | `POST` | Processes unsubscription for a single message ID. |
| `/api/unsubscribe/bulk` | `POST` | Processes unsubscription for multiple message IDs in parallel. |

### Request Parameters
Both endpoints accept a JSON body with:
- `id` (or `ids` for bulk): The internal store keys for the messages.
- `deleteAll`: Boolean. If true, removes all current emails from these senders.
- `permanent`: Boolean. If true, bypasses the Trash folder during cleanup.

Sources: [mailmaster/app.py:326-330](mailmaster/app.py#L326-L330), [mailmaster/app.py:345-348](mailmaster/app.py#L345-L348), [mailmaster/static/app.js:321-331](mailmaster/static/app.js#L321-L331)

## Summary
The Unsubscribe Flow implements RFC 2369 and RFC 8058 to provide a streamlined user experience for managing mailing lists. By combining header parsing, automated HTTP/SMTP actions, and bulk processing, it allows users to reduce inbox clutter with minimal manual effort while maintaining security through IP validation.

Sources: [mailmaster/unsubscribe.py:1-4](mailmaster/unsubscribe.py#L1-L4), [README.md:12-16](README.md#L12-L16)
