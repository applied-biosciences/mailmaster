---
title: "Demo Data Generation"
wiki_page_id: "page-demo-data"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/demo_data.py](mailmaster/demo_data.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/config.py](mailmaster/config.py)
- [tests/test_app_demo.py](tests/test_app_demo.py)
- [mailmaster/templates/index.html](mailmaster/templates/index.html)
- [tests/conftest.py](tests/conftest.py)
</details>

# Demo Data Generation

Demo Data Generation provides a simulated environment for users to explore MailMaster features without connecting real email accounts. It generates sample accounts and emails, mimics mailbox behaviors such as deletion, and provides a sandbox for testing API interactions and UI components.

The system activates when the `DEMO_MODE` environment variable is set to `1`. In this mode, the application bypasses standard IMAP and Microsoft Graph providers, instead retrieving data from static definitions and maintaining an in-memory state for the duration of the session.

Sources: [mailmaster/config.py:46](mailmaster/config.py#L46), [mailmaster/app.py:15-18](mailmaster/app.py#L15-L18), [README.md:144](README.md#L144)

## Architecture and Configuration

The demo system integrates directly into the Flask application through conditional imports and logic branches. When `config.DEMO_MODE` is true, the app uses `demo_data.py` as its primary data source.

### Activation Logic
The application checks the `DEMO_MODE` flag at startup. This flag impacts account loading, message fetching, and deletion operations.

```mermaid
flowchart TD
    Start[App Startup] --> CheckDemo{DEMO_MODE == 1?}
    CheckDemo -- Yes --> UseDemo[Import demo_data.py]
    CheckDemo -- No --> UseReal[Import auth.py / ms_provider.py]
    UseDemo --> FetchAcc[Load static ACCOUNTS list]
    UseReal --> FetchReal[Load accounts.json / Providers]
```

The diagram shows the conditional path the application takes based on the `DEMO_MODE` configuration.
Sources: [mailmaster/app.py:15-20](mailmaster/app.py#L15-L20), [mailmaster/config.py:46](mailmaster/config.py#L46)

### Configuration Variables
The following variables in `mailmaster/config.py` control the demo environment and associated data limits:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `DEMO_MODE` | `False` | Enables simulated data and disables real account addition. |
| `MAX_MESSAGES` | `300` | Maximum inbox emails to load per account. |
| `MAX_JUNK` | `100` | Maximum junk emails to load per account. |
| `MAX_DELETED` | `100` | Maximum deleted emails to load per account. |

Sources: [mailmaster/config.py:43-46](mailmaster/config.py#L43-L46)

## Simulated Data Structures

The system defines three core entities: Accounts, Headers, and Messages. These are stored as static dictionaries and lists within `mailmaster/demo_data.py`.

### Sample Accounts
The `ACCOUNTS` list defines three distinct providers to showcase interface variety:
*  **Outlook**: A Microsoft-type account.
*  **Gmail**: An IMAP-type account.
*  **Work IMAP**: A generic IMAP account.

Sources: [mailmaster/demo_data.py:4-8](mailmaster/demo_data.py#L4-L8)

### Message Schema
Sample messages are stored in the `_RAW` dictionary, keyed by account ID. Each entry is a tuple containing metadata and content.

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | String | Unique identifier (e.g., `folder:index`). |
| `folder` | String | Initial folder placement (`inbox`, `junk`, `deleted`). |
| `fromName` | String | Display name of the sender. |
| `fromAddress`| String | Email address of the sender. |
| `subject` | String | Subject line of the email. |
| `preview` | String | Short snippet of the email body. |
| `headers` | Dict | Specific headers like `list-unsubscribe`. |

Sources: [mailmaster/demo_data.py:14-41](mailmaster/demo_data.py#L14-L41), [mailmaster/demo_data.py:49-55](mailmaster/demo_data.py#L49-L55)

## State Management and Operations

While the initial data is static, the system maintains a mutable state in `_STATE` to simulate a "live" mailbox during execution.

### Data Flow for Message Retrieval
When `messages(acc_id, folder)` is called, the system either retrieves the existing state for that account or seeds it if it is the first request.

```mermaid
sequenceDiagram
    participant App as app.py
    participant Demo as demo_data.py
    participant State as _STATE (In-Memory)
    
    App->>Demo: messages(acc_id)
    Demo->>State: Check for acc_id
    alt Not Seeded
        State-->>Demo: Empty
        Demo->>Demo: _seed(acc_id)
        Demo->>State: Store generated messages
    else Seeded
        State-->>Demo: Return message list
    end
    Demo-->>App: Return filtered list
```

The sequence diagram illustrates how demo data is seeded and retrieved from memory.
Sources: [mailmaster/demo_data.py:59-62](mailmaster/demo_data.py#L59-L62)

### Simulated Deletion
The `delete` function mimics the behavior of a real IMAP or Microsoft Graph server. If an email is moved to the "Deleted Mail" folder, it is assigned a new ID (using a global `_COUNTER`) to simulate server-side movement.

*  **Move to Trash**: Updates the message folder to `deleted` and assigns a new ID formatted as `deleted:COUNTER`.
*  **Permanent Deletion**: Removes the message entirely from the `_STATE` list if it is already in the `deleted` folder or if the `permanent` flag is true.

Sources: [mailmaster/demo_data.py:65-79](mailmaster/demo_data.py#L65-L79), [tests/test_app_demo.py:33-40](tests/test_app_demo.py#L33-L40)

## Usage in Testing and UI

The demo system is heavily utilized for end-to-end API testing and UI previews.

### API Testing
The `tests/test_app_demo.py` file uses the demo mode to verify application logic without network dependencies. Key tests include:
*  `test_summary`: Ensures all 3 sample accounts and their categories (including `Unclassified`) load correctly.
*  `test_delete_goes_to_deleted_mail_then_forever`: Validates the two-step deletion process.
*  `test_bulk_unsubscribe`: Verifies that `list-unsubscribe` headers in demo data trigger correct statuses like `done` or `open_link`.

Sources: [tests/test_app_demo.py:27-31](tests/test_app_demo.py#L27-L31), [tests/test_app_demo.py:43-49](tests/test_app_demo.py#L43-L49)

### UI Indicators
The frontend identifies demo mode via a "Demo mode" pill in the header. Additionally, certain actions like "Add Account" are disabled in the UI when `demo` is true to prevent users from attempting real connections in a sandbox environment.

Sources: [mailmaster/templates/index.html:20](mailmaster/templates/index.html#L20), [mailmaster/static/app.js:140-141](mailmaster/static/app.js#L140-L141), [mailmaster/static/app.js:283-284](mailmaster/static/app.js#L283-L284)

## Summary
Demo Data Generation allows MailMaster to function as a standalone showcase. It provides a static yet reactive environment by combining predefined message templates in `demo_data.py` with in-memory state tracking. This system ensures that core features—sorting, bulk deletion, and unsubscription—can be developed, tested, and demonstrated reliably without requiring live credentials.
