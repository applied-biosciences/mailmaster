---
title: "API Endpoints"
wiki_page_id: "page-api-endpoints"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/graph.py](mailmaster/graph.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [tests/test_app_demo.py](tests/test_app_demo.py)
</details>

# API Endpoints

The MailMaster API provides a set of RESTful endpoints that allow the frontend to manage email accounts, fetch and categorize messages, and perform bulk actions like deletion and unsubscribing. These endpoints run on a local Flask server, typically at `http://localhost:3500`, ensuring that user data remains on the local machine.

The backend acts as a proxy between the user interface and various email providers, including Microsoft (via Microsoft Graph API) and standard IMAP providers like Gmail, iCloud, and Yahoo. The API strictly enforces local-only access and requires a specific header, `X-MailMaster: 1`, for all state-changing requests to prevent CSRF attacks from external browsers.

Sources: [mailmaster/app.py:17-48](mailmaster/app.py#L17-L48), [mailmaster/config.py:46](mailmaster/config.py#L46)

## Security and Authentication

The API implements a local security layer to protect the user's email data. The server only listens for requests addressed to `localhost` or `127.0.0.1`.

*  **CSRF Protection:** All `POST`, `PUT`, `PATCH`, and `DELETE` requests must include the header `X-MailMaster: 1`. If the header is missing, the server returns a `403 Forbidden` error.
*  **External Links:** Because the desktop app window cannot safely render external websites, the `/api/open-url` endpoint allows the app to open specific URLs in the user's default system browser.

Sources: [mailmaster/app.py:40-48](mailmaster/app.py#L40-L48), [mailmaster/app.py:133-142](mailmaster/app.py#L133-L142), [tests/test_app_demo.py:61-68](tests/test_app_demo.py#L61-L68)

### Request Validation Flow

The following diagram illustrates how the backend validates incoming requests before processing them.

```mermaid
flowchart TD
    A[Incoming Request] --> B{Host is Local?}
    B -- No --> C[403 Forbidden]
    B -- Yes --> D{Is Write Method?}
    D -- No --> E[Process Request]
    D -- Yes --> F{Header X-MailMaster=1?}
    F -- No --> C
    F -- Yes --> E
```

Sources: [mailmaster/app.py:40-48](mailmaster/app.py#L40-L48)

## Account Management

These endpoints handle the registration and removal of email accounts. MailMaster supports two primary account types: Microsoft (OAuth-based) and IMAP (Password-based).

### Account Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/accounts` | Lists all connected accounts and available IMAP presets. |
| `POST` | `/api/accounts/imap` | Adds a new IMAP account (Gmail, iCloud, Yahoo, etc.). |
| `POST` | `/api/ms-login/start` | Initiates the Microsoft OAuth flow in the default browser. |
| `POST` | `/api/saved-password` | Searches local Keychain/Credential Manager for stored passwords. |
| `DELETE` | `/api/accounts/<acc_id>` | Removes an account and its associated credentials. |

Sources: [mailmaster/app.py:228](mailmaster/app.py#L228), [mailmaster/app.py:236](mailmaster/app.py#L236), [mailmaster/app.py:269](mailmaster/app.py#L269), [mailmaster/app.py:293](mailmaster/app.py#L293), [mailmaster/static/app.js:77-85](mailmaster/static/app.js#L77-L85)

### Microsoft OAuth Flow

Microsoft sign-ins are handled via a browser-based redirect to ensure security and reuse existing browser sessions.

```mermaid
sequenceDiagram
    participant UI as "User Interface"
    participant API as "Local API Server"
    participant Browser as "System Browser"
    participant MS as "Microsoft Auth"
    
    UI->>API: POST /api/ms-login/start
    API-->>Browser: Open auth_uri
    Browser->>MS: User signs in
    MS-->>Browser: Redirect to localhost:3500/auth/callback
    Browser->>API: GET /auth/callback?code=...
    API->>UI: Update via polling /api/accounts
```

Sources: [mailmaster/app.py:161-224](mailmaster/app.py#L161-L224), [mailmaster/static/app.js:154-173](mailmaster/static/app.js#L154-L173)

## Email Operations

The core functionality of the API revolves around fetching, categorizing, and managing emails.

### Message Summary and Fetching

The `/api/summary` endpoint is the primary data source for the mail list. When called with `?refresh=1`, the backend initiates a multi-threaded fetch across all connected accounts.

*  **Categorization:** Each message is processed by `classifier.py` and assigned a category (e.g., Priority, Transactions, Promotions).
*  **Normalization:** Messages from different providers are converted into a standard format.
*  **Storage:** Fetched messages are temporarily cached in an in-memory `STORE` object keyed by a unique ID formatted as `accountId|nativeId`.

Sources: [mailmaster/app.py:307-313](mailmaster/app.py#L307-L313), [mailmaster/app.py:75-86](mailmaster/app.py#L75-L86), [mailmaster/classifier.py:7-9](mailmaster/classifier.py#L7-L9)

### Deletion and Trash Management

The `/api/delete` endpoint handles moving items to the trash or permanent deletion.

```mermaid
flowchart TD
    Start[POST /api/delete] --> Group[Group IDs by Account]
    Group --> Provider{Provider Type}
    Provider -- IMAP --> IMAP[Move to Trash/Expunge]
    Provider -- MS Graph --> Graph[Batch Delete Request]
    IMAP --> Refresh[Refresh Trash Folder]
    Graph --> Refresh
    Refresh --> Return[Return Deleted IDs]
```

Sources: [mailmaster/app.py:99-122](mailmaster/app.py#L99-L122), [mailmaster/imap_provider.py:166-200](mailmaster/imap_provider.py#L166-L200), [mailmaster/graph.py:53-71](mailmaster/graph.py#L53-L71)

## Unsubscribe Handling

MailMaster identifies unsubscribe options by parsing standard `List-Unsubscribe` and `List-Unsubscribe-Post` headers.

### Unsubscribe Logic

The `/api/unsubscribe` and `/api/unsubscribe/bulk` endpoints execute the following logic:
1.  **One-Click:** If `list-unsubscribe=one-click` is present, the server makes a background `POST` request.
2.  **Email:** If a `mailto:` link is present, the server sends an automated unsubscribe email from the user's account.
3.  **Link:** If only a web link is present, the API returns a status of `open_link` and the URL, which the UI opens in the browser.

Sources: [mailmaster/unsubscribe.py:8-23](mailmaster/unsubscribe.py#L8-L23), [mailmaster/unsubscribe.py:58-79](mailmaster/unsubscribe.py#L58-L79), [mailmaster/app.py:328-364](mailmaster/app.py#L328-L364)

### Endpoint Summary Table

| Field | Type | Description |
| :--- | :--- | :--- |
| `ids` | `Array<string>` | List of message keys to act upon. |
| `permanent` | `boolean` | If true, bypasses the Trash folder. |
| `deleteAll` | `boolean` | If true, deletes all messages from the same sender after unsubscribing. |

Sources: [mailmaster/app.py:322-326](mailmaster/app.py#L322-L326), [mailmaster/app.py:349-354](mailmaster/app.py#L349-L354)

## Application Configuration

The API behavior is modified by global settings and environment variables managed via the `/api/settings` endpoint.

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `max_inbox` | 300 | Maximum emails to fetch from the Inbox per account. |
| `max_junk` | 100 | Maximum emails to fetch from the Junk folder. |
| `max_deleted` | 100 | Maximum emails to fetch from the Deleted Mail folder. |
| `PORT` | 3500 | The local port the API server listens on. |

Sources: [mailmaster/config.py:56-62](mailmaster/config.py#L56-L62), [mailmaster/app.py:279-289](mailmaster/app.py#L279-L289)

The API Endpoints facilitate a unified interface for disparate email protocols, abstracting the complexities of IMAP and Microsoft Graph into a simplified, secure local service. By centralizing these operations, the system allows for cross-account features like bulk unsubscribing and consistent categorization.
