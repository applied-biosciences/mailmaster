---
title: "PyInstaller Configuration"
wiki_page_id: "page-pyinstaller"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster.spec](mailmaster.spec)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/config.py](mailmaster/config.py)
- [scripts/write_build_info.py](scripts/write_build_info.py)
- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# PyInstaller Configuration

PyInstaller Configuration defines the build process for transforming the MailMaster Python source code into a standalone desktop application for macOS and Windows. This configuration ensures that all internal dependencies, such as the Flask web server, the `pywebview` GUI wrapper, and static assets, are correctly bundled into a single executable or application bundle.

The build system relies on the `mailmaster.spec` file to instruct PyInstaller on how to collect scripts, binary dependencies, and data files. This allows the application to run on user machines without requiring a pre-installed Python environment.

Sources: [README.md:104-104](README.md#L104), [mailmaster.spec](mailmaster.spec)

## Build Architecture and Components

The MailMaster build process uses PyInstaller to create a "frozen" environment. In this state, the application behaves differently than when running from source, specifically regarding file path resolution and logging.

### Frozen Environment Detection
The application detects if it is running as a PyInstaller bundle by checking the `sys.frozen` attribute. This attribute is set to `True` within the packaged desktop app.
Sources: [mailmaster/config.py:10-10](mailmaster/config.py#L10)

### Resource Resolution
When frozen, the application uses `sys._MEIPASS` as the base directory for read-only files, such as HTML templates and static assets (JS, CSS). If not frozen, it defaults to the directory containing the source files.
Sources: [mailmaster/config.py:13-13](mailmaster/config.py#L13)

### Build Information Injection
A pre-build script, `scripts/write_build_info.py`, generates `mailmaster/build_info.py`. This file contains the Microsoft Application (Client) ID required for Outlook sign-in functionality. Injecting this ID during the build process avoids hardcoding it in the primary source repository.
Sources: [scripts/write_build_info.py:1-20](scripts/write_build_info.py#L1-L20)

```mermaid
flowchart TD
    Source[Python Source Code] --> Script[scripts/write_build_info.py]
    ID[Microsoft Client ID] --> Script
    Script --> Info[mailmaster/build_info.py]
    Info --> Spec[mailmaster.spec]
    Source --> Spec
    Assets[Templates & Static Assets] --> Spec
    Spec --> PyInstaller[PyInstaller Build Engine]
    PyInstaller --> EXE[Standalone Executable/App Bundle]
```

The diagram above shows how source code, build-time configurations, and static assets are consolidated by PyInstaller.

## Executable Entry Point

The entry point for the desktop application is `mailmaster/desktop.py`. This script manages the initialization of the local web server and the native window interface.

### Logging in Windowed Mode
Because a windowed (GUI) app lacks a standard console, `desktop.py` redirects `stdout` and `stderr` to a log file located in the user's data folder when the application is frozen.
Sources: [mailmaster/desktop.py:24-27](mailmaster/desktop.py#L24-L27)

### GUI Initialization
The application uses `pywebview` to create the native window. It exposes a `ClipboardApi` class to the JavaScript context, allowing the web interface to interact with the system clipboard, which is necessary because some macOS web views do not pass standard clipboard shortcuts through to Python.
Sources: [mailmaster/desktop.py:34-60](mailmaster/desktop.py#L34-L60), [mailmaster/desktop.py:126-130](mailmaster/desktop.py#L126-L130)

| Component | Responsibility | Source File |
| :--- | :--- | :--- |
| `desktop.py` | App entry point; starts local server and GUI window. | [mailmaster/desktop.py](mailmaster/desktop.py) |
| `app.py` | Web server and API logic. | [mailmaster/app.py](mailmaster/app.py) |
| `mailmaster.spec` | PyInstaller build recipe and file collection. | [mailmaster.spec](mailmaster.spec) |
| `build_info.py` | Stores build-specific metadata like Microsoft Client ID. | [mailmaster/build_info.py](mailmaster/build_info.py) |

## Path and Data Management

The configuration distinguishes between the **Resource Directory** (read-only assets) and the **Data Directory** (user-specific configuration).

### Data Directory Selection
The application determines the storage location for `accounts.json`, `settings.json`, and `mailmaster.log` based on the operating system and frozen status:
*  **macOS**: `~/Library/Application Support/MailMaster`
*  **Windows**: `%APPDATA%\MailMaster`
*  **Development**: Root of the source repository (if not frozen).
Sources: [mailmaster/config.py:16-30](mailmaster/config.py#L16-L30), [README.md:65-68](README.md#L65-L68)

```mermaid
graph TD
    Start[Application Start] --> CheckFrozen{Is sys.frozen?}
    CheckFrozen -- Yes --> SetResource[Resource Dir = sys._MEIPASS]
    CheckFrozen -- No --> SetResourceDev[Resource Dir = Source Dir]
    SetResource --> GetDataDir[Determine OS Data Dir]
    GetDataDir --> MacOS[macOS: ~/Library/Application Support/MailMaster]
    GetDataDir --> Windows[Windows: %APPDATA%\MailMaster]
```

The flow above illustrates how MailMaster resolves its internal paths based on the execution environment.

## Build Requirements

To generate the distribution files, the project utilizes GitHub Actions for automated cross-platform builds. The build environment must include:
*  **Dependencies**: Defined in `requirements.txt`.
*  **Variables**: An optional `MS_CLIENT_ID` repository variable to configure Outlook support.
*  **Platforms**: Builds are produced for Mac (Apple Silicon and Intel) and Windows 10/11.
Sources: [README.md:12-20](README.md#L12-L20), [README.md:88-91](README.md#L88-L91), [README.md:95-101](README.md#L95-L101)

### Summary
The PyInstaller configuration for MailMaster enables a seamless transition from a local Python web application to a distributable desktop utility. By managing frozen-state paths, redirecting logs for GUI environments, and bundling specialized API bridge classes, the configuration ensures that users can run the application as a standard executable without technical setup.
