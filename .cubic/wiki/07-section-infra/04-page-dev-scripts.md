---
title: "Local Development Scripts"
wiki_page_id: "page-dev-scripts"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [run.sh](run.sh)
- [run.bat](run.bat)
- [README.md](README.md)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [mailmaster/config.py](mailmaster/config.py)
- [scripts/write_build_info.py](scripts/write_build_info.py)
</details>

# Local Development Scripts

Local development scripts provide the necessary automation to set up, configure, and execute MailMaster from source. These scripts manage environment preparation, dependency installation, and the orchestration between the local Flask web server and the desktop application window.

Developers use these scripts to bypass the packaged `.exe` or `.dmg` installers, allowing for real-time code modifications and debugging. The system supports both Unix-like environments via shell scripts and Windows environments via batch files.

## Environment Initialization

The project uses `run.sh` (macOS/Linux) and `run.bat` (Windows) to automate the creation of a virtual environment and the installation of dependencies.

### Automated Setup Logic
1.  **Directory Navigation**: The scripts change the working directory to the repository root.
2.  **Virtual Environment Check**: If a `.venv` directory does not exist, the script initializes a new Python 3 virtual environment.
3.  **Dependency Management**: The scripts upgrade `pip` and install packages defined in `requirements.txt`.
4.  **Execution**: The scripts invoke `mailmaster/desktop.py` using the virtual environment's Python interpreter.

Sources: [run.sh:3-11](run.sh#L3-L11), [README.md:144-148](README.md#L144-L148)

The following flowchart illustrates the environment setup and execution logic found in `run.sh`:

```mermaid
flowchart TD
    Start[Run Script] --> Dir[CD to Script Directory]
    Dir --> VenvCheck{VENV exists?}
    VenvCheck -- No --> CreateVenv[Create .venv]
    CreateVenv --> UpgradePip[Upgrade Pip]
    UpgradePip --> InstallReqs[Install Requirements]
    InstallReqs --> Exec
    VenvCheck -- Yes --> Exec[Execute desktop.py]
    Exec --> End[App Starts]
```

Diagram showing the conditional setup of the Python virtual environment and final application launch. Sources: [run.sh:3-12](run.sh#L3-L12)

## Application Entry Point (desktop.py)

The `mailmaster/desktop.py` script serves as the primary entry point for local execution. It manages the lifecycle of the local server and the User Interface (UI) window.

### Execution Modes
| Mode | Trigger | Behavior |
| :--- | :--- | :--- |
| **Native Window** | Default | Opens the app in a `pywebview` window. |
| **Browser Mode** | `--browser` flag or `MAILMASTER_BROWSER=1` | Opens the app in the default system web browser. |

Sources: [mailmaster/desktop.py:100-117](mailmaster/desktop.py#L100-L117), [README.md:104-106](README.md#L104-L106)

### Component Orchestration
When executed, `desktop.py` performs the following sequence:
1.  **Logging Setup**: Redirects standard output and error to `mailmaster.log` in the data directory if the console is unavailable.
2.  **Port Verification**: Checks if the configured port (default 3500) is free.
3.  **Server Initialization**: Starts a background thread running the Flask application defined in `app.py`.
4.  **UI Launch**: Attempts to open a native window using the `webview` library. It provides a `ClipboardApi` class to bridge system clipboard operations to the web context.

Sources: [mailmaster/desktop.py:22-63](mailmaster/desktop.py#L22-L63), [mailmaster/desktop.py:84-98](mailmaster/desktop.py#L84-L98)

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Desk as desktop.py
    participant Srv as Flask Server (app.py)
    participant UI as Native Window / Browser

    Dev->>Desk: Execute run.sh / run.bat
    Desk->>Desk: Check Port 3500
    Desk->>Srv: Start Server (Threaded)
    loop Ping
        Desk->>Srv: GET /api/ping
        Srv-->>Desk: App Status
    end
    alt Native UI Available
        Desk->>UI: Create webview Window
    else Native UI Fails
        Desk->>UI: webbrowser.open(URL)
    end
```

Sequence diagram showing the synchronization between the desktop controller and the background Flask server. Sources: [mailmaster/desktop.py:73-120](mailmaster/desktop.py#L73-L120)

## Configuration and Build Scripts

Configuration is managed through environment variables and `.env` files, while specific build-time metadata is injected via helper scripts.

### Build Information Injection
The `scripts/write_build_info.py` script is used to inject the Microsoft Application (Client) ID into the source code before execution or packaging. This allows different builds to use different Azure App Registrations without modifying the core logic.

*  **Functionality**: Writes to `mailmaster/build_info.py`.
*  **Validation**: Uses a regular expression to ensure the provided ID follows the standard UUID format.

Sources: [scripts/write_build_info.py:8-23](scripts/write_build_info.py#L8-L23)

### Configuration Parameters
The `mailmaster/config.py` script loads settings with the following precedence:
1.  Environment variables.
2.  `.env` file in the user's data folder.
3.  `.env` file in the current folder.
4.  Built-in defaults.

Sources: [mailmaster/config.py:1-6](mailmaster/config.py#L1-L6)

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `PORT` | `3500` | Port for the local Flask server. |
| `DATA_DIR` | Platform-dependent | Location for `accounts.json` and logs. |
| `DEMO_MODE` | `0` | If `1`, loads sample data instead of real accounts. |
| `MS_CLIENT_ID` | `""` | The Microsoft App ID for Outlook sign-in. |

Sources: [mailmaster/config.py:35-55](mailmaster/config.py#L35-L55), [README.md:124-131](README.md#L124-L131)

## Conclusion
The local development scripts facilitate a seamless transition from source code to a functional application. By automating virtual environment management and orchestrating the local web server with a native window interface, these scripts allow developers to focus on feature implementation while maintaining environment consistency across different operating systems.

Summary of key utilities:
*  `run.sh` / `run.bat`: Environment setup and app launch.
*  `desktop.py`: Server management and UI window control.
*  `write_build_info.py`: Build-time configuration injection.

Sources: [run.sh](run.sh), [mailmaster/desktop.py](mailmaster/desktop.py), [scripts/write_build_info.py](scripts/write_build_info.py)
