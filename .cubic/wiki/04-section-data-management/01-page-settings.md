---
title: "Settings and Data Management"
wiki_page_id: "page-settings"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/settings.py](mailmaster/settings.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [README.md](README.md)
</details>

# Settings and Data Management

Settings and Data Management in MailMaster handles the local persistence of user preferences, account metadata, and application configuration. The system ensures that all email data and credentials remain on the user's local machine, utilizing platform-specific directories for storage and system-level credential managers for sensitive information.

This module coordinates between the frontend UI, the local Flask server, and the underlying filesystem to manage message load limits and account configurations. Users interact with these settings through the "Settings" and "Accounts" dialogs in the application interface.

## Data Storage Architecture

MailMaster stores all application data locally. The location of the data directory depends on the operating system and whether the application is running as a packaged desktop app or from source.

### Storage Locations
| Operating System | Path |
| :--- | :--- |
| **macOS** | `~/Library/Application Support/MailMaster` |
| **Windows** | `%APPDATA%\MailMaster` |
| **Linux** | `$XDG_CONFIG_HOME/mailmaster` or `~/.config/mailmaster` |
| **Development** | The root directory of the repository |

Sources: [mailmaster/config.py:21-34](mailmaster/config.py#L21-L34), [README.md:88-92](README.md#L88-L92)

### Persistent Files
The system maintains several JSON files within the data directory to manage different types of state:
*  `settings.json`: Stores user-defined message load limits.
*  `accounts.json`: Contains metadata for connected IMAP and Microsoft accounts.
*  `token_cache.json`: Stores OAuth tokens for Microsoft/Outlook sign-ins.
*  `mailmaster.log`: Records application activity and errors.

Sources: [mailmaster/config.py:53-56](mailmaster/config.py#L53-L56), [README.md:94-97](README.md#L94-L97)

## Configuration Management

The application uses a hierarchical approach to configuration, loading variables from environment variables, `.env` files, and internal defaults.

```mermaid
flowchart TD
    subgraph Config_Precedence
    A[Environment Variables] --> B[.env in Data Folder]
    B --> C[.env in Current Folder]
    C --> D[Built-in Defaults]
    end
    D --> E[Final App Config]
```

The diagram shows the order of precedence for application configuration. Sources: [mailmaster/config.py:1-4](mailmaster/config.py#L1-L4)

### Core Configuration Constants
| Variable | Description | Default |
| :--- | :--- | :--- |
| `PORT` | The local port for the Flask server. | `3500` |
| `MAX_MESSAGES` | Default limit for Inbox emails per account. | `300` |
| `MAX_JUNK` | Default limit for Junk emails per account. | `100` |
| `MAX_DELETED` | Default limit for Deleted emails per account. | `100` |
| `DEMO_MODE` | Enables sample data without network connections. | `False` |

Sources: [mailmaster/config.py:44-50](mailmaster/config.py#L44-L50)

## Settings API and Data Flow

The application manages user preferences via a dedicated API. Settings primarily control the volume of email data fetched from providers.

### Message Load Limits
Users can configure the maximum number of messages loaded for specific folders. Setting a value to `0` represents "Max" (everything). The frontend provides a discrete list of choices ranging from 100 to 5000, or 0.

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant API as Flask API
    participant SET as settings.py
    participant DS as settings.json

    UI->>API: GET /api/settings
    API->>SET: load()
    SET->>DS: Read file
    DS-->>SET: JSON data
    SET-->>API: Settings + Choices
    API-->>UI: JSON response

    UI->>API: POST /api/settings {max_inbox, ...}
    API->>SET: save(data)
    SET->>DS: Write file
    SET-->>API: Updated Settings
    API-->>UI: JSON response
```

This flow illustrates how user preferences are retrieved and persisted. Sources: [mailmaster/app.py:284-293](mailmaster/app.py#L284-L293), [mailmaster/static/app.js:203-221](mailmaster/static/app.js#L203-L221)

### Data Sanitization
The `settings.save()` function validates input to ensure load limits are either positive integers or `0`. Invalid inputs trigger a `400 Bad Request` response. 
Sources: [mailmaster/app.py:286-289](mailmaster/app.py#L286-L289), [tests/test_app_demo.py:75-80](tests/test_app_demo.py#L75-L80)

## Sensitive Data Management

MailMaster treats account passwords differently from general settings to ensure security.

### Credential Storage
While account metadata (email, provider type) is stored in `accounts.json`, actual passwords for Gmail, iCloud, Yahoo, and other IMAP providers are stored in system-level secure storage:
*  **macOS**: Keychain
*  **Windows**: Credential Manager

Sources: [README.md:96-98](README.md#L96-L98), [mailmaster/app.py:270-281](mailmaster/app.py#L270-L281)

### The "Use Saved Password" Feature
The application can attempt to retrieve existing credentials from the system's password manager if the email address matches.

1.  The frontend sends a request to `/api/saved-password` with the email and server hosts.
2.  The backend calls `saved_passwords.find()`.
3.  The system prompts the user (e.g., via Touch ID or Windows Hello) to approve access.
4.  If found, the password is returned to the frontend to populate the form.

Sources: [mailmaster/app.py:270-281](mailmaster/app.py#L270-L281), [mailmaster/static/app.js:168-179](mailmaster/static/app.js#L168-L179)

## Application State Handling

The local server maintains an in-memory `STORE` to manage active email data and categories.

```mermaid
flowchart TD
    Start[Refresh Request] --> Clear[Clear STORE]
    Clear --> Fetch[Parallel Fetch from Accounts]
    Fetch --> Classify[Classify Messages]
    Classify --> Populate[Update STORE]
    Populate --> Response[Return Summary to UI]
```

The diagram represents the lifecycle of mail data during a refresh. Sources: [mailmaster/app.py:79-93](mailmaster/app.py#L79-L93)

### The Global STORE
The `STORE` object is keyed by a combination of `accountId` and the provider's `nativeId`. Each entry contains:
*  `acc`: The account metadata.
*  `m`: The normalized message object.
*  `category`: The assigned category (e.g., Priority, Promotions).
*  `reason`: The logic used by the classifier to assign the category.

Sources: [mailmaster/app.py:35-36](mailmaster/app.py#L35-L36), [mailmaster/app.py:72-77](mailmaster/app.py#L72-L77)

## Conclusion
Settings and Data Management in MailMaster facilitates a "privacy-first" approach by confining all configurations and email metadata to the local machine. By leveraging platform-specific directories and secure credential managers, the system provides a persistent experience without requiring a centralized server. The flexible configuration hierarchy allows for both standard user adjustments via the UI and advanced developer overrides via environment variables.
