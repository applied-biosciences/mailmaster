---
title: "Pytest Configuration and Fixtures"
wiki_page_id: "page-test-config"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/test_app_demo.py](tests/test_app_demo.py)
- [tests/test_classifier.py](tests/test_classifier.py)
- [tests/test_imap.py](tests/test_imap.py)
- [tests/test_unsubscribe.py](tests/test_unsubscribe.py)
- [mailmaster/app.py](mailmaster/app.py)
</details>

# Pytest Configuration and Fixtures

MailMaster utilizes a comprehensive testing suite powered by Pytest to validate sorting logic, IMAP provider interactions, and API endpoints. The testing architecture relies on specialized fixtures and monkeypatching to simulate network environments and stateful interactions without requiring live email accounts.

## Core Test Fixtures and Setup

The test suite establishes specific environments for different types of verification. Most notably, the `client` fixture enables end-to-end API checks by simulating the Flask application environment in a controlled state.

### API Testing Environment
The `client` fixture resets the application state before each test. It clears the primary message `STORE` and the `demo_data` state to ensure test isolation.

```python
@pytest.fixture()
def client():
    A.STORE.clear()
    A.demo_data._STATE.clear()
    return A.app.test_client()
```

Sources: [tests/test_app_demo.py:12-16](tests/test_app_demo.py#L12-L16)

### Simulated IMAP Environment
For protocol-level testing, the suite uses a `fake` fixture that monkeypatches `imaplib.IMAP4_SSL`. This allows the tests to verify folder selection, UID fetching, and deletion logic against a `FakeIMAP` class that logs every command issued by the provider.

```mermaid
flowchart TD
    subgraph Test_Suite
        FIXTURE[fake fixture]
        TEST[test_fetch_and_classify]
    end
    subgraph Mock_Objects
        MOCK[FakeIMAP Class]
        LOG[Command Log]
    end
    FIXTURE -->|Monkeypatch| MOCK
    TEST -->|Call Provider| MOCK
    MOCK -->|Record| LOG
    TEST -->|Assert| LOG
```

The `FakeIMAP` class simulates a Gmail server with three folders: `INBOX`, `[Gmail]/Spam`, and `[Gmail]/Trash`.
Sources: [tests/test_imap.py:19-56](tests/test_imap.py#L19-L56), [tests/test_imap.py:64-67](tests/test_imap.py#L64-L67)

## Testing Strategies and Methods

### Mocking and Monkeypatching
The suite heavily employs monkeypatching to intercept external system calls. This is used for:
*  **Web Browser Access**: Intercepting `webbrowser.open` calls to verify that only authorized URLs are opened.
*  **Internal Constants**: Overriding `DELETE_CHUNK` sizes to test batching logic for large deletions.
*  **Network Protocols**: Replacing standard library network clients with simulated classes.

Sources: [tests/test_app_demo.py:47-52](tests/test_app_demo.py#L47-L52), [tests/test_imap.py:91-96](tests/test_imap.py#L91-L96)

### API Security Verification
Tests specifically validate the custom security headers and origin protections implemented in the application.
*  **X-MailMaster Header**: Verifies that `POST` requests without the `X-MailMaster: 1` header are rejected with a `403 Forbidden` status.
*  **DNS Rebinding Protection**: Ensures that requests with an unexpected `Host` header are blocked.

Sources: [tests/test_app_demo.py:55-61](tests/test_app_demo.py#L55-L61), [mailmaster/app.py:41-50](mailmaster/app.py#L41-L50)

## Categorized Test Modules

| Test Module | Primary Focus | Key Dependencies |
| :--- | :--- | :--- |
| `test_app_demo.py` | End-to-end API logic, summary counts, and security. | `app.py`, `demo_data.py` |
| `test_imap.py` | IMAP protocol handling, UID fetching, and folder mapping. | `imap_provider.py`, `imaplib` |
| `test_classifier.py` | Sorting rules and keyword matching accuracy. | `classifier.py` |
| `test_unsubscribe.py` | Header parsing and RFC compliance (One-Click/Mailto). | `unsubscribe.py` |

Sources: [tests/test_app_demo.py:1](tests/test_app_demo.py#L1), [tests/test_imap.py:1](tests/test_imap.py#L1), [tests/test_classifier.py:1](tests/test_classifier.py#L1), [tests/test_unsubscribe.py:1](tests/test_unsubscribe.py#L1)

## Logic Validation Flows

### Unsubscribe Logic Flow
The tests for the `unsubscribe` module verify the hierarchy of methods extracted from email headers.

```mermaid
sequenceDiagram
    participant T as Test Function
    participant U as Unsubscribe Module
    T->>U: options(headers)
    U-->>T: returns {one_click_url, mailto, http_url}
    T->>U: method(opts)
    Note over U: Prioritizes one-click > email > link
    U-->>T: returns "one-click" | "email" | "link"
```

Sources: [tests/test_unsubscribe.py:4-15](tests/test_unsubscribe.py#L4-L15)

### Classification Logic Verification
The `test_classifier` module uses a helper function `msg()` to generate normalized message structures. This allows tests to verify that specific subjects (e.g., "Your receipt") or headers (e.g., `list-unsubscribe`) result in the correct `CATEGORIES` assignment.
Sources: [tests/test_classifier.py:4-23](tests/test_classifier.py#L4-L23)

## Summary
The Pytest configuration in MailMaster focuses on high-fidelity simulation of the email ecosystem. By utilizing specialized fixtures like `client` and `fake`, the suite ensures that complex interactions—such as bulk unsubscribing from multiple senders or batching IMAP deletions—function correctly across different providers without requiring live network connections.
