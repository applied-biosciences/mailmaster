---
title: "Installation Guide"
wiki_page_id: "page-install"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/config.py](mailmaster/config.py)
- [run.sh](run.sh)
- [scripts/write_build_info.py](scripts/write_build_info.py)
</details>

# Installation Guide

MailMaster is a desktop application that allows you to manage multiple email accounts in a single interface. It functions by running a local Flask server that communicates directly with email providers via IMAP or Microsoft Graph.

This guide covers the installation methods for end-users using pre-built binaries and for developers running the application from source. It also details the necessary configuration for Microsoft authentication and local data storage.

Sources: [README.md:1-15](README.md#L1-L15), [mailmaster/app.py:7-13](mailmaster/app.py#L7-L13)

## User Installation

You can install MailMaster on Windows and macOS by downloading the appropriate binary from the official releases page.

### macOS Installation
1. Download the `.dmg` file corresponding to your hardware (Apple Silicon or Intel).
2. Drag the **MailMaster** icon into the **Applications** folder.
3. Open the application. If macOS prevents the launch due to an unverified developer:
  - Click **Done**.
  - Navigate to **System Settings → Privacy & Security**.
  - Click **Open Anyway** next to the MailMaster entry.

Sources: [README.md:28-40](README.md#L28-L40)

### Windows Installation
1. Download the `.zip` archive.
2. Unzip the archive and move `MailMaster.exe` to your preferred directory.
3. Double-click the executable. If a protection warning appears, click **More info → Run anyway**.

Sources: [README.md:43-46](README.md#L43-L46)

## Developer Setup (Run from Source)

Developers can run MailMaster directly using Python. The application requires a local environment with specific dependencies defined in `requirements.txt`.

### Prerequisites
- Python 3
- Bash (for macOS/Linux) or Command Prompt (for Windows)

### Running on macOS/Linux
The `run.sh` script automates the environment setup. It creates a virtual environment in `.venv`, upgrades `pip`, and installs all required packages before launching the application via `mailmaster/desktop.py`.

```bash
bash run.sh            # Runs the desktop window
bash run.sh --browser  # Runs in the default web browser
```

Sources: [run.sh:1-12](run.sh#L1-L12), [README.md:144-148](README.md#L144-L148)

### Running on Windows
Use the `run.bat` script to start the application. You can append the `--browser` flag to bypass the native window wrapper.
Sources: [README.md:146-147](README.md#L146-L147), [mailmaster/desktop.py:112-114](mailmaster/desktop.py#L112-L114)

## System Architecture and Startup

The following diagram illustrates the startup sequence when launching the application. The `desktop.py` entry point manages the lifecycle of the local server and the UI window.

```mermaid
sequenceDiagram
    participant User as User/OS
    participant Desktop as desktop.py
    participant Server as app.py (Flask)
    participant UI as Webview/Browser
    
    User->>Desktop: Launch Application
    Desktop->>Desktop: Setup Logging
    Desktop->>Desktop: Check if Port 3500 is free
    alt Port is Busy
        Desktop-->>User: Show Error Dialog
    else Port is Free
        Desktop->>Server: Start Threaded Flask Server
        Server-->>Desktop: Server Ready
        Desktop->>UI: Create Window/Open Browser
        UI->>Server: GET /
        Server-->>UI: Render index.html
    end
```

The application defaults to port `3500` but can be overridden using the `PORT` environment variable. 

Sources: [mailmaster/desktop.py:18-132](mailmaster/desktop.py#L18-L132), [mailmaster/config.py:53-53](mailmaster/config.py#L53)

## Configuration and Data Storage

MailMaster stores configuration, logs, and account metadata locally. It does not use a central server.

### Data Directories
The application selects a storage path based on the operating system:
*  **macOS**: `~/Library/Application Support/MailMaster/`
*  **Windows**: `%APPDATA%\MailMaster\`
*  **Linux**: `~/.config/mailmaster/` or `$XDG_CONFIG_HOME/mailmaster/`

Sources: [mailmaster/config.py:23-38](mailmaster/config.py#L23-L38)

### Critical Files
| File | Purpose |
| :--- | :--- |
| `accounts.json` | Stores the list of connected accounts and server settings. |
| `token_cache.json` | Stores Microsoft OAuth tokens. |
| `settings.json` | Stores user preferences such as email load limits. |
| `mailmaster.log` | Contains application logs for troubleshooting. |
| `.env` | (Optional) Overrides default configurations like `PORT` or `DEMO_MODE`. |

Sources: [README.md:79-85](README.md#L79-L85), [mailmaster/config.py:64-67](mailmaster/config.py#L64-L67)

## Microsoft App Registration

To enable Outlook, Hotmail, or Microsoft 365 accounts, the application must be registered in the Microsoft Entra admin center. This registration provides the `CLIENT_ID` required for OAuth flows.

### Registration Steps
1. Create a **New registration** named `MailMaster`.
2. Select **Accounts in any organizational directory and personal Microsoft accounts**.
3. Under **Authentication**, add a **Mobile and desktop applications** platform with the redirect URI: `http://localhost:3500/auth/callback`.
4. Set **Allow public client flows** to **Yes**.
5. Add Delegated API permissions for Microsoft Graph: `Mail.ReadWrite`, `Mail.Send`, and `User.Read`.

Sources: [README.md:104-118](README.md#L104-L118)

### Injecting the Client ID
For release builds, the `scripts/write_build_info.py` script is used to write the `CLIENT_ID` into `mailmaster/build_info.py`. This allows the application to authenticate against Microsoft without hardcoding secrets in the main logic.

```bash
# Example usage for build scripts
python scripts/write_build_info.py [your-client-id]
```

Sources: [scripts/write_build_info.py:1-24](scripts/write_build_info.py#L1-L24)

## Summary

The MailMaster installation process provides a standalone desktop experience while maintaining a standard web-stack architecture internally. By running a local server and storing data in OS-specific application support directories, it ensures privacy and direct connectivity to mail providers. Developers can easily extend the system by running from source using the provided `run.sh` script and a valid Microsoft App Registration.

Sources: [mailmaster/desktop.py:7-15](mailmaster/desktop.py#L7-L15), [README.md:76-77](README.md#L76-L77)
