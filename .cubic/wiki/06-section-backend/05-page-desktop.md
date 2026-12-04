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

The Desktop App Bootstrapper initializes the MailMaster environment by starting a local Flask server and launching a graphical user interface. It manages application logging, directory creation, port availability checks, and provides a bridge between the web-based frontend and the host operating system's clipboard.

Sources: [mailmaster/desktop.py:1-9](mailmaster/desktop.py#L1-L9), [mailmaster/app.py:1-5](mailmaster/app.py#L1-L5), [README.md:143-145](README.md#L143-L145)

## Initialization Logic

The bootstrapper performs several checks before launching the interface. It ensures the data directory exists, configures logging to a file for packaged builds, and verifies that the application port is not occupied by another process. If the port is busy, the bootstrapper displays a native error window and terminates.

Sources: [mailmaster/desktop.py:100-115](mailmaster/desktop.py#L100-L115), [mailmaster/config.py:32-33](mailmaster/config.py#L32-L33)

### Startup Flow Diagram

The following diagram illustrates the sequential steps taken by `mailmaster/desktop.py` to start the application.

```mermaid
flowchart TD
    Start[main] --> Log[_setup_logging]
    Log --> Ping{_ping server?}
    Ping -- No --> PortFree{_port_free?}
    Ping -- Yes --> UI[Determine UI Type]
    PortFree -- No --> Error[show_error]
    PortFree -- Yes --> StartServer[_start_server]
    StartServer --> UI
    UI -- --browser --> OpenBrowser[webbrowser.open]
    UI -- native --> OpenWindow[webview.create_window]
    OpenWindow -- Fail --> OpenBrowser
```

Sources: [mailmaster/desktop.py:99-130](mailmaster/desktop.py#L99-L130)

## Server and Environment Configuration

The bootstrapper relies on the `config.py` module to resolve file paths and network settings. It distinguishes between "frozen" builds (packaged executables) and source-code execution to determine where to store user data like `accounts.json` and `mailmaster.log`.

| Component | Path / Value (macOS) | Path / Value (Windows) |
| :--- | :--- | :--- |
| **Data Directory** | `~/Library/Application Support/MailMaster` | `%APPDATA%\MailMaster` |
| **Log File** | `DATA_DIR/mailmaster.log` | `DATA_DIR\mailmaster.log` |
| **Default Port** | 3500 | 3500 |
| **Token Cache** | `DATA_DIR/token_cache.json` | `DATA_DIR\token_cache.json` |

Sources: [mailmaster/config.py:20-56](mailmaster/config.py#L20-L56), [README.md:104-107](README.md#L104-L107)

## Native Bridge and Clipboard API

Because native web views on macOS do not always pass standard keyboard shortcuts (like Cmd+V or Cmd+C) to the page, the bootstrapper implements a `ClipboardApi` class. This class exposes Python-level system commands to the JavaScript frontend via a `js_api` bridge.

```python
class ClipboardApi:
    def read_clipboard(self):
        try:
            if sys.platform == "darwin":
                return subprocess.run(["pbpaste"], capture_output=True, text=True, timeout=5).stdout
            if os.name == "nt":
                r = subprocess.run(["powershell", "-NoProfile", "-Command", "Get-Clipboard -Raw"],
                                   capture_output=True, text=True, timeout=5,
                                   creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
                return r.stdout.rstrip("\r\n")
        except Exception as e:
            logging.warning("Clipboard read failed: %s", e)
        return ""
```

Sources: [mailmaster/desktop.py:32-58](mailmaster/desktop.py#L32-L58)

### UI Integration

The frontend detects if it is running inside the native app window by checking for `window.pywebview.api`. If present, it intercepts keyboard events for "V", "C", "X", and "A" to call the Python clipboard methods instead of the standard `navigator.clipboard` API.

Sources: [mailmaster/static/app.js:31-62](mailmaster/static/app.js#L31-L62)

## UI Rendering Modes

The bootstrapper supports two primary rendering modes:

1.  **Native Window**: Uses the `pywebview` library to create a dedicated application window with a minimum size of 900x600 pixels.
2.  **Browser Fallback**: Occurs if `pywebview` fails to initialize, if the `--browser` flag is passed, or if the `MAILMASTER_BROWSER=1` environment variable is set. In this mode, the app opens the user's default web browser.

Sources: [mailmaster/desktop.py:117-130](mailmaster/desktop.py#L117-L130), [README.md:118-119](README.md#L118-L119)

## Execution from Source

For development, a `run.sh` script (or `run.bat` on Windows) automates the bootstrapping process. It creates a virtual environment, installs requirements, and executes `mailmaster/desktop.py`.

```bash
#!/bin/bash
# Run MailMaster from source (macOS / Linux). Usage: bash run.sh [--browser]
cd "$(dirname "$0")"
if [ ! -d .venv ]; then
  python3 -m venv .venv
  .venv/bin/python -m pip install -q -r requirements.txt
fi
.venv/bin/python mailmaster/desktop.py "$@"
```

Sources: [run.sh:1-10](run.sh#L1-L10), [README.md:143-145](README.md#L143-L145)

The Desktop App Bootstrapper ensures the local environment is correctly configured so that all mail data remains strictly on the user's computer, maintaining the privacy-centric architecture of the project.

Sources: [README.md:12](README.md#L12), [mailmaster/app.py:1-5](mailmaster/app.py#L1-L5)
