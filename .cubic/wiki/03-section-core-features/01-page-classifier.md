---
title: "Email Classification Engine"
wiki_page_id: "page-classifier"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/classifier.py](mailmaster/classifier.py)
- [mailmaster/app.py](mailmaster/app.py)
- [tests/test_classifier.py](tests/test_classifier.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [README.md](README.md)
</details>

# Email Classification Engine

The Email Classification Engine categorizes incoming messages into specific functional groups based on predefined rules, headers, and keyword matching. It enables the MailMaster application to present a cleaned and organized view of multiple email accounts in a single interface.

The engine processes normalized message data fetched from various providers, including Outlook and IMAP-based services like Gmail or iCloud. By analyzing metadata and content snippets, it assigns each email a category and a reason for that classification, which the user interface then uses to populate category-specific "cards".

Sources: [mailmaster/classifier.py:1-5](mailmaster/classifier.py#L1-L5), [README.md:10-15](README.md#L10-L15)

## Classification Logic and Workflow

The engine evaluates emails through a sequence of conditional checks. It prioritizes folder location (e.g., Junk or Deleted) before analyzing content for specific keywords or headers indicative of automated or transactional mail.

### Processing Pipeline
The following flowchart illustrates the decision-making process for a normalized message:

```mermaid
flowchart TD
    Start[Normalize Message] --> FolderCheck{In Junk/Deleted?}
    FolderCheck -- Yes --> FinalCat[Assign Junk/Deleted]
    FolderCheck -- No --> PriorityCheck{Flagged/High Prio?}
    PriorityCheck -- Yes --> PrioCat[Assign Priority]
    PriorityCheck -- No --> KeywordCheck{Match Keywords?}
    KeywordCheck -- Transactions --> TransCat[Assign Transactions]
    KeywordCheck -- Promotions --> PromoCat[Assign Promotions]
    KeywordCheck -- No --> BulkCheck{Is Bulk/List?}
    BulkCheck -- Yes --> ListCat[Assign Mailing List]
    BulkCheck -- No --> AutoCheck{Automated Sender?}
    AutoCheck -- Updates --> UpdateCat[Assign Updates]
    AutoCheck -- Unclear --> UnclassCat[Assign Unclassified]
    AutoCheck -- No --> FocusedCheck{Focused Inbox?}
    FocusedCheck -- Other --> UnclassCat
    FocusedCheck -- Focused/Person --> PrioCat
```

Sources: [mailmaster/classifier.py:46-88](mailmaster/classifier.py#L46-L88)

## Target Categories

The engine supports eight distinct categories. Every email that does not meet specific keyword or header criteria defaults to "Unclassified" if automated, or "Priority" if from a human sender.

| Category | Description | Logic Basis |
| :--- | :--- | :--- |
| **Priority** | Important personal or flagged mail. | Flagged status, high importance, or human sender. |
| **Transactions** | Receipts, orders, and banking. | Keywords like "receipt", "invoice", "order #". |
| **Updates** | Notifications and security alerts. | Keywords like "security alert", "password", "otp". |
| **Promotions** | Marketing and sales content. | Keywords like "% off", "sale", "discount". |
| **Mailing List** | Newsletters and subscriptions. | Presence of `list-unsubscribe` or `list-id` headers. |
| **Unclassified** | Automated mail with no clear topic. | Automated sender address with no keyword matches. |
| **Junk** | Known spam. | Message found in provider's Junk/Spam folder. |
| **Deleted Mail** | Trashed messages. | Message found in provider's Deleted/Trash folder. |

Sources: [mailmaster/classifier.py:7-32](mailmaster/classifier.py#L7-L32), [tests/test_classifier.py:12-14](tests/test_classifier.py#L12-L14)

## Technical Implementation

### Keyword Matching
The engine utilizes predefined lists of strings to identify topics. It performs case-insensitive matching against a combined string of the subject and the first 400 characters of the message preview.

```python
# mailmaster/classifier.py:64-73
    subject = (m.get("subject") or "").lower()
    text = subject + " " + (m.get("preview") or "")[:400].lower()
    
    w = _has(text, TRANSACTION_WORDS)
    if w:
        return "Transactions", f'Mentions "{w}"'

    w = _has(subject, PROMO_WORDS) or (is_bulk and _has(text, PROMO_WORDS))
    if w:
        return "Promotions", f'Mentions "{w}"'
```

Sources: [mailmaster/classifier.py:64-73](mailmaster/classifier.py#L64-L73)

### Automated Sender Identification
The system identifies automated senders using a regular expression that targets common non-human email prefixes.

*  **Regex Pattern:** `(no-?reply|do-?not-?reply|notifications?|alerts?|mailer|bounce|updates?|info|news|support|hello)@`
*  **Application:** The engine flags a message as `automated` if the `fromAddress` matches this pattern or if bulk-email headers are present.

Sources: [mailmaster/classifier.py:33-35](mailmaster/classifier.py#L33-L35), [mailmaster/classifier.py:67-68](mailmaster/classifier.py#L67-L68)

### Integration with Data Fetching
The classification occurs immediately after messages are retrieved from the email provider. The `add_to_store` function in the backend application invokes the classifier for every message.

```mermaid
sequenceDiagram
    participant P as Provider (IMAP/MS)
    participant A as app.py
    participant C as classifier.py
    participant S as STORE (Memory)

    P->>A: Return Normalized Messages
    loop For each message
        A->>C: classify(message)
        C-->>A: (category, reason)
        A->>S: Save mapping {id: details}
    end
```

Sources: [mailmaster/app.py:64-69](mailmaster/app.py#L64-L69), [mailmaster/imap_provider.py:115-132](mailmaster/imap_provider.py#L115-L132)

## Configuration and Tuning
Developers can tune the classification accuracy by modifying the constant lists in `classifier.py`. The engine relies on these specific data structures:
*  `TRANSACTION_WORDS`: Targets financial and logistics terms.
*  `PROMO_WORDS`: Targets retail and marketing terminology.
*  `UPDATE_WORDS`: Targets account management and notification terms.

Sources: [mailmaster/classifier.py:9-32](mailmaster/classifier.py#L9-L32)

The engine provides a "reason" string for every classification, which is displayed in the UI to help users understand why an email was categorized in a specific way (e.g., `Mentions "receipt"` or `Newsletter / list email`).

Sources: [mailmaster/static/app.js:314](mailmaster/static/app.js#L314), [mailmaster/classifier.py:53-88](mailmaster/classifier.py#L53-L88)
