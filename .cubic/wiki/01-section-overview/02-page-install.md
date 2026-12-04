---
title: "Installation Guide"
wiki_page_id: "page-install"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/config.py](mailmaster/config.py)
- [run.sh](run.sh)
- [scripts/write_build_info.py](scripts/write_build_info.py)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# Installation Guide

MailMaster provides two primary installation paths: a standalone desktop application for end-users and a source-based installation for developers. The application runs as a local web server that connects directly to email providers without an intermediary MailMaster server.

Sources: [README.md:16-17](README.md#L16-L17), [mailmaster/desktop.py:1-4](mailmaster/desktop.py#L1-L4)

## Desktop Application Installation

End-users install MailMaster by downloading pre-compiled binaries from the GitHub Releases page. The application supports macOS (Apple Silicon and Intel) and Windows 10/11.

### macOS Installation
1. Download the `.dmg` file matching your chip type (Apple Silicon or Intel).
2. Open the `.dmg` and drag the **MailMaster** icon into your **Applications** folder.
3. Open MailMaster. If macOS displays a developer verification warning:
  - Click **Done**.
  - Navigate to **System Settings → Privacy & Security**.
  - Click **Open Anyway** next to the MailMaster entry.

Sources: [README.md:21-34](README.md#L21-L34)

### Windows Installation
1. Download the `.zip` archive.
2. Unzip the archive and move `MailMaster.exe` to a preferred location.
3. Double-click the executable. If a "Windows protected your PC" prompt appears, click **More info → Run anyway**.

Sources: [README.md:36-38](README.md#L36-L38)

## Developer Installation (Running from Source)

Developers can run MailMaster directly using the Python source files. The project includes shell and batch scripts to automate environment setup.

### Prerequisites
- Python 3
- `pip` (Python package manager)

### Setup Steps
1. Navigate to the project root directory.
2. Execute the run script for your operating system:
  - **macOS/Linux**: `bash run.sh`
  - **Windows**: `run.bat`

The `run.sh` script automatically creates a virtual environment in `.venv`, upgrades `pip`, and installs dependencies from `requirements.txt`.

Sources: [README.md:144-148](README.md#L144-L148), [run.sh:1-10](run.sh#L1-L10)

### Environment Configuration
Optional settings are managed via a `.env` file located at the repository root or in the application data folder. 

| Variable | Description | Default |
| :--- | :--- | :--- |
| `PORT` | The local port the server listens on. | `3500` |
| `DEMO_MODE` | Set to `1` to load sample accounts without network access. | `0` |
| `MAILMASTER_BROWSER` | Set to `1` to force the app to open in a standard web browser. | `0` |

Sources: [README.md:149](README.md#L149), [mailmaster/config.py:46-51](mailmaster/config.py#L46-L51), [mailmaster/desktop.py:108](mailmaster/desktop.py#L108)

## Application Data and Storage

MailMaster stores configuration, logs, and account metadata in platform-specific directories. Passwords are not stored in these files but are managed by the operating system's secure storage (macOS Keychain or Windows Credential Manager).

| Platform | Path |
| :--- | :--- |
| **macOS** | `~/Library/Application Support/MailMaster/` |
| **Windows** | `%APPDATA%\MailMaster\` |
| **Linux** | `~/.config/mailmaster/` (or `$XDG_CONFIG_HOME/mailmaster/`) |

Sources: [README.md:73-77](README.md#L73-L77), [mailmaster/config.py:19-27](mailmaster/config.py#L19-L27)

### Key Data Files
- `accounts.json`: List of stored accounts.
- `settings.json`: User-defined limits for email loading.
- `token_cache.json`: Cached Microsoft OAuth tokens.
- `mailmaster.log`: Application logs used for troubleshooting.

Sources: [README.md:79-82](README.md#L79-L82), [mailmaster/config.py:56-58](mailmaster/config.py#L56-L58)

## System Architecture

The following diagram illustrates the startup sequence of the desktop application:

```mermaid
flowchart TD
    Start[Start MailMaster] --> CheckPing{Server Running?}
    CheckPing -- Yes --> OpenWindow[Open UI Window]
    CheckPing -- No --> CheckPort{Port 3500 Free?}
    CheckPort -- No --> Error[Show Port Error]
    CheckPort -- Yes --> StartServer[Start Flask Server]
    StartServer --> OpenWindow
    OpenWindow --> Native{Native Window Available?}
    Native -- Yes --> ShowNative[Show Webview Window]
    Native -- No --> ShowBrowser[Open Default Browser]
```

The application checks if a server instance is already active on the designated port before attempting to bind the local Flask server. If a native webview window cannot be initialized, it falls back to the system's default web browser.

Sources: [mailmaster/desktop.py:78-124](mailmaster/desktop.py#L78-L124)

## Microsoft App Registration (Maintainers Only)

To support Outlook/Microsoft 365 sign-ins, a Microsoft "app registration" is required. The Client ID is written to `mailmaster/build_info.py` during the build process.

### Configuration Steps
1. Register a new application in the Microsoft Entra admin center.
2. Set the platform to **Mobile and desktop applications**.
3. Configure the redirect URI to `http://localhost:3500/auth/callback`.
4. Enable **Allow public client flows**.
5. Grant API permissions for `Mail.ReadWrite`, `Mail.Send`, and `User.Read`.

Sources: [README.md:92-104](README.md#L92-L104), [scripts/write_build_info.py:1-20](scripts/write_build_info.py#L1-L20)

## Troubleshooting Installation

- **Port Conflict**: If port 3500 is occupied, set `PORT=3600` (or another value) in the `.env` file within the data folder.
- **Verification Errors**: On macOS, use the "Open Anyway" button in System Settings. On Windows, click "More info" then "Run anyway".
- **Execution Failures**: Check `mailmaster.log` in the data directory for detailed error messages.

Sources: [README.md:85-90](README.md#L85-L90), [mailmaster/desktop.py:12-17](mailmaster/desktop.py#L12-L17)

MailMaster is designed to be a "zero-server" application, ensuring all email data remains on the user's local machine through a self-contained local server and desktop interface.
