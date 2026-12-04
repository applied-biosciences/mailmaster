---
title: "Testing Unsubscribe Flow"
wiki_page_id: "page-test-unsubscribe"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/test_unsubscribe.py](tests/test_unsubscribe.py)
- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [tests/test_app_demo.py](tests/test_app_demo.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/demo_data.py](mailmaster/demo_data.py)
</details>

# Testing Unsubscribe Flow

Testing the unsubscribe flow ensures that MailMaster correctly identifies, categorizes, and executes unsubscribe requests across various email protocols and providers. The system validates standard headers, handles multiple unsubscribe methods (one-click, email, and web links), and manages associated data cleanup, such as bulk deletion of existing emails from the same sender.

This testing framework covers the backend logic for parsing RFC 2369 and RFC 8058 headers, the API endpoints for individual and bulk actions, and the frontend interaction logic that provides user feedback during the process.

## Unsubscribe Logic and Header Parsing

The core logic resides in `mailmaster/unsubscribe.py`, which parses `List-Unsubscribe` and `List-Unsubscribe-Post` headers. Tests verify that the system accurately extracts URLs and mailto addresses to determine the appropriate unsubscribe method.

### Unsubscribe Methods
The system identifies three distinct methods based on available headers:
1.  **One-Click**: Triggered if `List-Unsubscribe-Post` contains `List-Unsubscribe=One-Click` and a valid HTTPS URL is present.
2.  **Email**: Triggered if a `mailto:` link is present in the `List-Unsubscribe` header.
3.  **Link**: Fallback method that provides an HTTP/HTTPS URL for the user to visit manually.

Sources: [mailmaster/unsubscribe.py:7-27](mailmaster/unsubscribe.py#L7-L27), [tests/test_unsubscribe.py:4-16](tests/test_unsubscribe.py#L4-L16)

### Security Validation
Tests ensure that the system blocks requests to private or local network addresses to prevent Server-Side Request Forgery (SSRF) when processing untrusted email headers.

```mermaid
flowchart TD
    Start[Check Host] --> Parse[Parse URL Hostname]
    Parse --> Lookup[Get Address Info]
    Lookup --> CheckIP{Is Private/Loopback?}
    CheckIP -- Yes --> Block[Return False]
    CheckIP -- No --> Allow[Return True]
```

Sources: [mailmaster/unsubscribe.py:31-45](mailmaster/unsubscribe.py#L31-L45), [tests/test_unsubscribe.py:19-22](tests/test_unsubscribe.py#L19-L22)

## API Endpoints and Integration Testing

The Flask application exposes endpoints for individual and bulk unsubscribe actions. Integration tests in `tests/test_app_demo.py` use a demo mode to simulate these actions without making external network requests.

### Endpoint Specifications

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/api/unsubscribe` | POST | Unsubscribes from a single sender and optionally deletes their emails. |
| `/api/unsubscribe/bulk` | POST | Processes multiple unsubscribe requests in parallel using a `ThreadPoolExecutor`. |

Sources: [mailmaster/app.py:279-317](mailmaster/app.py#L279-L317)

### Bulk Unsubscribe Flow
The bulk unsubscribe flow identifies unique senders from a list of message IDs. It executes the unsubscribe action once per sender to avoid redundant requests.

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant API as App Server
    participant Worker as ThreadPool
    participant Provider as Email Provider

    UI->>API: POST /api/unsubscribe/bulk {ids, deleteAll}
    API->>API: Group IDs by Sender
    Note over API, Worker: Parallel Execution (max 5 workers)
    API->>Worker: map(unsubscribe_one, unique_senders)
    Worker->>Provider: Perform (POST or Send Mail)
    Provider-->>Worker: Status Result
    Worker-->>API: Results List
    alt deleteAll is True
        API->>API: delete_from_senders(ok_senders)
    end
    API-->>UI: JSON {results, deleted, errors}
```

Sources: [mailmaster/app.py:301-317](mailmaster/app.py#L301-L317), [tests/test_app_demo.py:41-47](tests/test_app_demo.py#L41-L47)

## Frontend Interaction and Feedback

The frontend (`mailmaster/static/app.js`) manages the user's confirmation and displays results for both single and bulk unsubscribe operations.

### User Interaction Steps
1.  **Selection**: You select one or more emails in the list view.
2.  **Trigger**: You click the "Unsubscribe" button in the row or the toolbar.
3.  **Confirmation**: A modal appears showing the method (one-click, email, or link) and an option to delete all previous emails from that sender.
4.  **Execution**: The frontend calls the corresponding API endpoint.
5.  **Result**: 
  *  For single unsubscribes, a toast notification appears.
  *  For bulk unsubscribes, a results modal lists the status for every sender.

Sources: [mailmaster/static/app.js:411-468](mailmaster/static/app.js#L411-L468), [mailmaster/templates/index.html:43-52](mailmaster/templates/index.html#L43-L52)

### Demo Mode Behavior
In demo mode, the system simulates the unsubscribe action without performing real network requests.
*  **One-Click/Email**: Returns a "done" status with a demo-specific message.
*  **Link**: Returns "open_link" and specifies that it would open the sender's page.

Sources: [mailmaster/app.py:269-276](mailmaster/app.py#L269-L276), [mailmaster/demo_data.py:10-12](mailmaster/demo_data.py#L10-L12)

## Summary of Test Coverage

Testing ensures the robustness of the unsubscribe system by verifying:
*  **Header Parsing**: Correct identification of RFC-compliant headers.
*  **Method Prioritization**: Preference for one-click and email methods over manual links.
*  **Network Security**: Prevention of internal network access via malicious headers.
*  **Parallelism**: Reliable performance during bulk operations using thread pools.
*  **Data Consistency**: Accurate cleanup of messages when the `deleteAll` flag is set.

Sources: [tests/test_unsubscribe.py:1-32](tests/test_unsubscribe.py#L1-L32), [tests/test_app_demo.py:41-47](tests/test_app_demo.py#L41-L47)
