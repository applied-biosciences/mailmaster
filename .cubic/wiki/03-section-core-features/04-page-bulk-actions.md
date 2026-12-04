---
title: "Bulk Actions & Group by Sender"
wiki_page_id: "page-bulk-actions"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/templates/index.html](mailmaster/templates/index.html)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [README.md](README.md)
</details>

# Bulk Actions & Group by Sender

The Bulk Actions and Group by Sender features allow you to manage large volumes of emails simultaneously across multiple accounts. MailMaster groups emails by their source address and provides unified controls for deletion and unsubscription. These tools focus on reducing inbox clutter by targeting specific senders rather than individual messages.

Sources: [README.md:14-17](README.md#L14-L17), [mailmaster/static/app.js:296-318](mailmaster/static/app.js#L296-L318)

## Group by Sender Logic

The interface organizes emails into sender-based clusters when you enable the "Group by sender" toggle. This mode aggregates all messages from a specific email address within the active category.

### UI Rendering
When grouped, the application generates a `group-head` row for each unique sender. This row displays:
*  The sender's display name and email address.
*  The total count of emails from that sender.
*  Account badges indicating which accounts contain mail from this sender.
*  Specific actions like "Unsubscribe" and "Delete all".

Sources: [mailmaster/static/app.js:304-318](mailmaster/static/app.js#L304-L318), [mailmaster/templates/index.html:31](mailmaster/templates/index.html#L31)

### Client-Side Aggregation
The frontend `render()` function performs the grouping using the `fromAddress` property of the message objects.

```javascript
const bySender = {};
items.forEach((m) => (bySender[m.fromAddress] ||= []).push(m));
// Results are sorted by volume (descending)
Object.values(bySender).sort((a, b) => b.length - a.length)
```

Sources: [mailmaster/static/app.js:305-307](mailmaster/static/app.js#L305-L307)

## Bulk Unsubscribe System

MailMaster identifies unsubscription options by parsing standard email headers. It supports one-click, email-based, and link-based unsubscription methods.

### Unsubscribe Identification
The system looks for `List-Unsubscribe` and `List-Unsubscribe-Post` headers to determine the available method.

| Method | Header Requirement | Description |
| :--- | :--- | :--- |
| **One-click** | `List-Unsubscribe-Post: List-Unsubscribe=One-Click` | Sends a POST request to the provided HTTPS URL. |
| **Email** | `mailto:` in `List-Unsubscribe` | Sends an automated email to the sender's unsubscribe address. |
| **Link** | `http(s)://` in `List-Unsubscribe` | Opens the sender's unsubscription website in a browser. |

Sources: [mailmaster/unsubscribe.py:10-25](mailmaster/unsubscribe.py#L10-L25), [mailmaster/static/app.js:379-383](mailmaster/static/app.js#L379-L383)

### Workflow for Bulk Unsubscribe
When you select multiple emails and click "Unsubscribe", the system executes the following sequence:

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant App as Flask Server (app.py)
    participant Unsub as Unsubscribe Module
    UI->>App: POST /api/unsubscribe/bulk {ids, deleteAll, permanent}
    App->>Unsub: Loop through unique senders
    alt One-Click / Email
        Unsub-->>App: Status: done
    else Website Link
        Unsub-->>App: Status: open_link
    end
    App-->>UI: Results per sender + Deleted IDs
    UI->>UI: Show results in BulkModal
```

Sources: [mailmaster/app.py:276-294](mailmaster/app.py#L276-L294), [mailmaster/static/app.js:410-431](mailmaster/static/app.js#L410-L431)

## Bulk Deletion Operations

Bulk deletion targets either selected individual messages or all messages from specific senders. 

### Data Flow
1.  **Selection**: You select individual message IDs or a sender group.
2.  **API Call**: The frontend sends a list of IDs to `/api/delete`.
3.  **Backend Processing**: The server groups IDs by account and invokes the relevant provider (IMAP or Microsoft Graph).
4.  **IMAP Execution**: For IMAP accounts, the provider splits large delete requests into chunks (default 500) to ensure server stability.
5.  **State Sync**: The server returns the list of successfully deleted IDs and a refreshed view of the "Deleted Mail" folder.

Sources: [mailmaster/app.py:101-118](mailmaster/app.py#L101-L118), [mailmaster/imap_provider.py:202-203](mailmaster/imap_provider.py#L202-L203), [mailmaster/static/app.js:358-369](mailmaster/static/app.js#L358-L369)

### Provider Actions
The behavior of the delete action depends on the current location of the email and the "Delete permanently" setting.

```mermaid
flowchart TD
    Start[Delete Request] --> IsTrash{Already in Trash?}
    IsTrash -- Yes --> Final[Permanent Delete]
    IsTrash -- No --> PermSet{Permanent Set?}
    PermSet -- Yes --> Final
    PermSet -- No --> Move[Move to Trash / Deleted Items]
    Move --> Sync[Refresh UI Trash List]
    Final --> Remove[Remove from Local Store]
```

Sources: [mailmaster/app.py:101-118](mailmaster/app.py#L101-L118), [mailmaster/imap_provider.py:246-267](mailmaster/imap_provider.py#L246-L267)

## API Reference for Bulk Actions

### Endpoints

| Endpoint | Method | Purpose | Key Parameters |
| :--- | :--- | :--- | :--- |
| `/api/delete` | POST | Deletes multiple emails | `ids` (List), `permanent` (Bool) |
| `/api/unsubscribe/bulk` | POST | Unsubscribes from multiple senders | `ids` (List), `deleteAll` (Bool) |

Sources: [mailmaster/app.py:240](mailmaster/app.py#L240), [mailmaster/app.py:276](mailmaster/app.py#L276)

### Selection Utilities
The frontend manages current state through specific utility functions to ensure bulk actions only affect the filtered/visible set of emails.
*  `selectedItems()`: Returns items in the current category that are checked.
*  `unsubSenders(items)`: Returns a unique list of sender addresses that have unsubscribe headers.

Sources: [mailmaster/static/app.js:336-337](mailmaster/static/app.js#L336-L337)

## Summary
The "Bulk Actions & Group by Sender" module provides a high-level management layer over individual email providers. By aggregating emails by sender and automating the unsubscription protocols, it enables rapid inbox cleaning. The system maintains safety by using chunked IMAP operations and providing clear distinctions between moving items to trash and permanent deletion.

Sources: [mailmaster/app.py:101-118](mailmaster/app.py#L101-L118), [mailmaster/imap_provider.py:246-267](mailmaster/imap_provider.py#L246-L267)
