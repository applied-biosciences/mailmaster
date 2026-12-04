---
title: "Bulk Actions and Sender Grouping"
wiki_page_id: "page-bulk-actions"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/templates/index.html](mailmaster/templates/index.html)
- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [README.md](README.md)
</details>

# Bulk Actions and Sender Grouping

Bulk Actions and Sender Grouping are core features of MailMaster that enable users to manage high volumes of email efficiently. Users can group emails by their sender address and perform destructive actions, such as deletion or unsubscribing, across multiple messages or accounts simultaneously.

Sources: [README.md:12-16](README.md#L12-L16), [mailmaster/app.py:317-320](mailmaster/app.py#L317-L320)

## Sender Grouping Logic

The grouping mechanism organizes emails by the `fromAddress` field. When the "Group by sender" option is enabled, the interface transitions from a flat message list to an aggregated view where each row represents a unique sender.

### Grouping and Rendering
The frontend organizes the `state.data.items` array by creating a mapping of unique sender addresses to arrays of message objects. The list is then sorted by the number of emails per sender in descending order.

```mermaid
flowchart TD
    A[Get currentItems] --> B{Grouped Checked?}
    B -- Yes --> C[Iterate items]
    C --> D[Map by fromAddress]
    D --> E[Sort by frequency]
    E --> F[Render group rows]
    B -- No --> G[Render message rows]
```

Sources: [mailmaster/static/app.js:336-350](mailmaster/static/app.js#L336-L350), [mailmaster/templates/index.html:41](mailmaster/templates/index.html#L41)

### Group Selection
Users can select all messages from a specific sender using a single checkbox in the group header. Toggling this checkbox updates the `state.selected` Set by adding or removing all message IDs associated with that sender's address.

Sources: [mailmaster/static/app.js:464-467](mailmaster/static/app.js#L464-L467)

## Bulk Deletion

Bulk deletion allows users to remove multiple messages across different folders and accounts in a single request. The system supports both moving items to the "Deleted Mail" folder and permanent deletion.

### Execution Flow
1. **Frontend Identification**: The UI collects all message IDs from the `state.selected` Set.
2. **Backend Aggregation**: The `delete_keys` function in `app.py` groups the requested IDs by their respective `accountId`.
3. **Provider Command**: The backend invokes the provider-specific delete method (e.g., `imap_provider.delete`).
4. **IMAP Processing**: For IMAP accounts, deletions are processed in chunks of 500 UIDs to maintain stability.

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant App as app.py
    participant Prov as imap_provider.py
    participant Srv as IMAP Server
    
    UI->>App: POST /api/delete {ids, permanent}
    App->>App: Group IDs by accountId
    loop per Account
        App->>Prov: delete(acc, items, permanent)
        Prov->>Srv: UID STORE +FLAGS (\Deleted)
        Prov->>Srv: UID EXPUNGE
    end
    App-->>UI: JSON {deleted, errors, trash}
```

Sources: [mailmaster/app.py:89-105](mailmaster/app.py#L89-L105), [mailmaster/imap_provider.py:157-175](mailmaster/imap_provider.py#L157-L175), [mailmaster/static/app.js:390-401](mailmaster/static/app.js#L390-L401)

### Deletion Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `ids` | Array[String] | List of internal message keys (format: `accountId\|folder:uid`). |
| `permanent` | Boolean | If true, bypasses the Trash/Deleted Mail folder. |

Sources: [mailmaster/app.py:89](mailmaster/app.py#L89), [mailmaster/static/app.js:393-395](mailmaster/static/app.js#L393-L395)

## Bulk Unsubscribe

Bulk unsubscribing processes multiple senders simultaneously. It evaluates the available headers for each sender to determine the most automated method possible.

### Unsubscribe Methods
The system prioritizes methods based on RFC 2369 and RFC 8058 standards:
*  **One-Click**: Executes a POST request to the `List-Unsubscribe` URL.
*  **Email (Mailto)**: Sends an automated email to the address specified in the headers.
*  **Link**: Provides a URL for the user to visit if manual confirmation is required.

Sources: [mailmaster/unsubscribe.py:9-30](mailmaster/unsubscribe.py#L9-L30), [mailmaster/static/app.js:419-425](mailmaster/static/app.js#L419-L425)

### Processing Logic
When a bulk unsubscribe is triggered, the system:
1. Filters the selection to ensure each unique sender is only processed once.
2. Uses a `ThreadPoolExecutor` with a maximum of 5 workers to parallelize the operations.
3. Optionally deletes all existing emails from the successfully unsubscribed senders if `deleteAll` is enabled.

```mermaid
flowchart TD
    A[Start Bulk Unsubscribe] --> B[Filter unique senders]
    B --> C[Execute ThreadPool]
    C --> D{Method?}
    D -- one-click --> E[POST Request]
    D -- mailto --> F[Send SMTP Email]
    D -- link --> G[Return URL for user]
    E & F & G --> H[Aggregate Results]
    H --> I{deleteAll?}
    I -- Yes --> J[Delete all emails from senders]
    I -- No --> K[Return results to UI]
    J --> K
```

Sources: [mailmaster/app.py:317-332](mailmaster/app.py#L317-L332), [mailmaster/unsubscribe.py:61-78](mailmaster/unsubscribe.py#L61-L78)

### Security Guard
The system validates unsubscribe URLs via `_is_public_host` to prevent Server-Side Request Forgery (SSRF). It blocks requests directed at the loopback address or private network ranges.

Sources: [mailmaster/unsubscribe.py:33-46](mailmaster/unsubscribe.py#L33-L46)

## Summary of Components

| Component | Responsibility | Relevant Files |
| :--- | :--- | :--- |
| **Frontend State** | Tracks `selected` IDs and `active` categories. | `static/app.js` |
| **API Layer** | Orchestrates cross-account logic and batching. | `app.py` |
| **IMAP Provider** | Handles low-level folder selection and UID operations. | `imap_provider.py` |
| **Unsubscribe Engine** | Parses headers and executes RFC-compliant requests. | `unsubscribe.py` |

Sender grouping and bulk actions operate in tandem to reduce inbox clutter. By grouping by sender, users can identify high-volume automated senders and use bulk deletion or unsubscribing to manage them efficiently across all connected accounts.

Sources: [README.md:12-16](README.md#L12-L16), [mailmaster/templates/index.html:36-46](mailmaster/templates/index.html#L36-L46)
