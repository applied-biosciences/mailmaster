---
title: "Environment Variables Configuration"
wiki_page_id: "page-env-vars"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/config.py](mailmaster/config.py)
- [README.md](README.md)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [tests/conftest.py](tests/conftest.py)
- [run.sh](run.sh)
</details>

# Environment Variables Configuration

Environment variables define the runtime behavior, security settings, and data locations for the MailMaster application. These variables allow you to customize network ports, data directories, and Microsoft authentication parameters without modifying the source code.

MailMaster manages these configurations through a specific order of precedence, ensuring that manual overrides take priority over default values. This system is critical for both development environments and packaged desktop releases.
Sources: [mailmaster/config.py:1-6](mailmaster/config.py#L1-L6), [README.md:144-147](README.md#L144-L147)

## Loading Logic and Precedence

MailMaster uses the `dotenv` library to load configurations from `.env` files. The application follows a strict hierarchy when resolving configuration values.

### Order of Precedence
1.  **System Environment Variables**: Variables set directly in the shell or operating system.
2.  **Data Folder `.env`**: Variables located in the user-specific data directory (e.g., `~/Library/Application Support/MailMaster/.env` on macOS).
3.  **Current Folder `.env`**: Variables located in the repository root or current working directory (primarily for developers).
4.  **Built-in Values**: Default constants defined within the application source code.

Sources: [mailmaster/config.py:1-6](mailmaster/config.py#L1-L6), [mailmaster/config.py:34-35](mailmaster/config.py#L34-L35)

```mermaid
flowchart TD
    Start[Load Config] --> EnvVar[System Env Vars]
    EnvVar --> DataEnv[Data Folder .env]
    DataEnv --> CurrEnv[Current Folder .env]
    CurrEnv --> BuiltIn[Built-in Defaults]
    BuiltIn --> Final[Initialized Config Object]
    
    subgraph Precedence
    EnvVar
    DataEnv
    CurrEnv
    BuiltIn
    end
```

The diagram shows how MailMaster resolves configuration values from high-priority system variables down to built-in defaults.
Sources: [mailmaster/config.py:1-6](mailmaster/config.py#L1-L6), [mailmaster/config.py:34-35](mailmaster/config.py#L34-L35)

## Core Configuration Variables

The following variables control the primary execution of the MailMaster server and its interaction with email providers.

| Variable | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `MAILMASTER_DATA` | Path | System Dependent | Overrides the default directory for storing accounts, logs, and settings. |
| `PORT` | Integer | `3500` | The local port used by the Flask server. |
| `FLASK_SECRET` | String | Random Hex | The secret key for Flask session signing. If not provided, a random 32-byte hex is generated. |
| `DEMO_MODE` | Boolean | `0` | If set to `1`, `true`, or `yes`, the app shows sample data and disables account modifications. |
| `MAILMASTER_BROWSER`| Boolean | `0` | If set to `1`, the app opens in the system web browser instead of a native window. |

Sources: [mailmaster/config.py:21-25](mailmaster/config.py#L21-L25), [mailmaster/config.py:44-50](mailmaster/config.py#L44-L50), [mailmaster/desktop.py:98-100](mailmaster/desktop.py#L98-L100), [README.md:126-128](README.md#L126-L128)

### Directory Resolution
If `MAILMASTER_DATA` is not defined, the application determines the data directory based on the platform:
-  **macOS**: `~/Library/Application Support/MailMaster`
-  **Windows**: `%APPDATA%\MailMaster`
-  **Linux**: `~/.config/mailmaster` (or `$XDG_CONFIG_HOME`)
-  **Development**: The repository root if not running as a "frozen" desktop package.

Sources: [mailmaster/config.py:21-31](mailmaster/config.py#L21-L31), [README.md:108-112](README.md#L108-L112)

## Authentication and API Configuration

These variables are required to enable Microsoft/Outlook integration and manage external redirect flows.

### Microsoft Graph Settings
To enable Outlook sign-in, the application requires a Microsoft App Registration ID.

-  **`CLIENT_ID`**: The Application (client) ID from the Microsoft Entra admin center.
-  **`CLIENT_SECRET`**: Optional. Should be left empty for desktop/public client flows.
-  **`AUTHORITY`**: The identity provider URL, defaults to `https://login.microsoftonline.com/common`.
-  **`REDIRECT_URI`**: The callback URL for OAuth flows, defaults to `http://localhost:[PORT]/auth/callback`.

Sources: [mailmaster/config.py:37-43](mailmaster/config.py#L37-L43), [README.md:131-137](README.md#L131-L137)

```mermaid
sequenceDiagram
    participant App as MailMaster App
    participant Config as config.py
    participant MS as Microsoft Entra
    
    App->>Config: Get CLIENT_ID
    Config-->>App: Return ID (from ENV or build_info)
    App->>MS: Auth Request with REDIRECT_URI
    MS-->>App: Callback to http://localhost:PORT/auth/callback
```

The sequence diagram illustrates how the `CLIENT_ID` and `REDIRECT_URI` (derived from `PORT`) are used in the Microsoft authentication flow.
Sources: [mailmaster/config.py:41-43](mailmaster/config.py#L41-L43), [mailmaster/app.py:165-171](mailmaster/app.py#L165-L171)

## Performance and Fetching Limits

You can control how much data MailMaster synchronizes by setting limits for specific mailbox folders.

-  **`MAX_MESSAGES`**: Limits the number of Inbox messages fetched per account. Default is `300`.
-  **`MAX_JUNK`**: Limits the number of Junk/Spam folder messages fetched. Default is `100`.
-  **`MAX_DELETED`**: Limits the number of messages fetched from Deleted Items/Trash. Default is `100`.

Setting these to `0` allows for "Max" (unlimited) fetching, though this may increase load times for large mailboxes.
Sources: [mailmaster/config.py:46-48](mailmaster/config.py#L46-L48), [mailmaster/app.py:58-62](mailmaster/app.py#L58-L62), [README.md:118-120](README.md#L118-L120)

## Usage in Scripts and Testing

### Shell Execution
The `run.sh` script automatically sets up a virtual environment and executes the application. You can pass arguments that override specific environment behaviors, such as `--browser`.
Sources: [run.sh:1-10](run.sh#L1-L10), [mailmaster/desktop.py:98-100](mailmaster/desktop.py#L98-L100)

### Test Configuration
During testing, the environment is strictly controlled via `pytest` fixtures to ensure isolation.

```python
# tests/conftest.py
os.environ["DEMO_MODE"] = "1"
os.environ["MAILMASTER_DATA"] = tempfile.mkdtemp(prefix="mailmaster-test-")
```

Sources: [tests/conftest.py:5-7](tests/conftest.py#L5-L7)

MailMaster uses environment variables to provide a flexible configuration layer that accommodates both casual desktop users and developers. By correctly setting these variables in a `.env` file within the `DATA_DIR`, you can manage multiple accounts, ports, and data locations securely.
