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
- [README.md](README.md)
</details>

# OAuth2 Authentication Flow

The OAuth2 authentication flow in MailMaster provides access to Microsoft-hosted email accounts, including Outlook.com, Hotmail, and Microsoft 365. It uses the Microsoft Authentication Library (MSAL) to implement the Authorization Code Flow. This flow allows users to sign in via their standard web browser, ensuring that MailMaster never handles their primary credentials directly.

The system acts as a Public Client application. It initiates authentication requests, captures authorization codes through a local callback listener, and exchanges these codes for access and refresh tokens. These tokens are stored locally on the user's machine in an encrypted or protected cache file.

Sources: [mailmaster/auth.py:1-5](mailmaster/auth.py#L1-L5), [mailmaster/config.py:53-56](mailmaster/config.py#L53-L56), [README.md:143-154](README.md#L143-L154)

## Authentication Components

The authentication architecture consists of a frontend interface, a local Flask backend, and the Microsoft Identity Platform.

### Frontend Integration
The user triggers the flow by clicking the "Outlook" button in the Accounts modal. The frontend calls the `/api/ms-login/start` endpoint and then enters a polling state, checking the `/api/accounts` endpoint every 2 seconds to detect when a new account is successfully added.

Sources: [mailmaster/static/app.js:145-163](mailmaster/static/app.js#L145-L163), [mailmaster/app.py:157-165](mailmaster/app.py#L157-L165)

### Backend Logic
The backend uses `auth.py` to interface with MSAL. It manages the lifecycle of the "flow" object, which contains the state and the authorization URI sent to the user's browser.

Sources: [mailmaster/auth.py:27-51](mailmaster/auth.py#L27-L51), [mailmaster/app.py:148-154](mailmaster/app.py#L148-L154)

### Configuration Parameters
The following table describes the essential configuration variables used for the Microsoft OAuth2 flow:

| Variable | Source | Description |
| :--- | :--- | :--- |
| `CLIENT_ID` | `config.py` | The Application (client) ID from Microsoft Entra. |
| `AUTHORITY` | `config.py` | Set to `https://login.microsoftonline.com/common` for multi-tenant and personal accounts. |
| `REDIRECT_URI` | `config.py` | Usually `http://localhost:3500/auth/callback`. |
| `SCOPES` | `config.py` | Includes `User.Read`, `Mail.ReadWrite`, and `Mail.Send`. |
| `TOKEN_CACHE_FILE` | `config.py` | Path to `token_cache.json` in the user's data directory. |

Sources: [mailmaster/config.py:44-65](mailmaster/config.py#L44-L65)

## Authentication Sequence

The sequence diagram below illustrates the interaction between the User, the MailMaster Desktop App, the Local Server, and the Microsoft Identity Platform.

```mermaid
sequenceDiagram
    participant User as User Browser
    participant JS as Frontend (app.js)
    participant Srv as Local Server (app.py)
    participant MSAL as Auth Module (auth.py)
    participant MS as Microsoft Identity
    
    JS->>Srv: POST /api/ms-login/start
    Srv->>MSAL: start_login()
    MSAL-->>Srv: Auth URI & Flow State
    Srv-->>User: Open Browser to Auth URI
    JS->>Srv: Poll /api/accounts
    User->>MS: User Authentication & Consent
    MS-->>User: Redirect to /auth/callback?code=...
    User->>Srv: GET /auth/callback
    Srv->>MSAL: finish_login(flow, query_args)
    MSAL->>MS: Exchange Code for Token
    MS-->>MSAL: Access & Refresh Tokens
    MSAL->>MSAL: Save to token_cache.json
    Srv-->>User: Success HTML Page
    Srv->>Srv: Update accounts.json
    JS->>Srv: Poll /api/accounts (Detects new account)
    JS->>JS: Refresh UI
```

The flow ensures that sign-in happens in the user's normal browser, allowing reuse of existing Microsoft sessions.
Sources: [mailmaster/app.py:148-189](mailmaster/app.py#L148-L189), [mailmaster/static/app.js:145-163](mailmaster/static/app.js#L145-L163), [mailmaster/auth.py:34-45](mailmaster/auth.py#L34-L45)

## Token Management and Persistence

MailMaster persists tokens locally to enable "silent" authentication during subsequent application launches.

### Token Caching
Tokens are managed by `msal.SerializableTokenCache`. The application reads the cache from `token_cache.json` before any token operation and writes it back if the state changes.
*  **Loading**: `_load_cache()` checks for the file and deserializes content.
*  **Saving**: `_save_cache()` serializes and writes to disk if `has_state_changed` is true.

Sources: [mailmaster/auth.py:8-21](mailmaster/auth.py#L8-L21)

### Silent Token Acquisition
When the `ms_provider.py` module needs to fetch mail, it calls `auth.get_token(home_account_id)`. This function attempts to acquire a token silently from the cache. If the access token is expired but a refresh token is available, MSAL automatically refreshes it.

```python
def get_token(home_account_id):
    if not os.path.exists(config.TOKEN_CACHE_FILE):
        return None
    cache = _load_cache()
    app = _app(cache)
    acc = _find(app, home_account_id)
    if not acc:
        return None
    result = app.acquire_token_silent(config.SCOPES, account=acc)
    _save_cache(cache)
    return result.get("access_token") if result else None
```

Sources: [mailmaster/auth.py:58-71](mailmaster/auth.py#L58-L71), [mailmaster/ms_provider.py:11-16](mailmaster/ms_provider.py#L11-L16)

## Security and Restrictions

The authentication system includes several security measures to protect user data:

1.  **Local Request Guarding**: The Flask server validates that the `Host` header is `localhost` or `127.0.0.1`. It also requires a custom header `X-MailMaster: 1` for all state-changing requests (POST/DELETE) to prevent CSRF attacks from malicious websites.
2.  **Public Client Flow**: The application uses a Public Client configuration (no client secret) for desktop builds. This avoids the risk of hardcoding secrets in the distributed binary.
3.  **No Server-Side Storage**: MailMaster connects directly to Microsoft. There is no intermediate MailMaster server that handles or stores tokens.
4.  **Flow Expiration**: Sign-in flows that are not completed within 15 minutes are purged from memory.

Sources: [mailmaster/app.py:38-46](mailmaster/app.py#L38-L46), [mailmaster/app.py:151-153](mailmaster/app.py#L151-L153), [mailmaster/config.py:45](mailmaster/config.py#L45), [README.md:18](README.md#L18)

## Summary

The OAuth2 flow integrates Microsoft's MSAL library with a local Flask backend and a web-based frontend. By leveraging the Authorization Code Flow and a local token cache, the system provides persistent, secure access to Microsoft email services without requiring users to share their passwords with the application. All sensitive authentication material remains stored on the user's local filesystem in the `token_cache.json` and `accounts.json` files.
