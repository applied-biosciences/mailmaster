---
title: "Customizing Classification Rules"
wiki_page_id: "page-custom-rules"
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

# Customizing Classification Rules

Classification rules determine how MailMaster sorts incoming emails into specific functional categories. The system uses a rule-based engine that evaluates message headers, sender addresses, and content keywords to assign each email a category and a descriptive reason for that assignment.

Sorting occurs during the message synchronization process. When the application fetches messages from a provider, it normalizes the data and passes it through the classification logic before storing it in the local `STORE`.

Sources: [mailmaster/classifier.py:1-4](mailmaster/classifier.py#L1-L4), [mailmaster/app.py:65-70](mailmaster/app.py#L65-L70), [README.md:14-17](README.md#L14-L17)

## Classification Architecture

The classification engine relies on a sequence of conditional checks. It prioritizes explicit folder locations and metadata flags before falling back to keyword-based content analysis.

### Data Flow for Classification

The following diagram illustrates how a normalized message moves through the classification logic:

```mermaid
flowchart TD
    Start[New Normalized Message] --> FolderCheck{Is in Junk/Deleted?}
    FolderCheck -- Yes --> FolderCat[Assign Junk or Deleted]
    FolderCheck -- No --> PriorityCheck{Flagged or High Importance?}
    PriorityCheck -- Yes --> PrioCat[Assign Priority]
    PriorityCheck -- No --> ContentEval[Evaluate Headers & Keywords]
    ContentEval --> Final[Assign Category + Reason]
    Final --> UI[Display in UI Card]
```

The classification process starts with physical location, moves to explicit user flags, and finishes with heuristic keyword matching. 
Sources: [mailmaster/classifier.py:38-76](mailmaster/classifier.py#L38-L76), [mailmaster/app.py:65-70](mailmaster/app.py#L65-L70)

## Target Categories

MailMaster supports eight distinct categories. If a message does not meet the criteria for the first seven categories, the system assigns it to "Unclassified."

| Category | Typical Source/Logic |
| :--- | :--- |
| **Priority** | Flagged messages or direct personal communication. |
| **Transactions** | Receipts, invoices, and shipping updates. |
| **Updates** | Security alerts, notifications, and account changes. |
| **Promotions** | Sales, coupons, and marketing offers. |
| **Mailing List** | Newsletters containing unsubscribe headers. |
| **Unclassified** | Automated messages with no recognized keywords. |
| **Junk** | Messages located in the provider's Spam/Junk folder. |
| **Deleted Mail** | Messages located in the provider's Trash/Deleted folder. |

Sources: [mailmaster/classifier.py:7](mailmaster/classifier.py#L7), [tests/test_classifier.py:14-16](tests/test_classifier.py#L14-L16), [README.md:14-17](README.md#L14-L17)

## Keyword-Based Rule Customization

Developers can tune the sorting engine by modifying the keyword lists in `mailmaster/classifier.py`. The engine performs case-insensitive matching against the message subject and the first 400 characters of the preview text.

### Transaction Rules
The `TRANSACTION_WORDS` list identifies financial and logistical emails. Matches in either the subject or preview trigger this category.
- **Key Terms:** `receipt`, `invoice`, `order confirmation`, `payment`, `shipping`, `tracking`.
- **Logic:** `_has(text, TRANSACTION_WORDS)`
Sources: [mailmaster/classifier.py:9-16](mailmaster/classifier.py#L9-L16), [mailmaster/classifier.py:56-58](mailmaster/classifier.py#L56-L58)

### Promotion Rules
The `PROMO_WORDS` list targets marketing content.
- **Key Terms:** `% off`, `sale`, `discount`, `deal`, `free shipping`, `black friday`.
- **Logic:** Matches if terms appear in the subject, or if the email is identified as "bulk" and terms appear in the body.
Sources: [mailmaster/classifier.py:17-23](mailmaster/classifier.py#L17-L23), [mailmaster/classifier.py:60-62](mailmaster/classifier.py#L60-L62)

### Update Rules
The `UPDATE_WORDS` list identifies automated account notifications.
- **Key Terms:** `security alert`, `verification`, `password`, `terms of service`, `activity`.
- **Logic:** Requires both an automated sender pattern and a keyword match.
Sources: [mailmaster/classifier.py:24-30](mailmaster/classifier.py#L24-L30), [mailmaster/classifier.py:67-70](mailmaster/classifier.py#L67-L70)

## Automated Sender Detection

The system uses a regular expression to identify messages sent by bots or automated systems rather than humans. This detection influences whether a message is categorized as an "Update" or remains "Unclassified."

```python
AUTOMATED_SENDER = re.compile(
    r"(no-?reply|do-?not-?reply|notifications?|alerts?|mailer|bounce|updates?|info|news|support|hello)@",
    re.I)
```

Sources: [mailmaster/classifier.py:31-33](mailmaster/classifier.py#L31-L33)

A message is considered automated if:
1. The `fromAddress` matches the `AUTOMATED_SENDER` regex.
2. It contains `list-unsubscribe`, `list-id`, or `precedence: bulk/list` headers.

Sources: [mailmaster/classifier.py:48-51](mailmaster/classifier.py#L48-L51)

## Logic Precedence

The `classify(m)` function evaluates rules in the following specific order:

```mermaid
flowchart TD
    A[Folder: Junk/Deleted] --> B[Metadata: Flagged/High Importance]
    B --> C[Keywords: Transactions]
    C --> D[Keywords: Promotions]
    D --> E[Headers: Mailing List]
    E --> F[Automated + Keywords: Updates]
    F --> G[Automated Only: Unclassified]
    G --> H[Outlook 'Other' Folder: Unclassified]
    H --> I[Default: Priority]
```

Sources: [mailmaster/classifier.py:38-78](mailmaster/classifier.py#L38-L78)

## Implementation Example

The normalized message object `m` requires specific keys for the classifier to function. The `imap_provider.py` ensures these fields are populated during the fetch phase.

```python
# Normalized message structure used by classifier
m = {
    "folder": "inbox",
    "subject": "Your order #123",
    "preview": "Thank you for your purchase...",
    "fromAddress": "store@example.com",
    "headers": {"list-unsubscribe": "..."},
    "importance": "normal",
    "flagged": False,
    "focused": None
}
```

Sources: [mailmaster/imap_provider.py:126-136](mailmaster/imap_provider.py#L126-L136), [tests/test_classifier.py:4-9](tests/test_classifier.py#L4-L9)

The classification engine returns a tuple containing the category name and the specific reason for the match (e.g., `("Transactions", 'Mentions "receipt"')`). This reason is displayed in the UI to help you understand why an email was filed in a particular card.
Sources: [mailmaster/classifier.py:37](mailmaster/classifier.py#L37), [mailmaster/static/app.js:235](mailmaster/static/app.js#L235)

## Summary of Customization
To customize sorting for your specific needs, you should edit the global word lists in `mailmaster/classifier.py`. Adding a new term to `TRANSACTION_WORDS` will immediately affect how future synchronized emails are categorized across all connected accounts. The system is designed to be lightweight, relying on simple string containment checks rather than complex machine learning models.
Sources: [mailmaster/classifier.py:1-4](mailmaster/classifier.py#L1-L4), [README.md:104-106](README.md#L104-L106)
