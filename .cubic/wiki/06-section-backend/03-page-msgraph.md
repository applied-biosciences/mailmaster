---
title: "Microsoft Graph Integration"
wiki_page_id: "page-msgraph"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/ms_provider.py](mailmaster/ms_provider.py)
- [mailmaster/graph.py](mailmaster/graph.py)
- [mailmaster/auth.py](mailmaster/auth.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/app.py](mailmaster/app.py)
- [scripts/write_build_info.py](scripts/write_build_info.py)
</details>

# Microsoft Graph Integration

Microsoft Graph Integration enables MailMaster to connect to Outlook.com, Hotmail, and Microsoft 365 accounts. It handles authentication via OAuth 2.0 and interacts with the Microsoft Graph API to synchronize emails, send messages, and manage deletions.

This system consists of a low-level API wrapper (`graph.py`), a specialized provider module (`ms_provider.py`), and an authentication handler (`auth.py`) that utilizes the Microsoft Authentication Library (MSAL).

## Authentication Flow

MailMaster uses a delegated permission model where users sign in through their web browser. The application supports both Public Client (desktop) and Confidential Client (with secret) configurations, though desktop builds typically use Public Client flows to avoid distributing secrets.

### Authentication Process
1. **Initiation**: The user triggers a login request via the UI.
2. **Authorization Code Flow**: The app starts a login flow and opens the Microsoft authorization URI in the system browser.
3. **Token Exchange**: After the user signs in, the browser redirects to a local callback (`/auth/callback`), where the authorization code is exchanged for an access token and a refresh token.
4. **Token Storage**: Tokens are cached locally in `token_cache.json` on the user's machine.

Sources: `[mailmaster/auth.py:27-51](mailmaster/auth.py#L27-L51)`, `[mailmaster/app.py:157-190](mailmaster/app.py#L157-L190)`, `[mailmaster/config.py:68-71](mailmaster/config.py#L68-L71)`

### Authentication Sequence
The following diagram illustrates the interaction between MailMaster, the User's Browser, and the Microsoft Identity Platform.

```mermaid
sequenceDiagram
    participant User as User
    participant App as MailMaster (Flask)
    participant Browser as Web Browser
    participant MS as Microsoft Identity
    
    User->>App: Click "Outlook"
    App->>App: Generate Auth Code Flow
    App->>Browser: Open MS Auth URL
    Browser->>MS: User Credentials & Consent
    MS-->>Browser: Redirect with Auth Code
    Browser->>App: GET /auth/callback?code=...
    App->>MS: Exchange Code for Tokens
    MS-->>App: Access & Refresh Tokens
    App->>App: Store Tokens in token_cache.json
    App-->>Browser: Show "Signed In" Success Page
```

Sources: `[mailmaster/auth.py:27-51](mailmaster/auth.py#L27-L51)`, `[mailmaster/app.py:157-200](mailmaster/app.py#L157-L200)`

## API Architecture

The integration follows a layered approach to separate raw HTTP requests from the project's internal data structures.

### Graph API Wrapper (`graph.py`)
This module provides a thin wrapper around the Microsoft Graph v1.0 API. It implements the `_request` function, which handles authentication headers, timeouts, and retry logic for transient errors (HTTP 429 and 500+).

| Function | Endpoint | Description |
| :--- | :--- | :--- |
| `get_me` | `/me` | Retrieves current user profile details. |
| `list_messages` | `/me/mailFolders/{f}/messages` | Fetches messages from specific folders with pagination support. |
| `delete_messages` | `/$batch` | Deletes messages in batches of 20 using JSON batching. |
| `send_mail` | `/me/sendMail` | Sends an email on behalf of the user. |

Sources: `[mailmaster/graph.py:7-72](mailmaster/graph.py#L7-L72)`

### Microsoft Provider (`ms_provider.py`)
This module acts as the bridge between the generic `app.py` and the `graph.py` wrapper. It normalizes Microsoft-specific message objects into the project's standard internal format.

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

Sources: `[mailmaster/ms_provider.py:18-35](mailmaster/ms_provider.py#L18-L35)`

## Data Synchronization

The application synchronizes three primary folders: `inbox`, `junkemail`, and `deleteditems`.

### Synchronization Logic
The `fetch` function in `ms_provider.py` aggregates messages from these folders up to the limits defined in the user settings. It converts native Graph API fields like `inferenceClassification` and `importance` into standardized application state.

```mermaid
graph TD
    subgraph GraphAPI[Microsoft Graph API]
        M1[Inbox Messages]
        M2[Junk Messages]
        M3[Deleted Messages]
    end
    
    subgraph MSProvider[ms_provider.py]
        F1[Fetch] --> N1[Normalize]
        N1 --> S1[Standardized Dict]
    end
    
    M1 --> F1
    M2 --> F1
    M3 --> F1
    S1 --> UI[MailMaster UI]
```

Sources: `[mailmaster/ms_provider.py:38-43](mailmaster/ms_provider.py#L38-L43)`, `[mailmaster/graph.py:36-47](mailmaster/graph.py#L36-L47)`

## Operations and Batching

To optimize performance and respect API limits, MailMaster utilizes Graph API features like batching and specific OData parameters.

*  **Pagination**: `list_messages` uses `@odata.nextLink` to iterate through large folders, requesting up to 200 items at a time.
*  **Batching**: Deletions are processed in chunks of 20. This reduces the number of HTTP requests by wrapping multiple instructions into a single `POST /$batch` call.
*  **Soft vs Hard Delete**:
  *  **Soft Delete**: A standard `DELETE` request moves the message to `Deleted Items`.
  *  **Hard Delete**: A `POST` to `/permanentDelete` removes the message forever.
*  **Throttling**: The system detects HTTP 429 (Too Many Requests) and sleeps for the duration specified in the `Retry-After` header.

Sources: `[mailmaster/graph.py:17-25, 40-47, 50-65](mailmaster/graph.py#L17-L25)`

## Configuration and Build Info

The integration requires a registered **Application (Client) ID** from the Microsoft Entra admin center.

*  **Client ID**: Configured via the `CLIENT_ID` environment variable or injected during the build process into `mailmaster/build_info.py`.
*  **Scopes**: The application requests `User.Read`, `Mail.ReadWrite`, and `Mail.Send` permissions.
*  **Redirect URI**: Defaults to `http://localhost:3500/auth/callback`.

Sources: `[mailmaster/config.py:53-56, 73](mailmaster/config.py#L53-L56)`, `[scripts/write_build_info.py:10-23](scripts/write_build_info.py#L10-L23)`

## Summary

The Microsoft Graph Integration provides a robust interface for Microsoft-based email accounts. By utilizing MSAL for secure token management and a normalized provider pattern, it allows MailMaster to treat Outlook/365 accounts consistently alongside standard IMAP providers. Key architectural features include automated retries for throttling, JSON batching for deletions, and a secure local token cache.
