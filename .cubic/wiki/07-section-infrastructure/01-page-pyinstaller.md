---
title: "PyInstaller Build Configuration"
wiki_page_id: "page-pyinstaller"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/config.py](mailmaster/config.py)
- [scripts/write_build_info.py](scripts/write_build_info.py)
- [CHANGELOG.md](CHANGELOG.md)
- [mailmaster/app.py](mailmaster/app.py)
</details>

# PyInstaller Build Configuration

MailMaster uses PyInstaller to package the Python application into standalone desktop executables for macOS (Apple Silicon and Intel) and Windows. The build process bundles the Flask web server, the `pywebview` desktop window, and all necessary static resources into a single distributable package.

The configuration ensures that the application can run without a pre-installed Python environment. It manages specialized path handling for bundled resources, integrates platform-specific clipboard operations, and injects build-time metadata such as the Microsoft Application Client ID for Outlook authentication.

Sources: [README.md:99-105](README.md#L99-L105), [mailmaster/config.py:11-13](mailmaster/config.py#L11-L13), [CHANGELOG.md:36-41](CHANGELOG.md#L36-L41)

## Resource and Path Management

When packaged by PyInstaller, the application operates in a "frozen" state. The configuration distinguishes between the read-only resource directory and the persistent user data directory.

### Directory Resolution
The application uses specific logic to locate files depending on whether it is running from source or as a bundled executable:
*  **RESOURCE_DIR**: Points to the temporary folder where PyInstaller unpacks internal files (templates, static assets) during runtime.
*  **DATA_DIR**: Points to platform-standard persistent storage for user configuration and logs.

Sources: [mailmaster/config.py:11-30](mailmaster/config.py#L11-L30), [mailmaster/app.py:27-28](mailmaster/app.py#L27-L28)

| Directory Type | Path Logic (macOS) | Path Logic (Windows) |
| :--- | :--- | :--- |
| **Resources** | `sys._MEIPASS` | `sys._MEIPASS` |
| **User Data** | `~/Library/Application Support/MailMaster` | `%APPDATA%\MailMaster` |

Sources: [mailmaster/config.py:13-27](mailmaster/config.py#L13-L27), [README.md:92-95](README.md#L92-L95)

### Path Handling Flow
The following diagram illustrates how the application determines directory paths at startup.

```mermaid
flowchart TD
    Start([Start App]) --> CheckFrozen{Is sys.frozen?}
    CheckFrozen -- Yes --> SetResource[Resource Dir = sys._MEIPASS]
    CheckFrozen -- No --> SetResourceSrc[Resource Dir = Script Folder]
    
    SetResource --> GetData{MAILMASTER_DATA env?}
    SetResourceSrc --> GetData
    
    GetData -- Set --> UseEnv[Use Env Path]
    GetData -- Not Set --> PlatformCheck{Platform?}
    
    PlatformCheck -- Darwin --> MacPath[~/Library/Application Support/MailMaster]
    PlatformCheck -- NT --> WinPath[%APPDATA%\MailMaster]
    PlatformCheck -- Other --> LinuxPath[~/.config/mailmaster]
```

Sources: [mailmaster/config.py:11-30](mailmaster/config.py#L11-L30)

## Build-Time Metadata Injection

The build process includes a script to inject the Microsoft Application Client ID. This ID is necessary for OAuth flows with Outlook and Microsoft 365 accounts.

### build_info.py Generation
The `scripts/write_build_info.py` script updates the `mailmaster/build_info.py` file before packaging. It accepts a `client-id` argument, validates the GUID format, and writes the identifier to the module. If no ID is provided, it attempts to retain the existing one.

Sources: [scripts/write_build_info.py:1-20](scripts/write_build_info.py#L1-L20), [README.md:112-117](README.md#L112-L117)

### Usage in Application

```python
try:
    from build_info import CLIENT_ID as _BUILT_IN_CLIENT_ID
except ImportError:
    _BUILT_IN_CLIENT_ID = ""

CLIENT_ID = (os.getenv("CLIENT_ID") or _BUILT_IN_CLIENT_ID or "").strip()
```

Sources: [mailmaster/config.py:35-40](mailmaster/config.py#L35-L40)

## Desktop Window and Integration

The build targets a native window experience using `pywebview`. When the app is "frozen," it redirects standard output and error to a log file because there is no terminal console.

### Clipboard API
PyInstaller builds include a `ClipboardApi` class exposed to the frontend. This provides a bridge for copy/paste operations that may not be natively handled by the underlying OS web view (specifically on macOS).

Sources: [mailmaster/desktop.py:31-62](mailmaster/desktop.py#L31-L62), [CHANGELOG.md:29-30](CHANGELOG.md#L29-L30)

### Execution Flow
The `main()` function in `desktop.py` coordinates the startup of the local Flask server and the native window.

```mermaid
sequenceDiagram
    participant Main as desktop.py
    participant Srv as Flask Server
    participant WV as webview Window
    participant User as Web Browser

    Main->>Main: Setup Logging to mailmaster.log
    Main->>Main: Check if Port 3500 is free
    Main->>Srv: Start background thread
    alt Native Window Available
        Main->>WV: Create Window (JS API: ClipboardApi)
        WV->>WV: Start Loop
    else --browser flag set
        Main->>User: Open localhost:3500
    end
```

Sources: [mailmaster/desktop.py:101-131](mailmaster/desktop.py#L101-L131), [mailmaster/app.py:313-315](mailmaster/app.py#L313-L315)

## Release Workflow

Release builds are automated via GitHub Actions. The workflow performs the following steps:
1.  Tests the code.
2.  Runs the build info script to set the `MS_CLIENT_ID`.
3.  Executes PyInstaller using the `mailmaster.spec` recipe.
4.  Performs a startup check on the resulting binaries.
5.  Publishes artifacts as a GitHub Release.

Sources: [README.md:119-126](README.md#L119-L126), [CHANGELOG.md:42-43](CHANGELOG.md#L42-L43)

## Summary of Build Config Files

| File | Role |
| :--- | :--- |
| `mailmaster.spec` | The PyInstaller recipe defining files to include and build options. |
| `mailmaster/desktop.py` | The entry point that initializes the environment for a windowed app. |
| `mailmaster/config.py` | Manages path resolution for frozen vs. source execution. |
| `scripts/write_build_info.py` | Injects build-specific variables like Client IDs. |
| `.github/workflows/build.yml` | The CI/CD pipeline that triggers the PyInstaller build. |

Sources: [README.md:144-149](README.md#L144-L149), [mailmaster/desktop.py:13-22](mailmaster/desktop.py#L13-L22)
