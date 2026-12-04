---
title: "Testing the Classifier"
wiki_page_id: "page-test-classifier"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/test_classifier.py](tests/test_classifier.py)
- [mailmaster/classifier.py](mailmaster/classifier.py)
- [tests/test_imap.py](tests/test_imap.py)
- [mailmaster/app.py](mailmaster/app.py)
- [tests/test_app_demo.py](tests/test_app_demo.py)
- [mailmaster/demo_data.py](mailmaster/demo_data.py)
</details>

# Testing the Classifier

Testing the Classifier ensures that the MailMaster sorting engine accurately categorizes incoming emails into predefined buckets such as Priority, Transactions, and Promotions. The test suite validates the keyword-based logic, regex patterns for automated senders, and folder-level overrides that drive the organization of the user's unified inbox.

The testing framework utilizes `pytest` to execute unit tests against the `classifier.py` logic and integration tests within the IMAP and API layers. These tests verify that metadata extracted from email headers—such as `List-Unsubscribe` or `Importance`—correctly influences the final classification result.

## Classifier Logic and Categories

The system sorts every email into one of eight specific categories. Tests verify that the `CATEGORIES` list remains consistent and that the `classify()` function returns the correct category name and a descriptive reason for its decision.

| Category | Description | Source |
| :--- | :--- | :--- |
| **Priority** | Emails from real people or marked with high importance. | `classifier.py:53` |
| **Transactions** | Receipts, invoices, and shipping updates. | `classifier.py:56` |
| **Updates** | Security alerts, sign-in notifications, and account reminders. | `classifier.py:65` |
| **Promotions** | Marketing emails containing keywords like "sale" or "discount". | `classifier.py:60` |
| **Mailing List** | Newsletters identified by unsubscribe headers or bulk precedence. | `classifier.py:63` |
| **Unclassified** | Automated emails that do not match specific keyword rules. | `classifier.py:67` |
| **Junk** | Emails found in the server's "Junk" or "Spam" folders. | `classifier.py:46` |
| **Deleted Mail** | Emails found in the server's "Trash" or "Deleted" folders. | `classifier.py:44` |

Sources: [mailmaster/classifier.py:7-10](mailmaster/classifier.py#L7-L10), [tests/test_classifier.py:14-16](tests/test_classifier.py#L14-L16)

## Testing Architecture

The testing architecture for the classifier spans from isolated unit tests of the classification function to full system integration tests using simulated IMAP servers and demo data.

### Classification Data Flow

The following diagram illustrates how raw message data is transformed and evaluated by the classifier during testing.

```mermaid
flowchart TD
    A[Raw Email Headers/Body] --> B[Normalization]
    B --> C{Folder Check}
    C -- Junk/Deleted --> D[Assign Fixed Category]
    C -- Inbox --> E{Keyword/Header Analysis}
    E -- Matches Transaction Words --> F[Transactions]
    E -- Matches Promo Words --> G[Promotions]
    E -- List-Unsubscribe Present --> H[Mailing List]
    E -- No Match & Automated --> I[Unclassified]
    E -- Default --> J[Priority]
```

The diagram shows the decision tree implemented in `mailmaster/classifier.py` and validated by `tests/test_classifier.py`.

Sources: [mailmaster/classifier.py:42-75](mailmaster/classifier.py#L42-L75), [tests/test_classifier.py:4-10](tests/test_classifier.py#L4-L10)

## Unit Testing Rules

Unit tests in `tests/test_classifier.py` use a helper function `msg()` to create normalized message dictionaries. These tests isolate the classification logic from network concerns.

### Keyword Matching
Tests confirm that specific keywords in the subject or preview trigger the correct category:
*  **Transactions**: Triggers on "Your receipt from Uber".
*  **Promotions**: Triggers on "40% off everything" when a `list-unsubscribe` header is present.
*  **Updates**: Triggers on "New sign-in to your account" from a `no-reply` address.

Sources: [tests/test_classifier.py:23-28](tests/test_classifier.py#L23-L28), [mailmaster/classifier.py:12-32](mailmaster/classifier.py#L12-L32)

### Automated Sender Detection
The classifier uses a regular expression `AUTOMATED_SENDER` to identify non-personal accounts. Tests verify that senders like `no-reply@dropbox.com` are identified as automated, which prevents them from being classified as "Priority" even if they lack other markers.

Sources: [mailmaster/classifier.py:34-36](mailmaster/classifier.py#L34-L36), [tests/test_classifier.py:32-33](tests/test_classifier.py#L32-L33)

## Integration Testing

Integration tests verify that the classifier works correctly when receiving real data from the IMAP provider or the internal API.

### IMAP Integration
`tests/test_imap.py` uses a `FakeIMAP` class to simulate a Gmail server. It verifies that fetched messages are correctly passed to the classifier. For example, a message with a `List-Unsubscribe` header is fetched and successfully asserted as "Promotions".

Sources: [tests/test_imap.py:65-74](tests/test_imap.py#L65-L74), [mailmaster/app.py:59-64](mailmaster/app.py#L59-L64)

### Demo Mode Validation
In `DEMO_MODE`, the system uses `mailmaster/demo_data.py` to populate the UI. `tests/test_app_demo.py` performs end-to-end API checks to ensure that the `/api/summary` endpoint returns items with the expected classifications, such as "Unclassified" for specific automated samples.

Sources: [tests/test_app_demo.py:27-31](tests/test_app_demo.py#L27-L31), [mailmaster/demo_data.py:19-45](mailmaster/demo_data.py#L19-L45)

## Test Configuration

Tests are executed via `pytest`. Environment variables are set in `tests/conftest.py` to ensure the application runs in a safe, isolated state.

| Variable | Value | Purpose |
| :--- | :--- | :--- |
| `DEMO_MODE` | `1` | Disables real network calls and uses sample data. |
| `MAILMASTER_DATA` | `tempfile.mkdtemp()` | Redirects data storage to a temporary directory. |

Sources: [tests/conftest.py:5-9](tests/conftest.py#L5-L9), [README.md:144-147](README.md#L144-L147)

The testing suite ensures that as keyword lists in `classifier.py` are tuned, the core logic for high-priority personal mail and automated notifications remains reliable across all supported providers.
