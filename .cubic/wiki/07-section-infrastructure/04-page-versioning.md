---
title: "Versioning and Build Info"
wiki_page_id: "page-versioning"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/version.py](mailmaster/version.py)
- [scripts/write_build_info.py](scripts/write_build_info.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [README.md](README.md)
</details>

# Versioning and Build Info

Versioning and build information management ensures that MailMaster deployments maintain consistent identification and external service configurations. The system tracks the application version, manages the Microsoft Client ID for OAuth authentication, and exposes this metadata through both the User Interface and a dedicated API endpoint.

Sources: [mailmaster/version.py](mailmaster/version.py), [mailmaster/app.py:126-128](mailmaster/app.py#L126-L128), [README.md:105-110](README.md#L105-L110)

## Version Tracking

The application uses Semantic Versioning to track releases. The version string is defined in a centralized location and imported by various components to identify the running instance.

### Version Definition
The `mailmaster/version.py` file contains the source of truth for the application's name and version.

```python
APP_NAME = "MailMaster"
VERSION = "1.2.1"
```

Sources: [mailmaster/version.py:1-2](mailmaster/version.py#L1-L2)

### Version Visibility
The version information is exposed in multiple locations:
*  **API Endpoint:** The `/api/ping` endpoint returns a JSON object containing the `APP_NAME` and `VERSION`.
*  **Desktop Window:** The desktop application sets the window title to include the application name and version.
*  **Web Interface:** The HTML templates display the version number in the header and footer sections.

Sources: [mailmaster/app.py:126-128](mailmaster/app.py#L126-L128), [mailmaster/desktop.py:122-123](mailmaster/desktop.py#L122-L123), [mailmaster/templates/index.html:15, 118](mailmaster/templates/index.html#L15)

## Build Configuration and Microsoft App ID

MailMaster requires a Microsoft Application (Client) ID to enable Outlook and Microsoft 365 sign-ins. This ID is managed through a specialized build script and configuration logic.

### Client ID Management Flow
The build process uses the `scripts/write_build_info.py` utility to inject the `CLIENT_ID` into the codebase before packaging.

```mermaid
flowchart TD
    A[Build Script Started] --> B{MS_CLIENT_ID Provided?}
    B -- Yes --> C[Validate UUID Format]
    C --> D[Write to mailmaster/build_info.py]
    B -- No --> E[Read Existing build_info.py]
    E --> F[Print Status]
    D --> G[Package Application]
```

The diagram shows how the build utility handles the Microsoft Client ID during the release process.
Sources: [scripts/write_build_info.py:9-21](scripts/write_build_info.py#L9-L21)

### Configuration Precedence
The application resolves the `CLIENT_ID` using a specific order of precedence:
1.  **Environment Variables:** Checks for `CLIENT_ID` in the system environment or a `.env` file.
2.  **Built-in Info:** Uses the value stored in `mailmaster/build_info.py` if no environment variable exists.
3.  **Empty String:** Disables Microsoft sign-in features if neither is found.

Sources: [mailmaster/config.py:34-39](mailmaster/config.py#L34-L39)

## Build Metadata Components

The following table summarizes the key files and variables involved in the versioning and build process:

| Component | File Path | Description |
| :--- | :--- | :--- |
| **App Version** | `mailmaster/version.py` | Defines the constant `VERSION` string. |
| **Build Info** | `mailmaster/build_info.py` | Stores the `CLIENT_ID` injected during builds. |
| **Build Script** | `scripts/write_build_info.py` | Utility to update the build info file. |
| **Configuration** | `mailmaster/config.py` | Aggregates version and build info for the app. |
| **Log File** | `mailmaster.log` | Records the app version on startup. |

Sources: [mailmaster/version.py](mailmaster/version.py), [scripts/write_build_info.py](scripts/write_build_info.py), [mailmaster/config.py:11, 34](mailmaster/config.py#L11), [mailmaster/desktop.py:116](mailmaster/desktop.py#L116)

## Release Workflow

To create a new release, developers must follow a specific sequence to ensure build info is correctly propagated:

1.  Update the `VERSION` in `mailmaster/version.py`.
2.  Add a summary of changes to `CHANGELOG.md`.
3.  Trigger the GitHub Actions workflow.
4.  The workflow sets the `MS_CLIENT_ID` repository variable, which the build script uses to generate the final executable.

Sources: [README.md:105-115](README.md#L105-L115)

## Conclusion

The versioning and build system provides a robust mechanism for identifying the software and configuring public client flows for Microsoft Graph API access. By separating the version definition from the build-specific configuration, the project maintains a clean release workflow that supports both source-based execution and packaged desktop distributions.
