---
title: "Versioning and Build Info"
wiki_page_id: "page-versioning"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/version.py](mailmaster/version.py)
- [scripts/write_build_info.py](scripts/write_build_info.py)
- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/templates/index.html](mailmaster/templates/index.html)
</details>

# Versioning and Build Info

The versioning and build information system manages the application's release metadata and compile-time configurations. This system ensures that the desktop application identifies its current version, displays it to the user, and incorporates necessary external identifiers like the Microsoft Application Client ID required for Outlook integration.

The build process automates the injection of version-specific data into the source code before packaging. This allows the application to remain consistent across different platforms (Mac Apple Silicon, Mac Intel, and Windows) while maintaining a central point of truth for version numbering and build-specific variables.

## Application Versioning

The application uses [Semantic Versioning](https://semver.org/) to track releases. The version string is centrally defined and consumed by various components, including the user interface, logs, and build scripts.

### Version Definition and Usage
The version and application name are defined as constants.
- `APP_NAME`: Set to "MailMaster".
- `VERSION`: Tracks the current release (e.g., "1.2.1").

Sources: [mailmaster/version.py:1-2](mailmaster/version.py#L1-L2), [CHANGELOG.md:6](CHANGELOG.md#L6)

The version information is displayed in the following locations:
- The window title of the desktop application.
- The brand header and footer of the web interface.
- Log file headers during application startup.

Sources: [mailmaster/templates/index.html:6, 17, 124](mailmaster/templates/index.html#L6), [mailmaster/desktop.py:110](mailmaster/desktop.py#L110), [mailmaster/config.py:11](mailmaster/config.py#L11)

## Build Information Injection

Release builds require a Microsoft Application (Client) ID to enable Outlook and Microsoft 365 sign-ins. This ID is injected into the code during the build process using a dedicated script.

### Microsoft Client ID Configuration
The script `scripts/write_build_info.py` manages the `mailmaster/build_info.py` file. If a client ID is provided as a command-line argument, the script validates it against a UUID regex pattern and writes it to the configuration file.

```mermaid
flowchart TD
    A[Start Build Script] --> B{Client ID provided?}
    B -- No --> C[Read existing ID from build_info.py]
    B -- Yes --> D{Validate UUID Format}
    D -- Invalid --> E[Exit with Error]
    D -- Valid --> F[Write CLIENT_ID to build_info.py]
    C --> G[Print Current ID Status]
    F --> H[Build Process Continues]
```

The diagram shows the logic for injecting the Microsoft Client ID during the build process.
Sources: [scripts/write_build_info.py:10-23](scripts/write_build_info.py#L10-L23)

### Integration with Configuration
The application configuration attempts to import the generated `CLIENT_ID`. If the file is missing or the ID is empty, Outlook accounts are disabled in the UI.

Sources: [mailmaster/config.py:32-38](mailmaster/config.py#L32-L38), [mailmaster/templates/index.html:56-57](mailmaster/templates/index.html#L56-L57)

## Release Workflow

The project uses GitHub Actions to automate the testing, building, and publishing of releases.

### Release Steps
1. Update `VERSION` in `mailmaster/version.py`.
2. Add a new section to `CHANGELOG.md`.
3. Commit changes to the `main` branch.
4. Trigger the "Test & build" workflow in GitHub Actions with the "Publish release" option.

Sources: [README.md:126-133](README.md#L126-L133)

### Build Artifacts
The build process produces specific artifacts for different operating systems:
| Artifact Name | Target Platform |
|---|---|
| `MailMaster-…-mac-apple-silicon.dmg` | Mac with M1, M2, M3, M4 chips |
| `MailMaster-…-mac-intel.dmg` | Older Intel-based Macs |
| `MailMaster-…-windows.zip` | Windows 10 / 11 |

Sources: [README.md:27-31](README.md#L27-L31)

## Component Metadata Summary

The following table summarizes the key metadata components used in the versioning and build system:

| Constant / Variable | Source File | Description |
|---|---|---|
| `APP_NAME` | `version.py` | The formal name of the application. |
| `VERSION` | `version.py` | The semantic version string of the current release. |
| `CLIENT_ID` | `build_info.py` | The Microsoft Application ID used for OAuth flows. |
| `LOG_FILE` | `config.py` | Path to the log file containing startup version info. |
| `FROZEN` | `config.py` | Boolean indicating if the app is running as a packaged binary. |

Sources: [mailmaster/version.py:1-2](mailmaster/version.py#L1-L2), [mailmaster/config.py:13, 56](mailmaster/config.py#L13), [scripts/write_build_info.py:22](scripts/write_build_info.py#L22)

## Summary

Versioning and Build Info management in MailMaster relies on a centralized version definition and a scripted build-time injection for platform-specific credentials. By separating the version constant from the build-specific `CLIENT_ID`, the project maintains a clean source controlled environment while allowing GitHub Actions to generate ready-to-run desktop binaries for Windows and macOS.
