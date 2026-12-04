---
title: "Microsoft Graph Provider"
wiki_page_id: "page-ms-graph"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/ms_provider.py](mailmaster/ms_provider.py)
- [mailmaster/graph.py](mailmaster/graph.py)
- [mailmaster/auth.py](mailmaster/auth.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/build_info.py](mailmaster/build_info.py)
- [scripts/write_build_info.py](scripts/write_build_info.py)

</details>

# Microsoft Graph Provider

The Microsoft Graph Provider integrates Outlook, Hotmail, and Microsoft 365 accounts into the MailMaster application. It manages authentication, message retrieval, and mail operations using the Microsoft Graph API.

This provider handles the translation between Microsoft's native data structures and MailMaster's internal normalized format. It relies on a local token cache for persistent authentication and supports delegated permissions for reading, sending, and managing mail. Sources: [mailmaster/ms_provider.py:1-4](mailmaster/ms_provider.py#L1-L4), [mailmaster/config.py:72-74](mailmaster/config.py#L72-L74)

## Authentication and Authorization

MailMaster uses the Microsoft Authentication Library (MSAL) to handle OAuth2 flows. The application primarily operates as a public client (desktop application) using a Client ID, though it supports confidential client configurations if a secret is provided. Sources: [mailmaster/auth.py:22-29](mailmaster/auth.py#L22-L29), [mailmaster/config.py:46-48](mailmaster/config.py#L46-L48)

### Authentication Flow
The following sequence diagram illustrates how a user connects a Microsoft account:

```mermaid
sequenceDiagram
    participant User as "User Interface"
    participant App as "MailMaster Server"
    participant MSAL as "MSAL Library"
    participant Graph as "Microsoft Graph"

    User->>App: POST /api/ms-login/start
    App->>MSAL: initiate_auth_code_flow()
    MSAL-->>App: Auth URI & Flow Data
    App-->>User: Open Auth URI in Browser
    Note over User, Graph: User signs in via Microsoft Identity
    Graph-->>App: Redirect with Auth Code
    App->>MSAL: acquire_token_by_auth_code_flow()
    MSAL->>Graph: Request Tokens
    Graph-->>MSAL: Access & Refresh Tokens
    MSAL-->>App: Token Result
    App->>App: Save home_account_id to accounts.json
```

Sources: [mailmaster/app.py:157-190](mailmaster/app.py#L157-L190), [mailmaster/auth.py:32-48](mailmaster/auth.py#L32-L48)

### Token Management
Access tokens are retrieved silently from a local cache file (`token_cache.json`) whenever an operation is performed. If a token is expired and cannot be refreshed, the system raises a `NeedsSignIn` exception. Sources: [mailmaster/auth.py:55-66](mailmaster/auth.py#L55-L66), [mailmaster/ms_provider.py:13-17](mailmaster/ms_provider.py#L13-L17)

## Graph API Wrapper

The `graph.py` module provides a thin abstraction layer over the Microsoft Graph v1.0 REST API. It implements retry logic for transient errors (HTTP 500+) and rate-limiting (HTTP 429). Sources: [mailmaster/graph.py:5-24](mailmaster/graph.py#L5-L24)

### Supported Folders and Endpoints
The provider interacts with specific well-known folder names in the Microsoft ecosystem:

| MailMaster Folder | Graph Folder ID | Endpoint Purpose |
| :--- | :--- | :--- |
| Inbox | `inbox` | Primary mail retrieval |
| Junk | `junkemail` | Spam/Junk mail retrieval |
| Deleted | `deleteditems` | Trash retrieval and permanent deletion |

Sources: [mailmaster/ms_provider.py:46-48](mailmaster/ms_provider.py#L46-L48), [mailmaster/graph.py:32-34](mailmaster/graph.py#L32-L34)

### Batch Operations
Deletions are optimized by grouping requests into JSON batches of up to 20 messages. This reduces network overhead when performing bulk actions. Sources: [mailmaster/graph.py:46-63](mailmaster/graph.py#L46-L63)

## Message Normalization

The provider converts Microsoft Graph Message objects into a common dictionary format used by the MailMaster UI and classifier.

```python
def _normalize(m, folder):
    sender = (m.get("from") or {}).get("emailAddress") or {}
    return {
        "id": m["id"], "folder": folder,
        "subject": m.get("subject") or "",
        "fromName": sender.get("name") or sender.get("address") or "",
        "fromAddress": (sender.get("address") or "").lower(),
        "received": m.get("receivedDateTime"),
        "preview": (m.get("bodyPreview") or "")[:300],
        "isRead": m.get("isRead", True),
        "headers": {h["name"].lower(): h["value"] for h in (m.get("internetMessageHeaders") or [])},
        "webLink": m.get("webLink"),
    }
```

Sources: [mailmaster/ms_provider.py:20-37](mailmaster/ms_provider.py#L20-L37)

## Data Flow: Message Retrieval

When the application refreshes mail, the provider fetches messages from three distinct folders simultaneously, subject to per-folder limits configured in the application settings.

```mermaid
flowchart TD
    A[Start Fetch] --> B{Get Token}
    B -->|Expired| C[Raise NeedsSignIn]
    B -->|Valid| D[Parallel Requests]
    D --> E[GET /me/mailFolders/inbox/messages]
    D --> F[GET /me/mailFolders/junkemail/messages]
    D --> G[GET /me/mailFolders/deleteditems/messages]
    E --> H[Normalize]
    F --> H
    G --> H
    H --> I[Return Combined List]
```

Sources: [mailmaster/ms_provider.py:44-49](mailmaster/ms_provider.py#L44-L49), [mailmaster/graph.py:32-43](mailmaster/graph.py#L32-L43)

## Configuration and Build Info

The Microsoft Client ID is a public identifier required for the OAuth flow. It can be provided in three ways:
1.  **Built-in:** Hardcoded in `mailmaster/build_info.py`.
2.  **Environment Variable:** Defined as `CLIENT_ID` in a `.env` file or the system environment.
3.  **Build Script:** Injected during CI/CD using `scripts/write_build_info.py`.

Sources: [mailmaster/config.py:46-48](mailmaster/config.py#L46-L48), [mailmaster/build_info.py:1-5](mailmaster/build_info.py#L1-L5), [scripts/write_build_info.py:1-20](scripts/write_build_info.py#L1-L20)

### Required API Permissions
The provider requires the following delegated scopes:
*  `User.Read`: To retrieve the user's profile and email address.
*  `Mail.ReadWrite`: To fetch, move, and delete messages.
*  `Mail.Send`: To send unsubscribe emails.

Sources: [mailmaster/config.py:72-74](mailmaster/config.py#L72-L74), [mailmaster/graph.py:66-72](mailmaster/graph.py#L66-L72)

## Summary

The Microsoft Graph Provider serves as the bridge between MailMaster and the Microsoft 365 ecosystem. By encapsulating MSAL authentication, implementing Graph API best practices like batching and retries, and normalizing complex email metadata, it enables a consistent user experience across different email providers. All operations are local to the user's machine, with tokens cached securely in the application data directory.
