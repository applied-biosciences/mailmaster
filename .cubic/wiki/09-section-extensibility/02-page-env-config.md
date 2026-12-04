---
title: "Environment Variables Configuration"
wiki_page_id: "page-env-config"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/config.py](mailmaster/config.py)
- [README.md](README.md)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [tests/conftest.py](tests/conftest.py)
- [scripts/write_build_info.py](scripts/write_build_info.py)

</details>

# Environment Variables Configuration

Environment variables govern the behavior, network settings, and data storage locations of the MailMaster application. These variables allow developers and users to override default settings for local development, custom deployments, or troubleshooting scenarios.

MailMaster manages configurations through a hierarchy of precedence. It first checks active system environment variables, then looks for a `.env` file in the data folder, and finally checks for a `.env` file in the current working directory. If no overrides exist, the application uses hardcoded defaults.

Sources: [mailmaster/config.py:1-4](mailmaster/config.py#L1-L4), [README.md:144-146](README.md#L144-L146)

## Configuration Loading Logic

The application uses the `dotenv` library to load settings during startup. The initialization sequence ensures that specific user data configurations take precedence over repository-level defaults.

```mermaid
flowchart TD
    Start[Application Start] --> EnvVar[Check System Env Vars]
    EnvVar --> DataDir[Locate DATA_DIR]
    DataDir --> LoadDataEnv[Load DATA_DIR/.env]
    LoadDataEnv --> LoadLocalEnv[Load Current Dir .env]
    LoadLocalEnv --> ApplyDefaults[Apply Built-in Defaults]
    ApplyDefaults --> End[Config Initialization Complete]
```

The diagram shows the order of precedence for configuration loading, where system variables are highest priority.
Sources: [mailmaster/config.py:1-38](mailmaster/config.py#L1-L38)

## Core Application Settings

These variables define the basic operational environment of the Flask server and the data storage structure.

| Variable | Description | Default Value |
| :--- | :--- | :--- |
| `MAILMASTER_DATA` | Path to the directory where accounts, tokens, and logs are stored. | System dependent (e.g., `~/Library/Application Support/MailMaster` on macOS). |
| `PORT` | The local network port the web server listens on. | `3500` |
| `FLASK_SECRET` | Secret key used for signing session cookies and securing the Flask app. | Random 32-byte hex string. |
| `DEMO_MODE` | Enables sample accounts and simulated data for testing without network access. | `0` (False) |
| `MAILMASTER_BROWSER` | Forces the app to open in the system web browser instead of a native window. | `0` (False) |

Sources: [mailmaster/config.py:13-52](mailmaster/config.py#L13-L52), [README.md:126-128](README.md#L126-L128), [mailmaster/desktop.py:113-114](mailmaster/desktop.py#L113-L114), [tests/conftest.py:6-7](tests/conftest.py#L6-L7)

### Data Directory Resolution
If `MAILMASTER_DATA` is not explicitly set, the application resolves `DATA_DIR` based on the platform and execution context:
1.  **macOS**: `~/Library/Application Support/MailMaster`
2.  **Windows**: `%APPDATA%\MailMaster`
3.  **Linux**: `$XDG_CONFIG_HOME/mailmaster` or `~/.config/mailmaster`
4.  **Source/Development**: The parent directory of the `mailmaster` package.

Sources: [mailmaster/config.py:13-28](mailmaster/config.py#L13-L28), [README.md:104-106](README.md#L104-L106)

## Microsoft Authentication Settings

Microsoft/Outlook integration requires specific variables for OAuth 2.0 flows. While some values are embedded during the build process, they can be overridden for custom application registrations.

```mermaid
sequenceDiagram
    participant App as MailMaster
    participant Env as Environment/Config
    participant MS as Microsoft Entra
    App->>Env: Request CLIENT_ID
    Env-->>App: Return Variable or Built-in ID
    App->>MS: Initiate Login with Redirect URI
    Note right of MS: Redirects to localhost:PORT/auth/callback
```

The sequence shows how environment variables provide the identity for Microsoft OAuth flows.
Sources: [mailmaster/config.py:40-48](mailmaster/config.py#L40-L48), [scripts/write_build_info.py:12-23](scripts/write_build_info.py#L12-L23)

| Variable | Description |
| :--- | :--- |
| `CLIENT_ID` | The Microsoft Application (client) ID. Overrides the built-in ID in `build_info.py`. |
| `CLIENT_SECRET` | Optional client secret. Standard desktop builds use public client flows and leave this empty. |
| `AUTHORITY` | The Microsoft identity provider URL. Defaults to the "common" tenant. |
| `REDIRECT_URI` | The URI Microsoft redirects to after login. Defaults to `http://localhost:{PORT}/auth/callback`. |

Sources: [mailmaster/config.py:40-45](mailmaster/config.py#L40-L45), [README.md:144-150](README.md#L144-L150)

## Mail Synchronization Limits

These variables control the volume of data fetched from IMAP providers. Increasing these values may impact performance and memory usage.

*  **`MAX_MESSAGES`**: Defines the maximum number of inbox messages to load per account. Default: `300`.
*  **`MAX_JUNK`**: Defines the maximum number of messages to load from the Junk/Spam folder. Default: `100`.
*  **`MAX_DELETED`**: Defines the maximum number of messages to load from the Trash/Deleted Items folder. Default: `100`.

Users can also adjust these limits via the in-app **Settings** UI, which persists values to `settings.json`.

Sources: [mailmaster/config.py:46-48](mailmaster/config.py#L46-L48), [README.md:109-111](README.md#L109-L111), [mailmaster/app.py:53-58](mailmaster/app.py#L53-L58)

## Implementation Reference

The following code snippet from `mailmaster/config.py` illustrates how environment variables are retrieved and type-cast within the application.

```python
# mailmaster/config.py:40-52
CLIENT_ID = (os.getenv("CLIENT_ID") or _BUILT_IN_CLIENT_ID or "").strip()
CLIENT_SECRET = os.getenv("CLIENT_SECRET", "").strip()
AUTHORITY = os.getenv("AUTHORITY", "https://login.microsoftonline.com/common").strip()
PORT = int(os.getenv("PORT", "3500"))
REDIRECT_URI = os.getenv("REDIRECT_URI", f"http://localhost:{PORT}/auth/callback").strip()
FLASK_SECRET = os.getenv("FLASK_SECRET") or secrets.token_hex(32)
MAX_MESSAGES = int(os.getenv("MAX_MESSAGES", "300"))
MAX_JUNK = int(os.getenv("MAX_JUNK", "100"))
MAX_DELETED = int(os.getenv("MAX_DELETED", "100"))
DEMO_MODE = os.getenv("DEMO_MODE", "0").strip().lower() in ("1", "true", "yes")
```

Sources: [mailmaster/config.py:40-52](mailmaster/config.py#L40-L52)

Environment variables provide the necessary flexibility for MailMaster to operate across different operating systems while allowing specialized configurations for developers and advanced users. Proper management of these variables ensures secure authentication and efficient mail processing.
