---
title: "Local API Endpoints"
wiki_page_id: "page-api"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/imap_provider.py](mailmaster/imap_provider.py)
- [mailmaster/graph.py](mailmaster/graph.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/unsubscribe.py](mailmaster/unsubscribe.py)
- [tests/test_app_demo.py](tests/test_app_demo.py)
</details>

# Local API Endpoints

MailMaster runs a local Flask web server that provides a set of JSON API endpoints to manage email accounts, fetch messages, and perform mail actions like deleting or unsubscribing. This server typically runs on `http://localhost:3500`.

The API serves as the bridge between the frontend (a web view or standard browser) and the backend mail providers (Microsoft Graph and IMAP). It handles data normalization, local state management via a global `STORE`, and security through request guarding.

Sources: [mailmaster/app.py:11-25](mailmaster/app.py#L11-L25), [mailmaster/config.py:46](mailmaster/config.py#L46)

## Security and Request Guarding

The server includes a mandatory security layer to prevent Cross-Site Request Forgery (CSRF) and DNS rebinding attacks. 

1.  **Host Validation**: The server only answers requests where the `Host` header is `localhost` or `127.0.0.1`.
2.  **Header Requirement**: All state-changing requests (POST, PUT, PATCH, DELETE) must include a custom header `X-MailMaster: 1`.

Sources: [mailmaster/app.py:35-44](mailmaster/app.py#L35-L44), [tests/test_app_demo.py:87-94](tests/test_app_demo.py#L87-L94)

```mermaid
flowchart TD
    Req[Incoming Request] --> HostCheck{Is Host localhost?}
    HostCheck -- No --> Deny[403 Forbidden]
    HostCheck -- Yes --> MethodCheck{Is Method POST/PUT/DELETE?}
    MethodCheck -- No --> Allow[Process Request]
    MethodCheck -- Yes --> HeaderCheck{Header X-MailMaster == 1?}
    HeaderCheck -- No --> Deny
    HeaderCheck -- Yes --> Allow
```

The diagram shows the request validation logic implemented in the `guard_local_requests` function.
Sources: [mailmaster/app.py:35-44](mailmaster/app.py#L35-L44)

## Account Management Endpoints

These endpoints manage the connection and storage of email accounts.

### `GET /api/accounts`
Returns a list of configured accounts, available IMAP presets, and the current Microsoft configuration status.
Sources: [mailmaster/app.py:228-233](mailmaster/app.py#L228-L233), [mailmaster/static/app.js:106-117](mailmaster/static/app.js#L106-L117)

### `POST /api/accounts/imap`
Adds a new IMAP account. It performs a test login using the provided credentials before saving.
Sources: [mailmaster/app.py:236-263](mailmaster/app.py#L236-L263), [mailmaster/imap_provider.py:37-43](mailmaster/imap_provider.py#L37-L43)

### `DELETE /api/accounts/<acc_id>`
Removes an account from the local configuration. If it is a Microsoft account, it also cleans up the local authentication cache.
Sources: [mailmaster/app.py:284-291](mailmaster/app.py#L284-L291), [mailmaster/static/app.js:237-241](mailmaster/static/app.js#L237-L241)

### `POST /api/saved-password`
Attempts to find a saved password in the operating system's credential store (e.g., macOS Keychain or Windows Credential Manager) for a specific email address and host.
Sources: [mailmaster/app.py:266-276](mailmaster/app.py#L266-L276), [mailmaster/static/app.js:161-172](mailmaster/static/app.js#L161-L172)

## Mail and Summary Endpoints

MailMaster uses a local cache (`STORE`) to manage message metadata fetched from providers.

### `GET /api/summary`
Retrieves a categorized list of all messages across all accounts. If a `refresh=1` query parameter is provided, the server clears the `STORE` and fetches fresh data from all providers.

| Field | Type | Description |
| :--- | :--- | :--- |
| `categories` | Array | List of available categories (Priority, Junk, etc.) |
| `items` | Array | Normalized message objects |
| `errors` | Object | Map of account IDs to fetch error messages |
| `accounts` | Array | List of public account summaries |

Sources: [mailmaster/app.py:295-301](mailmaster/app.py#L295-L301), [mailmaster/static/app.js:244-263](mailmaster/static/app.js#L244-L263)

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant App as app.py
    participant Store as Local STORE
    participant Prov as Mail Providers
    
    UI->>App: GET /api/summary?refresh=1
    App->>Store: clear()
    par Fetching Accounts
        App->>Prov: IMAP FETCH
        App->>Prov: Graph GET messages
    end
    Prov-->>App: Raw Messages
    App->>App: classify(message)
    App->>Store: add_to_store()
    Store-->>App: Serialized Items
    App-->>UI: JSON Summary
```

The sequence diagram illustrates the parallel fetching and classification process during a mailbox refresh.
Sources: [mailmaster/app.py:77-106](mailmaster/app.py#L77-L106)

## Mail Action Endpoints

These endpoints perform operations on specific messages identified by a compound key (`accountId|nativeId`).

### `POST /api/delete`
Deletes one or more messages.
- If `permanent` is false, it moves messages to the "Deleted Mail" or "Trash" folder.
- If `permanent` is true, or if the message is already in the "Deleted Mail" folder, it is removed permanently.
Sources: [mailmaster/app.py:118-136](mailmaster/app.py#L118-L136), [mailmaster/imap_provider.py:169-195](mailmaster/imap_provider.py#L169-L195)

### `POST /api/unsubscribe`
Performs an unsubscription for a single message. The logic detects the best method from `List-Unsubscribe` headers.
- **One-click**: Performs a background POST request.
- **Email**: Sends a generated unsubscription email.
- **Link**: Returns a URL for the user to visit.

Sources: [mailmaster/app.py:326-335](mailmaster/app.py#L326-L335), [mailmaster/unsubscribe.py:53-76](mailmaster/unsubscribe.py#L53-L76)

### `POST /api/unsubscribe/bulk`
Accepts a list of message IDs. It groups them by sender and attempts unsubscription for each unique sender in parallel using a thread pool.
Sources: [mailmaster/app.py:338-354](mailmaster/app.py#L338-L354)

## System and Configuration Endpoints

### `GET /api/ping`
Returns the application name and version. Used by the desktop wrapper to verify the server is healthy.
Sources: [mailmaster/app.py:155-157](mailmaster/app.py#L155-L157), [mailmaster/desktop.py:84-90](mailmaster/desktop.py#L84-L90)

### `POST /api/open-url`
Opens a URL in the user's default system browser. This is necessary because the desktop app's native window is restricted to the local UI.
Sources: [mailmaster/app.py:160-167](mailmaster/app.py#L160-L167), [mailmaster/static/app.js:31-38](mailmaster/static/app.js#L31-L38)

### `GET | POST /api/settings`
Manages user preferences for the number of emails to load per folder (Inbox, Junk, Deleted).
Sources: [mailmaster/app.py:279-281](mailmaster/app.py#L279-L281), [mailmaster/static/app.js:207-219](mailmaster/static/app.js#L207-L219)

## Microsoft OAuth Flow

Microsoft sign-in is handled through a specific set of endpoints that interact with the system browser.

```mermaid
flowchart TD
    A[UI: Click Outlook] --> B[POST /api/ms-login/start]
    B --> C[webbrowser.open MS Auth URI]
    C --> D[User signs in in Browser]
    D --> E[Browser redirects to /auth/callback]
    E --> F[app.py: finish_login]
    F --> G[app.py: upsert account]
    G --> H[UI Polls /api/accounts]
    H --> I[UI Detects new Account]
```

The flow describes how the local API coordinates with the external Microsoft identity provider.
Sources: [mailmaster/app.py:182-224](mailmaster/app.py#L182-L224), [mailmaster/static/app.js:189-204](mailmaster/static/app.js#L189-L204)

The Local API Endpoints provide a robust interface for the MailMaster UI to perform complex mail operations while maintaining a secure, local-only execution environment. This architecture ensures that sensitive credentials and mail data remain on the user's machine.
