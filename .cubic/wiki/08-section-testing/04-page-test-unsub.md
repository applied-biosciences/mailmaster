---
title: "Testing Unsubscribe Flows"
wiki_page_id: "page-test-unsub"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [tests/test_unsubscribe.py](tests/test_unsubscribe.py)
- [tests/test_app_demo.py](tests/test_app_demo.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/demo_data.py](mailmaster/demo_data.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)

</details>

# Testing Unsubscribe Flows

Testing unsubscribe flows ensures that MailMaster accurately identifies and executes unsubscribe requests across different email providers. The test suite validates the parsing of RFC 2369 and RFC 8058 headers, the execution of one-click and email-based unsubscribes, and the integration of these flows within the web API. 

The testing infrastructure includes unit tests for header logic and end-to-end API checks using a simulated environment. This allows developers to verify behavior without sending live emails or making external network requests.
Sources: [mailmaster/unsubscribe.py:1-4](mailmaster/unsubscribe.py#L1-L4), [tests/test_app_demo.py:1-7](tests/test_app_demo.py#L1-L7)

## Unsubscribe Logic Validation

The system tests the `unsubscribe` module to ensure it correctly identifies available methods from email headers. Tests cover three primary methods: one-click (HTTPS POST), email (mailto), and external link (HTTP/S GET).

### Header Parsing Tests
Tests verify that `unsubscribe.options()` extracts URLs and mailto addresses from `list-unsubscribe` and `list-unsubscribe-post` headers. 
Sources: [mailmaster/unsubscribe.py:7-21](mailmaster/unsubscribe.py#L7-L21), [tests/test_unsubscribe.py:4-14](tests/test_unsubscribe.py#L4-L14)

| Test Case | Expected Output | Logic |
| :--- | :--- | :--- |
| One-Click Header | `one-click` method | Presence of `List-Unsubscribe=One-Click` in post headers. |
| Mailto Header | `email` method | Presence of `mailto:` scheme in unsubscribe links. |
| HTTP Link Header | `link` method | Presence of standard web URL without one-click metadata. |
| Empty Headers | `None` | Handling of missing or malformed headers. |
Sources: [tests/test_unsubscribe.py:4-16](tests/test_unsubscribe.py#L4-L16)

### Security and Address Blocking
The test suite includes checks for `_is_public_host` to ensure the system blocks unsubscribe attempts directed at private network addresses, preventing SSRF (Server Side Request Forgery).
Sources: [mailmaster/unsubscribe.py:31-46](mailmaster/unsubscribe.py#L31-L46), [tests/test_unsubscribe.py:19-22](tests/test_unsubscribe.py#L19-L22)

```mermaid
flowchart TD
    A[Start URL Validation] --> B{Parse Hostname}
    B -- No Host --> C[Return False]
    B -- Valid Host --> D[Resolve IP Addresses]
    D --> E{Is IP Private/Local?}
    E -- Yes --> F[Block Request]
    E -- No --> G[Allow Request]
    F --> H[Return False]
    G --> I[Return True]
```

The diagram above illustrates how the system validates whether an unsubscribe URL is safe to contact.
Sources: [mailmaster/unsubscribe.py:31-46](mailmaster/unsubscribe.py#L31-L46)

## End-to-End API Testing

API testing is performed in "Demo Mode" using `test_app_demo.py`. This verifies the integration between the frontend, the Flask API, and the unsubscribe logic.

### Bulk Unsubscribe Workflow
Tests simulate selecting multiple messages and triggering the bulk unsubscribe API. The test validates that the system:
1. Filters messages to find those with valid unsubscribe headers.
2. Executes the unsubscribe action for each unique sender.
3. Optionally deletes all messages from those senders if requested.
Sources: [mailmaster/app.py:270-285](mailmaster/app.py#L270-L285), [tests/test_app_demo.py:34-40](tests/test_app_demo.py#L34-L40)

```mermaid
sequenceDiagram
    participant User as Test Client
    participant API as Flask app.py
    participant Sub as unsubscribe.py
    participant Data as demo_data.py
    
    User->>API: POST /api/unsubscribe/bulk {ids: [...]}
    API->>Sub: options(headers)
    Sub-->>API: {one_click_url, mailto, http_url}
    API->>Sub: perform(opts, send_mail_fn)
    Sub-->>API: {status: "done", message: "..."}
    API->>Data: delete(acc_id, items, permanent)
    Data-->>API: [deleted_ids]
    API-->>User: JSON {results: [...], deleted: [...]}
```

This sequence shows the data flow during a bulk unsubscribe test operation.
Sources: [mailmaster/app.py:270-285](mailmaster/app.py#L270-L285), [tests/test_app_demo.py:34-40](tests/test_app_demo.py#L34-L40)

### Individual Unsubscribe API
The `/api/unsubscribe` endpoint is tested to ensure it handles single message requests. The test verifies that if `deleteAll` is true, the system identifies all messages from the same sender across all accounts and moves them to the `Deleted Mail` folder.
Sources: [mailmaster/app.py:255-267](mailmaster/app.py#L255-L267), [tests/test_app_demo.py:34-40](tests/test_app_demo.py#L34-L40)

## Implementation Details in Tests

### Mocking and Simulations
- **Demo Data:** The `demo_data.py` file provides static messages with various header configurations (LIST, ONECLICK, LINK) to trigger different code paths.
- **Mail Sending:** During tests, the `send_mail_fn` is replaced with a lambda that records sent emails in a list rather than connecting to an SMTP server.
- **State Reset:** The `@pytest.fixture` ensures that `STORE` and `_STATE` are cleared before each test to maintain isolation.
Sources: [mailmaster/demo_data.py:8-13](mailmaster/demo_data.py#L8-L13), [tests/test_unsubscribe.py:25-31](tests/test_unsubscribe.py#L25-L31), [tests/test_app_demo.py:12-16](tests/test_app_demo.py#L12-L16)

### API Parameters for Unsubscribe
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `id` | string | The internal key of the message to unsubscribe from. |
| `ids` | array | A list of message keys for bulk operations. |
| `deleteAll` | boolean | If true, deletes all existing mail from the sender. |
| `permanent` | boolean | If true, bypasses the Trash folder during deletion. |
Sources: [mailmaster/app.py:255-285](mailmaster/app.py#L255-L285), [mailmaster/static/app.js:275-300](mailmaster/static/app.js#L275-L300)

Testing Unsubscribe Flows ensures that MailMaster remains a reliable tool for email cleanup. By validating header parsing and API orchestration through simulated environments, the project maintains high technical accuracy in its primary features.
Sources: [tests/test_app_demo.py:1-7](tests/test_app_demo.py#L1-L7)
