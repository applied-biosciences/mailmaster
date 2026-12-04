---
title: "Testing Providers and Auth"
wiki_page_id: "page-test-providers"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/test\_imap.py](tests/test_imap.py)
- [tests/test\_app\_demo.py](tests/test_app_demo.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/imap\_provider.py](mailmaster/imap_provider.py)
- [tests/test\_classifier.py](tests/test_classifier.py)
</details>

# Testing Providers and Auth

Testing in MailMaster ensures the reliability of email provider integrations and the security of the local application. The test suite verifies account authentication, IMAP protocol handling, and API security using a combination of simulated servers and a dedicated demo mode.

The project employs `pytest` to run automated tests for sorting, unsubscribing, and IMAP handling. These tests confirm that the application correctly interacts with various email providers while maintaining local data integrity.
Sources: [CHANGELOG.md:46-46](CHANGELOG.md#L46), [README.md:143-146](README.md#L143-L146)

## Simulated IMAP Testing

MailMaster tests the `imap_provider` module by simulating a Gmail server. This allows for verification of the IMAP connection logic, folder discovery, and message fetching without requiring active network credentials or a live server.

### Mocking IMAP4_SSL
The test suite uses a `FakeIMAP` class to mimic the behavior of `imaplib.IMAP4_SSL`. This mock class implements standard IMAP commands such as `login`, `list`, `select`, `uid`, and `expunge`. It maintains a log of executed commands to verify that the provider sends the correct sequences to the server.
Sources: [tests/test_imap.py:16-51](tests/test_imap.py#L16-L51), [tests/test_imap.py:61-64](tests/test_imap.py#L61-L64)

```mermaid
sequenceDiagram
    participant Test as Test Suite
    participant Prov as imap_provider
    participant Mock as FakeIMAP (Mock)
    
    Test->>Prov: fetch(ACC, limit)
    Prov->>Mock: login(user, pw)
    Mock-->>Prov: OK
    Prov->>Mock: list()
    Mock-->>Prov: folder_list
    Prov->>Mock: select("INBOX")
    Mock-->>Prov: OK
    Prov->>Mock: uid("SEARCH", ALL)
    Mock-->>Prov: UIDs
    Prov->>Mock: uid("FETCH", chunk)
    Mock-->>Prov: raw_message_data
    Prov-->>Test: normalized_messages
```

This diagram illustrates the flow of a fetch operation using the simulated IMAP server. Sources: [tests/test_imap.py:16-51](tests/test_imap.py#L16-L51), [mailmaster/imap_provider.py:130-154](mailmaster/imap_provider.py#L130-L154)

### Verified IMAP Operations
The test suite validates several critical IMAP behaviors:
*  **Authentication Failure:** Verifies that a wrong password raises an `imaplib.IMAP4.error`. Sources: [tests/test_imap.py:67-69](tests/test_imap.py#L67-L69)
*  **Batch Deletion:** Confirms that large delete operations are split into smaller chunks (e.g., 500 UIDs) to avoid server-side limits. Sources: [tests/test_imap.py:89-94](tests/test_imap.py#L89-L94), [mailmaster/imap_provider.py:204-204](mailmaster/imap_provider.py#L204)
*  **Permanent Deletion:** Ensures that deleting from a trash folder or using the "permanent" flag results in a `STORE +FLAGS.SILENT (\Deleted)` followed by an `EXPUNGE`. Sources: [tests/test_imap.py:97-101](tests/test_imap.py#L97-L101), [mailmaster/imap_provider.py:240-252](mailmaster/imap_provider.py#L240-L252)

## Demo Mode API Testing

The `test_app_demo.py` suite performs end-to-end checks of the Flask API in `DEMO_MODE`. In this mode, the application uses sample data instead of real provider connections, allowing for rapid testing of the user interface logic and API endpoints.

### API Security and CSRF Protection
The application implements security measures to prevent external websites from triggering actions on the local MailMaster server. The tests verify:
*  **X-MailMaster Header:** The server rejects `POST`, `PUT`, `PATCH`, or `DELETE` requests that lack the `X-MailMaster: 1` header. Sources: [mailmaster/app.py:40-42](mailmaster/app.py#L40-L42), [tests/test_app_demo.py:59-63](tests/test_app_demo.py#L59-L63)
*  **Host Validation:** The server only accepts requests where the `Host` header is `localhost` or `127.0.0.1` to prevent DNS-rebinding attacks. Sources: [mailmaster/app.py:38-39](mailmaster/app.py#L38-L39), [tests/test_app_demo.py:64-66](tests/test_app_demo.py#L64-L66)

| Test Scenario | Method | Endpoint | Expected Result |
| :--- | :--- | :--- | :--- |
| Ping Application | GET | `/api/ping` | JSON with app name and version |
| Account Summary | GET | `/api/summary` | List of demo accounts and items |
| Delete Message | POST | `/api/delete` | Item moved to `trash` list |
| Bulk Unsubscribe | POST | `/api/unsubscribe/bulk` | statuses for multiple senders |
| Invalid URL Open | POST | `/api/open-url` | 400 Error for non-web links |
Sources: [tests/test_app_demo.py:23-56](tests/test_app_demo.py#L23-L56)

## Auth and Account Management
Authentication testing covers both traditional IMAP app passwords and Microsoft OAuth flows.

### Password Retrieval
The `api_saved_password` endpoint is tested to ensure it can correctly interact with local password managers (macOS Keychain or Windows Credential Manager) to retrieve stored credentials for a given email and host.
Sources: [mailmaster/app.py:217-228](mailmaster/app.py#L217-L228), [mailmaster/static/app.js:154-167](mailmaster/static/app.js#L154-L167)

### Microsoft Login Flow
Microsoft sign-in testing ensures that the application correctly handles the redirect and callback process.
1.  **Start Login:** The app generates an OAuth state and opens the system browser.
2.  **Callback:** The `/auth/callback` endpoint validates the returned state against the `FLOWS` cache.
3.  **Completion:** Upon successful validation, the account is added via `accounts.upsert`.
Sources: [mailmaster/app.py:114-159](mailmaster/app.py#L114-L159)

```mermaid
flowchart TD
    A[User clicks Outlook] --> B[api_ms_login_start]
    B --> C{CLIENT_ID set?}
    C -- No --> D[Return Error]
    C -- Yes --> E[Open Browser with Auth URI]
    E --> F[User Signs in on Microsoft]
    F --> G[Microsoft redirects to /auth/callback]
    G --> H{State valid?}
    H -- No --> I[Show Expiry Page]
    H -- Yes --> J[Upsert Account and Clear Store]
    J --> K[Show Success Page]
```

This diagram shows the logic for Microsoft authentication testing and implementation. Sources: [mailmaster/app.py:114-159](mailmaster/app.py#L114-L159)

## Classification and Sorting Tests
The `test_classifier.py` file validates the rules used to sort emails into categories. It uses a helper function to create mock message objects with specific headers and content.

*  **Priority:** Verified for messages from people or those marked with high importance/flags. Sources: [tests/test_classifier.py:20-21](tests/test_classifier.py#L20-L21), [mailmaster/classifier.py:53-54](mailmaster/classifier.py#L53-L54)
*  **Unclassified:** Verified for automated senders with no clear topic or messages filed under "Other" by Outlook. Sources: [tests/test_classifier.py:28-31](tests/test_classifier.py#L28-L31), [mailmaster/classifier.py:68-69](mailmaster/classifier.py#L68-L69)
*  **Mailing List:** Verified via `list-unsubscribe` or `list-id` headers. Sources: [tests/test_classifier.py:24-24](tests/test_classifier.py#L24), [mailmaster/classifier.py:64-65](mailmaster/classifier.py#L64-L65)

## Conclusion
The testing infrastructure of MailMaster provides a robust framework for verifying the application's ability to communicate with various email providers. By combining unit tests for classification, mocked protocol tests for IMAP, and secure API tests in demo mode, the project maintains a high standard of reliability for its core features: cleaning, sorting, and unsubscribing.
