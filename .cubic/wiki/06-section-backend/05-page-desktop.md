---
title: "Desktop App Bootstrapper"
wiki_page_id: "page-desktop"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/config.py](mailmaster/config.py)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [README.md](README.md)
- [run.sh](run.sh)
</details>

# Desktop App Bootstrapper

The Desktop App Bootstrapper initializes the MailMaster local environment, manages the backend server lifecycle, and provides the user interface through either a native window or a web browser. It ensures that the application has a valid data directory, handles port availability, and sets up a bridge for system-level operations like clipboard management.

Sources: [mailmaster/desktop.py:1-10](mailmaster/desktop.py#L1-L10), [mailmaster/config.py:20-40](mailmaster/config.py#L20-L40)

## Startup Logic and Lifecycle

The `main()` function in `desktop.py` serves as the entry point for the desktop application. It coordinates logging setup, server instantiation, and window creation.

1.  **Logging Setup**: Redirects `stdout` and `stderr` to a log file if the application is frozen (packaged).
2.  **Server Verification**: Checks if a MailMaster server is already running on the configured port using a ping mechanism.
3.  **Port Validation**: Confirms the target port is free before attempting to bind the local server.
4.  **UI Initialization**: Attempts to create a native window using `webview`; if this fails or the user requests it via flags, it falls back to the default system web browser.

Sources: [mailmaster/desktop.py:102-132](mailmaster/desktop.py#L102-L132), [mailmaster/desktop.py:16-24](mailmaster/desktop.py#L16-L24)

### Application Bootstrapping Flow
The following diagram illustrates the sequence of operations performed during application startup.

```mermaid
flowchart TD
    Start[Start main] --> Logs[Setup Logging]
    Logs --> Ping{Server running?}
    Ping -- No --> PortFree{Port free?}
    Ping -- Yes --> UI[Determine UI Method]
    PortFree -- No --> Error[Show Error Modal]
    PortFree -- Yes --> StartServer[Start Local Flask Server]
    StartServer --> UI
    UI -- Native Window --> Webview[Create webview window]
    UI -- Browser Flag --> Browser[Open webbrowser]
    Webview -- Failure --> Browser
```

Sources: [mailmaster/desktop.py:102-137](mailmaster/desktop.py#L102-L137)

## Local Server Management

The bootstrapper starts a threaded Flask server bound to `127.0.0.1` to ensure it only accepts local requests. The server remains active as long as the main application thread or the native window is open.

*  **Ping Mechanism**: The `_ping()` function sends a request to `/api/ping` to verify the application name and version.
*  **Daemon Threading**: The server runs in a daemon thread, allowing it to exit automatically when the primary process terminates.
*  **Retry Logic**: After starting the server, the bootstrapper polls the `/api/ping` endpoint for up to 10 seconds to ensure the server is ready before launching the UI.

Sources: [mailmaster/desktop.py:61-70](mailmaster/desktop.py#L61-L70), [mailmaster/desktop.py:79-90](mailmaster/desktop.py#L79-L90)

## Clipboard API Bridge

Because native web views on some platforms (notably macOS) do not consistently pass standard keyboard shortcuts for clipboard operations, the bootstrapper provides a `ClipboardApi` class exposed to the frontend via a Javascript bridge.

| Method | Platform | Implementation Detail |
| :--- | :--- | :--- |
| `read_clipboard` | macOS | Executes `pbpaste` command |
| `read_clipboard` | Windows | Executes PowerShell `Get-Clipboard -Raw` |
| `write_clipboard` | macOS | Executes `pbcopy` command |
| `write_clipboard` | Windows | Executes `clip` command |

Sources: [mailmaster/desktop.py:27-58](mailmaster/desktop.py#L27-L58), [mailmaster/static/app.js:41-55](mailmaster/static/app.js#L41-L55)

### Clipboard Interaction Sequence
This diagram shows how the frontend interacts with the Python backend to perform clipboard actions in the desktop window.

```mermaid
sequenceDiagram
    participant JS as Javascript (app.js)
    participant Bridge as pywebview API
    participant Py as Python (desktop.py)
    participant OS as OS Clipboard
    
    JS->>Bridge: read_clipboard()
    Bridge->>Py: read_clipboard()
    Py->>OS: Execute pbpaste/PowerShell
    OS-->>Py: Return text
    Py-->>Bridge: Return string
    Bridge-->>JS: Return data
```

Sources: [mailmaster/desktop.py:27-43](mailmaster/desktop.py#L27-L43), [mailmaster/static/app.js:46-48](mailmaster/static/app.js#L46-L48)

## Configuration and Environment

The bootstrapper relies on `config.py` to determine paths and network settings. It prioritizes environment variables, then `.env` files in the data directory.

*  **Data Directory**: Located at `~/Library/Application Support/MailMaster` on macOS and `%APPDATA%\MailMaster` on Windows.
*  **Port Configuration**: Defaults to port `3500`, but can be overridden via the `PORT` environment variable.
*  **Frozen State**: Detects if the app is running as a PyInstaller bundle using `sys.frozen`.

Sources: [mailmaster/config.py:10-40](mailmaster/config.py#L10-L40), [README.md:120-128](README.md#L120-L128)

## Security Guards

The `app.py` module includes a mandatory check for all incoming requests to protect the local server from cross-site request forgery (CSRF) and DNS rebinding attacks.

1.  **Host Validation**: Rejects any request where the host is not `localhost` or `127.0.0.1`.
2.  **Header Requirement**: Requires a custom `X-MailMaster: 1` header for all state-changing methods (POST, PUT, PATCH, DELETE).

Sources: [mailmaster/app.py:38-46](mailmaster/app.py#L38-L46), [tests/test_app_demo.py:46-52](tests/test_app_demo.py#L46-L52)

## Error Handling

If the application cannot bind to the required port, it displays a native error modal using `webview`. This modal provides immediate feedback to the user before the application terminates.

Sources: [mailmaster/desktop.py:93-100](mailmaster/desktop.py#L93-L100)
