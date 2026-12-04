---
title: "Customizing Classification Rules"
wiki_page_id: "page-custom-classification"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/classifier.py](mailmaster/classifier.py)
- [tests/test_classifier.py](tests/test_classifier.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [README.md](README.md)
</details>

# Customizing Classification Rules

Classification rules in MailMaster sort emails into specific categories based on content, headers, and sender information. This system uses keyword lists and regex patterns to determine the intent of an email, moving it from a raw state into a categorized item for the user interface.

The classification logic resides primarily in the `mailmaster/classifier.py` module. Developers can tune the inbox experience by editing keyword lists or modifying the logic within the `classify` function.

Sources: [mailmaster/classifier.py:1-5](mailmaster/classifier.py#L1-L5), [README.md:143-143](README.md#L143)

## Classification Architecture

The classification system operates as a pure function that takes a normalized message object and returns a category string and a reason for the classification. This occurs during the data synchronization phase when emails are fetched from providers.

```mermaid
flowchart TD
    A[Raw Email Data] --> B[Normalization]
    B --> C[classifier.classify]
    subgraph Logic[Classification Logic]
    C --> D{Folder Check}
    D -- Deleted/Junk --> E[Assign Folder Cat]
    D -- Inbox --> F{Importance/Flag}
    F -- Yes --> G[Priority]
    F -- No --> H{Keyword Match}
    H -- Transactional --> I[Transactions]
    H -- Promotional --> J[Promotions]
    H -- List Header --> K[Mailing List]
    H -- Automated --> L[Updates/Unclassified]
    H -- Default --> M[Priority/Unclassified]
    end
    E & G & I & J & K & L & M --> N[Final UI Category]
```

*The diagram shows the sequence of checks performed to assign an email to a category.*

Sources: [mailmaster/classifier.py:38-78](mailmaster/classifier.py#L38-L78), [mailmaster/app.py:64-67](mailmaster/app.py#L64-L67)

## Categorization Logic

MailMaster supports eight standard categories. Every email is processed through a series of conditional checks in `classifier.py`.

| Category | Description | Primary Logic |
| :--- | :--- | :--- |
| **Priority** | High importance or personal mail | Flagged, "high" importance, or non-automated personal sender. |
| **Transactions** | Financial or order-related mail | Matches `TRANSACTION_WORDS` in subject or preview. |
| **Updates** | Notifications and security alerts | Automated sender matching `UPDATE_WORDS`. |
| **Promotions** | Marketing and sales mail | Matches `PROMO_WORDS` or bulk mail with promo keywords. |
| **Mailing List** | Newsletters and subscriptions | Contains `list-unsubscribe` or `list-id` headers. |
| **Unclassified** | Automated mail with no clear topic | Automated senders that fail keyword matching. |
| **Junk** | Spam or junk mail | Email found in the provider's Junk/Spam folder. |
| **Deleted Mail** | Trash or deleted items | Email found in the provider's Deleted/Trash folder. |

Sources: [mailmaster/classifier.py:7-35](mailmaster/classifier.py#L7-L35), [mailmaster/classifier.py:38-78](mailmaster/classifier.py#L38-L78), [tests/test_classifier.py:12-13](tests/test_classifier.py#L12-L13)

## Customizing Keyword Lists

You can tune classification by modifying the three global keyword lists in `mailmaster/classifier.py`. The `_has(text, words)` helper function performs substring matching against these lists.

### Transaction Words
The `TRANSACTION_WORDS` list identifies commerce-related activity. 
*  **Targeting:** Scans the subject and the first 400 characters of the preview.
*  **Examples:** "receipt", "invoice", "order confirmation", "shipping", "itinerary".

### Promotion Words
The `PROMO_WORDS` list identifies marketing content.
*  **Targeting:** Always scans the subject. Scans the preview only if the email is identified as bulk mail.
*  **Examples:** "% off", "sale", "discount", "black friday", "shop now".

### Update Words
The `UPDATE_WORDS` list identifies automated account notifications.
*  **Targeting:** Only applied if the sender matches the `AUTOMATED_SENDER` regex.
*  **Examples:** "security alert", "password", "verification", "one-time code".

Sources: [mailmaster/classifier.py:9-32](mailmaster/classifier.py#L9-L32), [mailmaster/classifier.py:46-47](mailmaster/classifier.py#L46-L47), [mailmaster/classifier.py:59-65](mailmaster/classifier.py#L59-L65)

## Technical Implementation Details

### Automated Sender Detection
The system uses a regular expression to identify automated or system-generated email addresses. This is critical for distinguishing between a personal "Priority" email and an "Update" or "Unclassified" email.

```python
# mailmaster/classifier.py:33-35
AUTOMATED_SENDER = re.compile(
    r"(no-?reply|do-?not-?reply|notifications?|alerts?|mailer|bounce|updates?|info|news|support|hello)@",
    re.I)
```

Sources: [mailmaster/classifier.py:33-35](mailmaster/classifier.py#L33-L35)

### Header-Based Identification
Emails are identified as "bulk" or "Mailing List" based on the presence of specific headers provided by the IMAP or Microsoft Graph providers.

```mermaid
classDiagram
    class NormalizedMessage {
        +String folder
        +String subject
        +String preview
        +String fromAddress
        +String importance
        +Boolean flagged
        +String focused
        +Dict headers
    }
    class Classifier {
        +classify(m)
        -_has(text, words)
    }
    Classifier ..> NormalizedMessage : analyzes
```

*The class relationship between the message data structure and the classifier.*

Sources: [mailmaster/classifier.py:46-49](mailmaster/classifier.py#L46-L49), [mailmaster/imap_provider.py:108-121](mailmaster/imap_provider.py#L108-L121)

### Order of Operations
The `classify` function follows a strict priority order:
1.  **Folder Context:** If the message is in "junk" or "deleted", it is immediately categorized as such.
2.  **User Priority:** Flagged or "high" importance messages become "Priority".
3.  **Keyword Matching:** Transactions are checked before Promotions.
4.  **Bulk Headers:** Emails with unsubscribe headers are categorized as "Mailing List" if they fail previous checks.
5.  **Automated Status:** Automated senders are filtered into "Updates" or "Unclassified".
6.  **Outlook Context:** Messages filed in Outlook's "Other" inbox are treated as "Unclassified" or "Updates" depending on content.

Sources: [mailmaster/classifier.py:38-78](mailmaster/classifier.py#L38-L78), [tests/test_classifier.py:23-38](tests/test_classifier.py#L23-L38)

## Testing Custom Rules

The project includes a test suite in `tests/test_classifier.py` to verify rule accuracy. When adding new keywords or modifying logic, you should update these tests to ensure no regressions occur in category assignment.

```python
# Example test case from tests/test_classifier.py:27
def test_rules():
    assert classify(msg(subject="Your receipt from Uber"))[0] == "Transactions"
```

Sources: [tests/test_classifier.py:1-38](tests/test_classifier.py#L1-L38)

## Summary

Customizing classification rules involves modifying the keyword lists and regex patterns within `mailmaster/classifier.py`. The system prioritizes folder location and user flags before applying keyword-based content analysis. By refining the `TRANSACTION_WORDS`, `PROMO_WORDS`, and `UPDATE_WORDS` lists, developers can significantly alter how the application organizes diverse email streams.
