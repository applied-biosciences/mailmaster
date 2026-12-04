---
title: "Unsubscribe Functionality"
wiki_page_id: "page-unsubscribe"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/classifier.py](mailmaster/classifier.py)
- [tests/test_unsubscribe.py](tests/test_unsubscribe.py)
- [mailmaster/templates/index.html](mailmaster/templates/index.html)
</details>

# Unsubscribe Functionality

Unsubscribe Functionality identifies and executes unsubscribe requests for mailing lists and automated senders. It processes standard email headers to offer users three methods of removal: one-click HTTP requests, automated unsubscribe emails, or external web links.

The system allows users to unsubscribe from individual emails or perform bulk operations across multiple senders. When unsubscribing, users can also choose to delete all existing emails from those senders across all connected accounts.
Sources: [mailmaster/unsubscribe.py:1-5](mailmaster/unsubscribe.py#L1-L5), [mailmaster/app.py:461-464](mailmaster/app.py#L461-L464), [README.md:16-17](README.md#L16-L17)

## Detection and Classification

The `classifier.py` module detects if an email is a mailing list or newsletter by inspecting specific headers. If the `list-unsubscribe` or `list-id` headers are present, or if the `precedence` header is set to "bulk" or "list", the system classifies the email under the "Mailing List" category.
Sources: [mailmaster/classifier.py:53-55](mailmaster/classifier.py#L53-L55), [mailmaster/classifier.py:68-69](mailmaster/classifier.py#L68-L69)

### Unsubscribe Headers
The functionality relies on RFC 2369 and RFC 8058 standards. The following table describes the headers used to determine unsubscribe options:

| Header | Description |
| :--- | :--- |
| `list-unsubscribe` | Contains the URL or mailto link for unsubscribing. |
| `list-unsubscribe-post` | Indicates if the sender supports the "one-click" unsubscribe method. |

Sources: [mailmaster/unsubscribe.py:1-5](mailmaster/unsubscribe.py#L1-L5), [mailmaster/unsubscribe.py:8-19](mailmaster/unsubscribe.py#L8-L19)

## Unsubscribe Methods

MailMaster supports three distinct methods for unsubscribing, prioritized by ease of use.

### Method Priority Logic
The `unsubscribe.method()` function determines the interaction type based on available data in the parsed headers.

```mermaid
flowchart TD
    Start[Check Headers] --> OC{One-Click URL?}
    OC -- Yes --> Done1[Method: one-click]
    OC -- No --> MT{Mailto Link?}
    MT -- Yes --> Done2[Method: email]
    MT -- No --> HL{HTTP URL?}
    HL -- Yes --> Done3[Method: link]
    HL -- No --> Fail[None]
```

Sources: [mailmaster/unsubscribe.py:22-30](mailmaster/unsubscribe.py#L22-L30)

| Method | Technical Implementation |
| :--- | :--- |
| **One-click** | Sends a POST request with the header `List-Unsubscribe: One-Click`. |
| **Email** | Sends a pre-formatted email to the address specified in the `mailto` header. |
| **Link** | Opens the provider's unsubscribe webpage in the user's default browser. |

Sources: [mailmaster/unsubscribe.py:56-78](mailmaster/unsubscribe.py#L56-L78), [mailmaster/static/app.js:336-338](mailmaster/static/app.js#L336-L338)

## Backend Architecture and Security

The backend manages the execution of unsubscribe actions via the `app.py` and `unsubscribe.py` modules.

### Security Restrictions
To prevent malicious links in emails from attacking the local network, the system validates the hostname of any HTTP-based unsubscribe link. The `_is_public_host` function blocks requests to private, loopback, or reserved IP addresses.
Sources: [mailmaster/unsubscribe.py:33-47](mailmaster/unsubscribe.py#L33-L47)

### Execution Flow
When a user initiates an unsubscribe action, the server follows a specific sequence to perform the request and optionally clean up the inbox.

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant API as Flask API
    participant US as Unsubscribe Module
    participant Prov as Mail Provider

    UI->>API: POST /api/unsubscribe (id, deleteAll)
    API->>US: perform(options, send_mail_fn)
    alt is One-Click
        US->>Prov: POST request
    else is Mailto
        US->>Prov: Send SMTP/Graph Email
    end
    US-->>API: Status (done/open_link)
    alt deleteAll is True
        API->>Prov: Batch Delete Sender's Mail
    end
    API-->>UI: JSON Result (deleted keys, message)
```

Sources: [mailmaster/app.py:461-482](mailmaster/app.py#L461-L482), [mailmaster/unsubscribe.py:56-78](mailmaster/unsubscribe.py#L56-L78)

## Bulk Unsubscribe

The system supports bulk operations through the `/api/unsubscribe/bulk` endpoint. This feature allows users to select multiple emails and process them simultaneously.

1.  **Deduplication**: The system extracts unique senders from the selected message IDs.
2.  **Parallel Execution**: It uses a `ThreadPoolExecutor` with a maximum of 5 workers to process the unsubscribe requests in parallel.
3.  **Result Aggregation**: The API returns a list of results per sender, indicating success, failure, or a link that requires manual confirmation.
4.  **Bulk Deletion**: If `deleteAll` is enabled, the system deletes all messages from all successfully unsubscribed senders across all accounts.

Sources: [mailmaster/app.py:485-502](mailmaster/app.py#L485-L502), [mailmaster/static/app.js:341-348](mailmaster/static/app.js#L341-L348)

## User Interface Interaction

The frontend provides a confirmation modal before proceeding with any unsubscribe action. This modal displays:
*  The sender's name and email.
*  The method that will be used (e.g., "instantly", "by sending an email").
*  An option to delete all previous emails from that sender.
*  A count of how many emails will be deleted if the option is selected.

Sources: [mailmaster/templates/index.html:43-52](mailmaster/templates/index.html#L43-L52), [mailmaster/static/app.js:321-332](mailmaster/static/app.js#L321-L332)

### API Response Handling
The frontend `confirmUnsub` and `confirmBulkUnsub` functions process the server response. If the status is `open_link`, the application uses `openExternal` to open the URL in the system browser, as the desktop app window is restricted from navigating to external sites.
Sources: [mailmaster/static/app.js:25-28](mailmaster/static/app.js#L25-L28), [mailmaster/static/app.js:368-372](mailmaster/static/app.js#L368-L372)

## Summary
The Unsubscribe Functionality provides a centralized way to manage subscription-based emails. By leveraging standard RFC headers and providing safety checks for external URLs, it automates the process of removing users from mailing lists while offering optional integrated cleanup of the mailbox.
