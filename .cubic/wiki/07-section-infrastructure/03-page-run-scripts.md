---
title: "Development Run Scripts"
wiki_page_id: "page-run-scripts"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [run.sh](run.sh)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/config.py](mailmaster/config.py)
- [README.md](README.md)
- [scripts/write_build_info.py](scripts/write_build_info.py)
</details>

# Development Run Scripts

Development run scripts automate the setup and execution of MailMaster from source code. They manage environment preparation, dependency installation, and the initiation of the local backend server and desktop interface. These scripts allow developers to run the application on macOS, Linux, and Windows without manually configuring Python environments or local servers.

The primary entry point for development is `run.sh` (for Unix-like systems) or `run.bat` (for Windows). These scripts delegate the core application logic to `mailmaster/desktop.py`, which coordinates the Flask web server defined in `mailmaster/app.py` and the native window interface.
Sources: [run.sh:1-11](run.sh#L1-L11), [mailmaster/desktop.py:10-15](mailmaster/desktop.py#L10-L15), [README.md:144-150](README.md#L144-L150)

## Shell Execution Flow

The `run.sh` script prepares the local environment before executing the application. It creates a virtual environment if one does not exist, upgrades the package manager, and installs required dependencies.

```mermaid
flowchart TD
    Start[Execute run.sh] --> CheckVenv{Is .venv present?}
    CheckVenv -- No --> CreateVenv[Create Python 3 venv]
    CreateVenv --> InstallDeps[Pip install requirements.txt]
    InstallDeps --> RunApp
    CheckVenv -- Yes --> RunApp[Execute desktop.py]
    RunApp --> End[Application Starts]
```

The script ensures that Python 3 is installed and utilizes the `.venv/bin/python` interpreter to run `mailmaster/desktop.py`, passing any command-line arguments (such as `--browser`) through to the Python process.
Sources: [run.sh:4-11](run.sh#L4-L11), [README.md:144-150](README.md#L144-L150)

## Desktop Entry Point (desktop.py)

The `mailmaster/desktop.py` script serves as the orchestrator for the development environment. It initializes logging, checks for port availability, starts the local Flask server, and decides whether to open a native window or a web browser.

### Execution Logic
1.  **Logging Setup**: Redirects `stdout` and `stderr` to `mailmaster.log` in the data directory if the app is frozen or lacks a console.
2.  **Server Verification**: Pings `localhost` on the configured port (default 3500) to check if an instance is already running.
3.  **Port Conflict Handling**: If the port is occupied by a non-MailMaster process, the script displays an error and exits.
4.  **Server Initialization**: Starts the Flask server in a background daemon thread.
5.  **Interface Selection**: Attempts to launch a native window using `pywebview`. If the `--browser` flag is present or the native window fails to load, it opens the system's default web browser.

Sources: [mailmaster/desktop.py:22-31](mailmaster/desktop.py#L22-L31), [mailmaster/desktop.py:73-81](mailmaster/desktop.py#L73-L81), [mailmaster/desktop.py:106-125](mailmaster/desktop.py#L106-L125)

### Window-to-Python Communication
When running in a native window, the script exposes a `ClipboardApi` class to the JavaScript context. This allows the frontend to perform clipboard operations that are often restricted or inconsistent in native web views.

| Method | Description | Implementation |
| :--- | :--- | :--- |
| `read_clipboard()` | Returns text from the system clipboard. | Uses `pbpaste` on macOS and `Get-Clipboard` via PowerShell on Windows. |
| `write_clipboard(text)` | Copies text to the system clipboard. | Uses `pbcopy` on macOS and `clip` on Windows. |

Sources: [mailmaster/desktop.py:34-63](mailmaster/desktop.py#L34-L63)

## Server and Environment Configuration

The development scripts rely on `mailmaster/config.py` to determine paths and settings. Configurations are loaded with a specific order of precedence: Environment variables override `.env` files in the data folder, which override `.env` files in the repository root.

```mermaid
graph TD
    ENV[Environment Variables] --> CFG[mailmaster/config.py]
    D_ENV[.env in Data Dir] --> CFG
    R_ENV[.env in Repo Root] --> CFG
    DEF[Built-in Defaults] --> CFG
    CFG --> APP[Flask App / Desktop UI]
```

Sources: [mailmaster/config.py:1-10](mailmaster/config.py#L1-L10), [mailmaster/config.py:35-37](mailmaster/config.py#L35-L37)

### Key Development Settings

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `PORT` | 3500 | The local port for the Flask API and web interface. |
| `DEMO_MODE` | 0 | If 1, loads sample data from `demo_data.py` instead of real IMAP/MS accounts. |
| `MAILMASTER_BROWSER` | N/A | If 1, forces the app to open in a web browser instead of a native window. |
| `DATA_DIR` | Platform specific | Location for `accounts.json`, `settings.json`, and logs. |

Sources: [mailmaster/config.py:46-52](mailmaster/config.py#L46-L52), [mailmaster/desktop.py:117-118](mailmaster/desktop.py#L117-L118)

## Build Information Injection

Before a release or specific development run, the `scripts/write_build_info.py` script may be used to inject the Microsoft Client ID required for Outlook authentication. This script modifies `mailmaster/build_info.py` statically.

- **Validation**: The script ensures the provided ID matches the standard UUID format.
- **Persistence**: If no ID is provided, it checks the current file to report if an ID is already built-in.
- **Output**: Generates a Python file containing `CLIENT_ID = "..."`.

Sources: [scripts/write_build_info.py:1-24](scripts/write_build_info.py#L1-L24)

## Security Guards in Development

The Flask application (`mailmaster/app.py`) implements protections to ensure the development server remains secure even when running on a local machine.

- **Host Validation**: The server only answers requests directed at `localhost` or `127.0.0.1` to prevent network-based access.
- **CSRF Protection**: The server requires a custom header `X-MailMaster: 1` for all state-changing requests (POST, PUT, DELETE). This prevents malicious websites open in the user's browser from interacting with the MailMaster API.

Sources: [mailmaster/app.py:40-48](mailmaster/app.py#L40-L48)

## Summary
Development run scripts facilitate a seamless transition from source code to a running application by automating virtual environment management and server orchestration. By utilizing `run.sh` and `desktop.py`, developers can test the application in both native windowed modes and standard web browsers while maintaining strict security via local-only request guarding and environment-based configuration.
