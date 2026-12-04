---
title: "Pytest Configuration"
wiki_page_id: "page-test-config"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/conftest.py](tests/conftest.py)
- [tests/test_app_demo.py](tests/test_app_demo.py)
- [tests/test_classifier.py](tests/test_classifier.py)
- [tests/test_imap.py](tests/test_imap.py)
- [tests/test_unsubscribe.py](tests/test_unsubscribe.py)
- [README.md](README.md)
</details>

# Pytest Configuration

MailMaster uses the Pytest framework to validate application logic, sorting rules, and communication protocols. The test suite ensures technical accuracy across several domains: API endpoints in demo mode, email classification logic, IMAP provider interactions, and unsubscribe handling.

Tests run against a local environment where network calls are often mocked or handled in a controlled "demo mode" to ensure stability and speed during development and release workflows.

Sources: [README.md:162-165](README.md#L162-L165), [tests/test_app_demo.py:1-2](tests/test_app_demo.py#L1-L2)

## Test Environment and Execution

Developers execute tests using `pytest -q` after installing dependencies from `requirements.txt` and `requirements-dev.txt`. The suite is integrated into the GitHub Actions workflow (`.github/workflows/build.yml`), which validates code before publishing a release.

Sources: [README.md:143-150](README.md#L143-L150), [README.md:162-165](README.md#L162-L165)

### Fixtures and Mocking Structure

The application utilizes Pytest fixtures to provide isolated testing environments, particularly for API and network-related tests.

*  **API Client Fixture:** The `client()` fixture in `tests/test_app_demo.py` clears the global `STORE` and `demo_data._STATE` before providing a Flask test client. This ensures each test starts with a fresh, predictable state.
*  **Monkeypatching:** Tests extensively use the `monkeypatch` fixture to swap real network calls with simulated behavior. For example, `tests/test_imap.py` patches `imaplib.IMAP4_SSL` with a `FakeIMAP` class to test IMAP logic without a live server.

Sources: [tests/test_app_demo.py:11-15](tests/test_app_demo.py#L11-L15), [tests/test_imap.py:65-68](tests/test_imap.py#L65-L68)

This diagram shows the relationship between fixtures and the test execution environment:

```mermaid
flowchart TD
    PT[Pytest Runner] --> FIX[Fixtures]
    FIX --> CLIENT[Flask Test Client]
    FIX --> MP[Monkeypatch]
    
    CLIENT --> API[API Endpoints]
    MP --> IMAP[Fake IMAP Server]
    MP --> BROWSER[Mock Web Browser]
    
    API -.-> STORE[(Global Store)]
    IMAP -.-> PROVIDER[IMAP Provider]
```

A diagram representing the fixture-based test isolation.

## Categorized Test Modules

The test suite is divided into specialized modules targeting specific components of the architecture.

### API and Demo Mode Testing
`tests/test_app_demo.py` validates the Flask API. It ensures that critical endpoints like `/api/summary`, `/api/delete`, and `/api/unsubscribe/bulk` behave correctly when `DEMO_MODE=1` is active. It also verifies security measures, such as rejecting requests missing the `X-MailMaster` header.

Sources: [tests/test_app_demo.py:7-9](tests/test_app_demo.py#L7-L9), [tests/test_app_demo.py:46-52](tests/test_app_demo.py#L46-L52)

### Classification Logic
`tests/test_classifier.py` evaluates the sorting rules defined in `classifier.py`. It uses a helper function `msg()` to construct mock email objects and asserts that they are assigned to the correct categories based on headers, subjects, and importance.

Sources: [tests/test_classifier.py:4-9](tests/test_classifier.py#L4-L9), [tests/test_classifier.py:17-26](tests/test_classifier.py#L17-L26)

### IMAP Provider Simulation
`tests/test_imap.py` utilizes a `FakeIMAP` class to simulate a Gmail server. It tests complex IMAP operations including:
*  Authentication failures for incorrect passwords.
*  Fetching and parsing out-of-order UIDs.
*  Moving emails to specific folders (e.g., `[Gmail]/Trash`).
*  Batching large delete operations into chunks.

Sources: [tests/test_imap.py:19-58](tests/test_imap.py#L19-L58), [tests/test_imap.py:71-72](tests/test_imap.py#L71-L72), [tests/test_imap.py:89-94](tests/test_imap.py#L89-L94)

### Unsubscribe Protocols
`tests/test_unsubscribe.py` verifies the parsing of `List-Unsubscribe` headers (RFC 2369 / RFC 8058). It ensures the system correctly identifies one-click, email, and link-based unsubscribe methods and prevents Server-Side Request Forgery (SSRF) by blocking private IP ranges.

Sources: [tests/test_unsubscribe.py:4-8](tests/test_unsubscribe.py#L4-L8), [tests/test_unsubscribe.py:18-21](tests/test_unsubscribe.py#L18-L21)

## Summary of Key Test Functions

| Test Function | Target Component | Purpose |
| :--- | :--- | :--- |
| `test_rejects_requests_from_other_websites` | `app.py` Security | Validates CSRF/DNS-rebinding protection using `X-MailMaster` header. |
| `test_rules` | `classifier.py` | Validates keyword-based sorting into Transactions, Promotions, etc. |
| `test_big_delete_is_split_into_batches` | `imap_provider.py` | Ensures UIDs are chunked to avoid large IMAP command failures. |
| `test_blocks_private_addresses` | `unsubscribe.py` | Validates host checks to prevent internal network requests. |
| `test_settings_including_max` | `settings.py` | Verifies that numeric limits and "Max" settings are handled correctly. |

Sources: [tests/test_app_demo.py:46-52](tests/test_app_demo.py#L46-L52), [tests/test_classifier.py:17-26](tests/test_classifier.py#L17-L26), [tests/test_imap.py:89-94](tests/test_imap.py#L89-L94), [tests/test_unsubscribe.py:18-21](tests/test_unsubscribe.py#L18-L21), [tests/test_app_demo.py:55-62](tests/test_app_demo.py#L55-L62)

## Implementation Detail: Fake IMAP Sequence

The `FakeIMAP` class simulates the sequence of commands exchanged during a mail refresh.

```mermaid
sequenceDiagram
    participant Test as Test Case
    participant Provider as imap_provider.py
    participant Fake as FakeIMAP Class

    Test->>Provider: fetch(acc, ...)
    Provider->>Fake: login(user, pw)
    Fake-->>Provider: OK
    Provider->>Fake: select("INBOX")
    Fake-->>Provider: OK, [b"1"]
    Provider->>Fake: uid("SEARCH", "ALL")
    Fake-->>Provider: OK, [b"10 11"]
    Provider->>Fake: uid("FETCH", "10,11", ...)
    Fake-->>Provider: OK, [Raw Email Data]
    Provider-->>Test: List of normalized messages
```

A sequence diagram showing how the `FakeIMAP` mock handles provider requests during testing.

Sources: [tests/test_imap.py:19-58](tests/test_imap.py#L19-L58), [tests/test_imap.py:76-81](tests/test_imap.py#L76-L81)

Pytest configuration within MailMaster provides a robust validation layer that allows developers to simulate complex email interactions and security constraints without requiring live email accounts, ensuring that the core sorting and management features remain reliable across releases.
