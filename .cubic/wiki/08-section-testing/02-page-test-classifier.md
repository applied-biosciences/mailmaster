---
title: "Testing the Classifier Engine"
wiki_page_id: "page-test-classifier"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/classifier.py](mailmaster/classifier.py)
- [tests/test_classifier.py](tests/test_classifier.py)
- [mailmaster/app.py](mailmaster/app.py)
- [tests/test_app_demo.py](tests/test_app_demo.py)
- [tests/test_imap.py](tests/test_imap.py)
- [mailmaster/demo_data.py](mailmaster/demo_data.py)
</details>

# Testing the Classifier Engine

Testing the Classifier Engine ensures that incoming emails are correctly sorted into predefined categories based on their content, headers, and folder locations. The engine uses a rules-based approach to analyze normalized message objects and assign them a category and a descriptive reason for that classification.

The test suite validates the accuracy of these rules by simulating various email scenarios, including personal correspondence, automated notifications, marketing material, and transactions. These tests verify that the `classify` function correctly identifies keywords and metadata to maintain an organized inbox.

## Classification Logic and Categories

The system sorts emails into eight distinct categories. The `classify` function evaluates a message against a sequence of rules, returning the first matching category.

| Category | Description |
| :--- | :--- |
| **Priority** | High-importance emails or direct correspondence from people. |
| **Transactions** | Receipts, invoices, shipping updates, and billing information. |
| **Updates** | Security alerts, sign-in notifications, and account reminders. |
| **Promotions** | Sales, discounts, and marketing offers. |
| **Mailing List** | Newsletters and list-based emails containing unsubscribe headers. |
| **Unclassified** | Automated emails with no clear topic or emails filed under "Other" by Outlook. |
| **Junk** | Emails found in the Junk or Spam folder. |
| **Deleted Mail** | Emails found in the Deleted Items or Trash folder. |

Sources: [mailmaster/classifier.py:6](mailmaster/classifier.py#L6) , [tests/test_classifier.py:12-14](tests/test_classifier.py#L12-L14)

### Classification Flow

The classifier follows a specific order of operations to determine the correct category. Folder-based rules take precedence, followed by importance flags, and then keyword matching.

```mermaid
flowchart TD
    Start[Normalized Message] --> FolderCheck{Folder Check}
    FolderCheck -->|deleted| Deleted[Deleted Mail]
    FolderCheck -->|junk| Junk[Junk]
    FolderCheck -->|inbox/other| Flags{Flags/High Importance}
    
    Flags -->|Yes| Priority[Priority]
    Flags -->|No| TransCheck{Transaction Keywords}
    
    TransCheck -->|Match| Transactions[Transactions]
    TransCheck -->|No Match| PromoCheck{Promotion Keywords}
    
    PromoCheck -->|Match| Promotions[Promotions]
    PromoCheck -->|No Match| ListCheck{Unsubscribe Headers}
    
    ListCheck -->|Yes| MailingList[Mailing List]
    ListCheck -->|No| AutoCheck{Automated Sender}
    
    AutoCheck -->|Match| UpdateCheck{Update Keywords}
    UpdateCheck -->|Match| Updates[Updates]
    UpdateCheck -->|No Match| Unclassified[Unclassified]
    
    AutoCheck -->|No Match| OutlookCheck{Outlook Focused?}
    OutlookCheck -->|Focused| Priority
    OutlookCheck -->|Other| Unclassified
    OutlookCheck -->|None| Priority
```

Sources: [mailmaster/classifier.py:38-75](mailmaster/classifier.py#L38-L75)

## Unit Testing of Rules

Unit tests utilize a helper function `msg()` to create normalized message dictionaries with default values. This allows tests to focus on specific attributes such as subjects, headers, or sender addresses.

### Keyword and Header Validation
Tests confirm that specific keywords in the subject or body trigger the correct classification.
*  **Transactions:** Mentions of "receipt", "invoice", or "order".
*  **Promotions:** "40% off" combined with a `list-unsubscribe` header.
*  **Mailing List:** Presence of `list-id` or `list-unsubscribe` headers.
*  **Updates:** Security-related keywords like "New sign-in" from automated addresses.

### Automated vs. Personal Senders
The engine distinguishes between automated systems and human senders. An `AUTOMATED_SENDER` regex identifies common system prefixes like `no-reply@` or `notifications@`. If an automated sender does not match "Update" or "Transaction" keywords, it is relegated to "Unclassified".

Sources: [tests/test_classifier.py:4-10](tests/test_classifier.py#L4-L10), [tests/test_classifier.py:21-30](tests/test_classifier.py#L21-L30), [mailmaster/classifier.py:31-34](mailmaster/classifier.py#L31-L34)

## Integration with Data Providers

Testing also covers how the classifier interacts with data providers like IMAP. The `fetch_and_classify` test in `test_imap.py` demonstrates the end-to-end flow of fetching raw bytes, normalizing them, and applying classification.

```mermaid
sequenceDiagram
    participant T as Test Suite
    participant I as IMAP Provider
    participant C as Classifier
    T->>I: fetch(account, limits)
    I->>I: Normalize raw email bytes
    I->>C: classify(normalized_msg)
    C-->>I: (category, reason)
    I-->>T: List of categorized messages
```

The system handles specific IMAP folder attributes to ensure folder-based classification works across different providers (e.g., Gmail's `[Gmail]/Spam` mapping to the `junk` internal folder).

Sources: [tests/test_imap.py:84-93](tests/test_imap.py#L84-L93), [mailmaster/app.py:65-68](mailmaster/app.py#L65-L68)

## Integration Testing via Demo Mode

The `test_app_demo.py` suite performs end-to-end API checks using `demo_data.py`. This verifies that the `/api/summary` endpoint correctly reports categories for a set of pre-defined sample emails.

```python
def test_summary(client):
    d = client.get("/api/summary").json
    assert len(d["accounts"]) == 3 and "Deleted Mail" in d["categories"]
    # Verifies the distribution of categories in demo data
    assert counts(client)["Deleted Mail"] == 2
    assert counts(client)["Unclassified"] == 1
```

Sources: [tests/test_app_demo.py:27-31](tests/test_app_demo.py#L27-L31), [mailmaster/demo_data.py:15-38](mailmaster/demo_data.py#L15-L38)

## Summary of Test Coverage

The testing infrastructure for the Classifier Engine covers:
1.  **Rule Accuracy:** Direct unit tests for the `classify` logic.
2.  **Edge Cases:** Handling of "Unclassified" mail and Outlook's "Focused" vs. "Other" inbox status.
3.  **End-to-End Flow:** Integration from raw IMAP fetch to the final API response.
4.  **Keyword Robustness:** Verification of `TRANSACTION_WORDS`, `PROMO_WORDS`, and `UPDATE_WORDS` effectiveness.

Sources: [tests/test_classifier.py](tests/test_classifier.py), [tests/test_app_demo.py](tests/test_app_demo.py), [tests/test_imap.py](tests/test_imap.py)
