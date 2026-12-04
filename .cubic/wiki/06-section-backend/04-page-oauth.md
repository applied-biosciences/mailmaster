---
title: "OAuth2 Authentication Flow"
wiki_page_id: "page-oauth"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/auth.py](mailmaster/auth.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/ms_provider.py](mailmaster/ms_provider.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/graph.py](mailmaster/graph.py)
</details>

# OAuth2 Authentication Flow

The OAuth2 Authentication Flow in MailMaster enables users to securely connect Microsoft-based email accounts, including Outlook.com, Hotmail, and Microsoft 365. The system uses the Microsoft Authentication Library (MSAL) to implement an authorization code flow, ensuring that user credentials never pass through the application directly. Instead, MailMaster obtains an access token to interact with the Microsoft Graph API on the user's behalf.

This flow is specifically utilized for `microsoft` account types. It supports multiple accounts by caching tokens locally in a encrypted or protected format on the user's machine. The authentication process is initiated within the MailMaster desktop interface and completed in the user's default web browser to leverage existing active Microsoft sessions.

## Architecture and Components

The authentication system consists of a backend handler, a frontend interface, and a local storage mechanism for token persistence.

### Key Components

| Component | Responsibility |
| :--- | :--- |
| `auth.py` | Manages MSAL applications, initiates flows, and handles token acquisition/refreshing. |
| `app.py` | Exposes API endpoints for starting logins and handles the OAuth2 redirect callback. |
| `config.py` | Stores OAuth2 credentials, including `CLIENT_ID`, `AUTHORITY`, and `SCOPES`. |
| `ms_provider.py` | Uses acquired tokens to fetch and manage mail via the Graph API. |
| `token_cache.json` | Stores serialized MSAL tokens locally in the user's data directory. |

Sources: [mailmaster/auth.py:1-5](mailmaster/auth.py#L1-L5), [mailmaster/config.py:46-60](mailmaster/config.py#L46-L60), [mailmaster/app.py:149-160](mailmaster/app.py#L149-L160)

## Authorization Code Flow

MailMaster implements the OAuth2 authorization code flow. This flow begins with a user request in the application, redirects to Microsoft's identity provider, and returns to a local callback endpoint to exchange an authorization code for an access token.

### Sequence of Authentication

The following diagram illustrates the interaction between the User Interface, the local Flask server, and the Microsoft Identity Platform.

```mermaid
sequenceDiagram
    participant User as "User Interface"
    participant App as "MailMaster Backend"
    participant Browser as "System Browser"
    participant MS as "Microsoft Identity"

    User->>App: POST /api/ms-login/start
    App->>App: Generate Auth Code Flow
    App-->>User: Return Auth URI
    App->>Browser: Open Microsoft Login URL
    Browser->>MS: Authorize Request
    Note over Browser, MS: User Signs In & Consents
    MS-->>Browser: Redirect to /auth/callback?code=...
    Browser->>App: GET /auth/callback
    App->>MS: Exchange Code for Token
    MS-->>App: Access & Refresh Tokens
    App->>App: Save to token_cache.json
    App-->>Browser: Show Success Page
```

Sources: [mailmaster/auth.py:27-46](mailmaster/auth.py#L27-L46), [mailmaster/app.py:166-180](mailmaster/app.py#L166-L180), [mailmaster/static/app.js:160-180](mailmaster/static/app.js#L160-L180)

### Flow Initialization
When a user clicks "Outlook", the frontend calls `/api/ms-login/start`. The backend uses `auth.start_login()` to initialize the MSAL `PublicClientApplication` and create an authorization code flow with the required scopes: `User.Read`, `Mail.ReadWrite`, and `Mail.Send`.
Sources: [mailmaster/auth.py:27-29](mailmaster/auth.py#L27-L29), [mailmaster/config.py:58-60](mailmaster/config.py#L58-L60), [mailmaster/app.py:172-175](mailmaster/app.py#L172-L175)

### Callback Handling
The Microsoft Identity Platform redirects the browser to `http://localhost:3500/auth/callback`. The backend retrieves the flow state from the `FLOWS` dictionary, validates the request, and calls `app.acquire_token_by_auth_code_flow()`. Upon success, it extracts user claims (name and email) and stores the account details in `accounts.json`.
Sources: [mailmaster/auth.py:32-46](mailmaster/auth.py#L32-L46), [mailmaster/app.py:205-217](mailmaster/app.py#L205-L217)

## Token Management and Persistence

MailMaster persists authentication states to avoid repeated login prompts. It uses a serializable token cache provided by MSAL.

### Token Caching Logic
The application loads the cache from `token_cache.json` during any operation requiring a token. If the internal state of the cache changes (e.g., a token is refreshed), the system serializes and writes the updated cache back to the file.
Sources: [mailmaster/auth.py:9-20](mailmaster/auth.py#L9-L20)

### Silent Token Acquisition
For routine mail operations, the system attempts to acquire tokens silently. If the access token is expired but a refresh token exists, MSAL handles the background refresh automatically.

```mermaid
flowchart TD
    Start[Request Mail Action] --> CheckCache{Check Token Cache}
    CheckCache -- Not Found --> Error[Raise NeedsSignIn]
    CheckCache -- Found --> Silent[app.acquire_token_silent]
    Silent -- Success --> Return[Return Access Token]
    Silent -- Expired/Failed --> Error
```

Sources: [mailmaster/auth.py:53-64](mailmaster/auth.py#L53-L64), [mailmaster/ms_provider.py:11-15](mailmaster/ms_provider.py#L11-L15)

## Configuration and Permissions

The authentication flow is governed by specific environment variables and Microsoft Graph permissions.

| Parameter | Source | Description |
| :--- | :--- | :--- |
| `CLIENT_ID` | `config.py` | The Application (client) ID registered in Azure Entra. |
| `AUTHORITY` | `config.py` | The identity endpoint (defaults to `common` for multi-tenant). |
| `REDIRECT_URI` | `config.py` | `http://localhost:3500/auth/callback`. |
| `SCOPES` | `config.py` | `User.Read`, `Mail.ReadWrite`, `Mail.Send`. |

Sources: [mailmaster/config.py:46-60](mailmaster/config.py#L46-L60)

### App Registration Requirements
For the flow to function, the Microsoft App Registration must:
1. Set the platform type to **Mobile and desktop applications**.
2. Set **Allow public client flows** to **Yes** (required for `PublicClientApplication`).
3. Configure the redirect URI to match the local port (default 3500).
Sources: [README.md:126-135](README.md#L126-L135), [mailmaster/auth.py:25](mailmaster/auth.py#L25)

## Account Removal
When a user removes a Microsoft account, MailMaster purges the specific account associated with the `home_account_id` from the MSAL cache and saves the updated cache to disk. This invalidates future silent acquisition attempts for that account.
Sources: [mailmaster/auth.py:67-75](mailmaster/auth.py#L67-L75), [mailmaster/app.py:270-276](mailmaster/app.py#L270-L276)

The OAuth2 flow ensures that MailMaster maintains a high level of security by utilizing industry-standard protocols for Microsoft account integration, providing a seamless multi-account experience for the user.
