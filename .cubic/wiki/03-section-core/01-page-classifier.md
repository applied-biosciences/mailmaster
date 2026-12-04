---
title: "Email Classification Engine"
wiki_page_id: "page-classifier"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/classifier.py](mailmaster/classifier.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [tests/test_classifier.py](tests/test_classifier.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [README.md](README.md)
</details>

# Email Classification Engine

The Email Classification Engine organizes incoming messages into distinct categories based on predefined rule sets. It parses normalized message data—including headers, subject lines, and content previews—to determine the intent and priority of each email. This engine serves as the core logic for the MailMaster interface, enabling features like category-based filtering and sender grouping.

Sources: [mailmaster/classifier.py:1-5](mailmaster/classifier.py#L1-L5), [README.md:10-15](README.md#L10-L15)

## Architecture and Data Flow

The engine operates as a stateless utility within the application backend. The `app.py` module orchestrates the flow by fetching raw emails via providers, normalizing them, and then invoking the classifier for each message. The results are stored in a central `STORE` before being served to the frontend.

### Engine Integration Flow

The following diagram illustrates how the classification engine interacts with the mail providers and the application store.

```mermaid
flowchart TD
    A[Provider: IMAP/MS] -->|Fetch Raw Mail| B(app.py: fetch_account)
    B -->|Normalize| C{app.py: add_to_store}
    C -->|Input: Normalized Msg| D[classifier.py: classify]
    D -->|Return: Category & Reason| C
    C -->|Save| E[(app.py: STORE)]
    E -->|API Response| F[Frontend UI]
```

The system handles messages differently based on their source folder (e.g., Junk or Deleted) before applying keyword-based heuristic rules.

Sources: [mailmaster/app.py:59-64](mailmaster/app.py#L59-L64), [mailmaster/app.py:82-87](mailmaster/app.py#L82-L87)

## Classification Categories

The engine supports eight distinct categories. Messages that do not meet specific criteria for priority or transaction-related content are defaulted to "Unclassified" or "Priority" depending on the sender type.

| Category | Description |
| :--- | :--- |
| **Priority** | High-importance messages, flagged items, or direct correspondence from individuals. |
| **Transactions** | Emails containing financial data, receipts, invoices, or shipping updates. |
| **Updates** | Automated notifications, security alerts, and account activity reminders. |
| **Promotions** | Marketing materials, sales offers, and coupons. |
| **Mailing List** | Newsletters and bulk emails identified by specific unsubscribe headers. |
| **Unclassified** | Automated emails with no clear topic or human emails filed as "Other" by Outlook. |
| **Junk** | Messages located in the server's Junk or Spam folders. |
| **Deleted Mail** | Messages located in the server's Deleted Items or Trash folders. |

Sources: [mailmaster/classifier.py:7-31](mailmaster/classifier.py#L7-L31), [README.md:10-14](README.md#L10-L14)

## Logic and Rule Processing

The engine evaluates messages using a specific precedence. It first checks folder location, then flags/importance, and finally keyword matching in the subject and body.

### 1. Folder-Based Rules
If a message is retrieved from a folder labeled "deleted" or "junk" by the provider, the engine immediately assigns the corresponding category without further analysis.

Sources: [mailmaster/classifier.py:46-49](mailmaster/classifier.py#L46-L49), [mailmaster/imap_provider.py:108-112](mailmaster/imap_provider.py#L108-L112)

### 2. Header and Metadata Analysis
The engine identifies automated and bulk senders by inspecting headers and sender addresses.
*  **Bulk Check:** Presence of `list-unsubscribe`, `list-id`, or `precedence` (set to "bulk" or "list") headers marks the message as `is_bulk`.
*  **Automated Sender:** A regex checks the `fromAddress` for keywords like `no-reply`, `notifications`, `alerts`, or `support`.

Sources: [mailmaster/classifier.py:32-35](mailmaster/classifier.py#L32-L35), [mailmaster/classifier.py:53-56](mailmaster/classifier.py#L53-L56)

### 3. Keyword Heuristics
The engine searches for specific substrings in a combined string of the `subject` and the first 400 characters of the `preview`.

```python
def _has(text, words):
    for w in words:
        if w in text:
            return w
    return None
```

Sources: [mailmaster/classifier.py:38-42](mailmaster/classifier.py#L38-L42), [mailmaster/classifier.py:52-52](mailmaster/classifier.py#L52)

### Classification Priority Flow

This sequence shows the order in which the `classify(m)` function evaluates rules.

```mermaid
graph TD
    Start[Normalize Message] --> FolderCheck{In Junk/Deleted?}
    FolderCheck -->|Yes| JunkDel[Assign Junk/Deleted]
    FolderCheck -->|No| PrioCheck{Flagged or High Importance?}
    PrioCheck -->|Yes| Priority[Assign Priority]
    PrioCheck -->|No| TransCheck{Match Transaction Keywords?}
    TransCheck -->|Yes| Trans[Assign Transactions]
    TransCheck -->|No| PromoCheck{Match Promo Keywords?}
    PromoCheck -->|Yes| Promo[Assign Promotions]
    PromoCheck -->|No| BulkCheck{Is Bulk Header Present?}
    BulkCheck -->|Yes| List[Assign Mailing List]
    BulkCheck -->|No| AutoCheck{Automated Sender?}
    AutoCheck -->|Yes| UpdateCheck{Match Update Keywords?}
    UpdateCheck -->|Yes| Update[Assign Updates]
    UpdateCheck -->|No| Unclass[Assign Unclassified]
    AutoCheck -->|No| Final[Assign Priority: From Person]
```

Sources: [mailmaster/classifier.py:45-81](mailmaster/classifier.py#L45-L81)

## Implementation Details

### Key Functions
*  **`classify(m)`**: The primary entry point. It accepts a normalized dictionary representing the email and returns a tuple of `(category, reason)`.
*  **`_has(text, words)`**: A helper function that performs case-sensitive keyword matching.
*  **`AUTOMATED_SENDER`**: A compiled regular expression used to identify system-generated addresses.

Sources: [mailmaster/classifier.py:32-35](mailmaster/classifier.py#L32-L35), [mailmaster/classifier.py:44-45](mailmaster/classifier.py#L44-L45)

### Data Structures
The engine relies on a normalized message structure created in `imap_provider.py` or `ms_provider.py`.

| Field | Type | Description |
| :--- | :--- | :--- |
| `subject` | string | The email subject line. |
| `preview` | string | A snippet of the email body text. |
| `headers` | dict | Key-value pairs of email headers (e.g., `list-unsubscribe`). |
| `folder` | string | Internal identifier for the source folder (inbox, junk, deleted). |
| `fromAddress` | string | The sender's email address. |
| `flagged` | boolean | Indicates if the user marked the item (e.g., Starred). |

Sources: [mailmaster/imap_provider.py:108-121](mailmaster/imap_provider.py#L108-L121), [mailmaster/classifier.py:50-52](mailmaster/classifier.py#L50-L52)

## Summary
The Email Classification Engine provides a deterministic, rule-based approach to managing email volume. By prioritizing human correspondence and identifying high-signal transactional data, it allows the application to group senders and facilitate bulk actions like unsubscribing or permanent deletion. Its logic is centralized in `classifier.py`, making the sorting criteria easily adjustable via keyword list updates.

Sources: [mailmaster/classifier.py:1-4](mailmaster/classifier.py#L1-L4), [tests/test_classifier.py:20-35](tests/test_classifier.py#L20-L35)
