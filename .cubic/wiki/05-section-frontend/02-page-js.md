---
title: "Frontend Application Logic"
wiki_page_id: "page-js"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/templates/index.html](mailmaster/templates/index.html)
- [mailmaster/static/style.css](mailmaster/static/style.css)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [README.md](README.md)
</details>

# Frontend Application Logic

The frontend of MailMaster is a Single Page Application (SPA) driven by a central JavaScript controller. It manages the user interface for email categorization, account management, and bulk actions such as deletion and unsubscribing. The frontend communicates with a local Python-based backend via a REST API to perform data-heavy operations while maintaining all mail data on the local machine.

Sources: [mailmaster/static/app.js:1-10](mailmaster/static/app.js#L1-L10), [README.md:16-16](README.md#L16)

## State Management and Component Architecture

The application maintains a global `state` object to synchronize the UI with backend data. This object tracks the currently loaded mail items, active category filters, selected message IDs, and account information.

### Global State Structure
The `state` object contains the following primary keys:
*  `data`: Holds the full mail summary, including accounts and items.
*  `active`: Tracks the currently selected category (e.g., "Priority", "Junk").
*  `selected`: A `Set` of message IDs currently checked by the user.
*  `info`: Metadata about account presets and Microsoft configuration.

Sources: [mailmaster/static/app.js:2-2](mailmaster/static/app.js#L2)

### Application Flow
The application initializes by loading accounts and then fetching the mail summary. The following diagram illustrates the high-level initialization and data fetch flow.

```mermaid
flowchart TD
    Start[Init App] --> LoadAcc[loadAccounts]
    LoadAcc --> FetchSum[load Mail Summary]
    FetchSum --> ApiCall[/api/summary]
    ApiCall --> UpdateState[Update state.data]
    UpdateState --> RenderUI[render UI]
    RenderUI --> SyncToolbar[syncToolbar]
```

The logic ensures that the UI accurately reflects the number of emails in each category and updates the toolbar based on user selections.
Sources: [mailmaster/static/app.js:237-260](mailmaster/static/app.js#L237-L260), [mailmaster/static/app.js:464-464](mailmaster/static/app.js#L464)

## Account Management Logic

The frontend handles the setup of multiple email provider types, including Microsoft (OAuth), Gmail, iCloud, Yahoo, and generic IMAP.

### Account Configuration Procedures
1.  **Microsoft Sign-in**: The frontend initiates a login flow by calling `/api/ms-login/start`. This opens the user's system browser to handle authentication, while the frontend polls the `/api/accounts` endpoint until the new account is detected.
2.  **IMAP Integration**: For non-Microsoft providers, the frontend provides a form to collect email, app passwords, and server settings. It includes a "Paste all settings" feature that parses unstructured text to extract IMAP/SMTP details.
3.  **Credential Retrieval**: The application can trigger a backend search for existing credentials in the OS Keychain or Windows Credential Manager via the `useSavedPassword` function.

Sources: [mailmaster/static/app.js:175-191](mailmaster/static/app.js#L175-L191), [mailmaster/static/app.js:143-162](mailmaster/static/app.js#L143-L162), [mailmaster/static/app.js:56-82](mailmaster/static/app.js#L56-L82)

### IMAP Preset Configurations
The frontend utilizes presets to simplify the setup for common providers:

| Provider | IMAP Host | IMAP Port | SMTP Host | SMTP Port |
| :--- | :--- | :--- | :--- | :--- |
| Gmail | imap.gmail.com | 993 | smtp.gmail.com | 465 |
| iCloud | imap.mail.me.com | 993 | smtp.mail.me.com | 587 |
| Yahoo | imap.mail.yahoo.com | 993 | smtp.mail.yahoo.com | 465 |

Sources: [mailmaster/static/app.js:4-9](mailmaster/static/app.js#L4-L9), [mailmaster/app.py:270-273](mailmaster/app.py#L270-L273)

## Email Processing and Bulk Actions

The application organizes logic for manipulating email items through specialized API wrappers.

### Deletion Logic
The `del(ids)` function manages both soft deletes (moving to "Deleted Mail") and permanent removals. If the `permanent` checkbox is checked or if the items are already in the "Deleted Mail" category, the application prompts the user for a final confirmation before calling the `/api/delete` endpoint.

Sources: [mailmaster/static/app.js:336-346](mailmaster/static/app.js#L336-L346)

### Unsubscribe System
The frontend identifies three methods for unsubscribing based on email headers: `one-click`, `email`, and `link`.

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant JS as Frontend Controller
    participant API as Backend API
    UI->>JS: Click Unsubscribe
    JS->>JS: Check m.unsubscribe type
    alt Type is link
        JS->>API: POST /api/unsubscribe
        API-->>JS: {status: "open_link", url: "..."}
        JS->>UI: Open External Browser
    else Type is one-click or email
        JS->>API: POST /api/unsubscribe
        API-->>JS: {status: "done", message: "..."}
        JS->>UI: Show Toast Notification
    end
```

Sources: [mailmaster/static/app.js:364-375](mailmaster/static/app.js#L364-L375), [mailmaster/static/app.js:408-417](mailmaster/static/app.js#L408-L417)

## Platform Integration

MailMaster utilizes `pywebview` to bridge the JavaScript frontend with the host operating system, particularly for clipboard and window management.

### Desktop API Bridge
The `inAppWindow()` helper checks for the presence of `window.pywebview`. This allows the frontend to use native Python methods for reading and writing to the clipboard, bypassing browser security restrictions that often block `navigator.clipboard`.

| Function | Purpose | Platform Logic |
| :--- | :--- | :--- |
| `readClipboard` | Reads text from system clipboard | Uses `pbpaste` (macOS) or PowerShell (Windows) via Python |
| `writeClipboard` | Writes text to system clipboard | Uses `pbcopy` (macOS) or `clip` (Windows) via Python |
| `openExternal` | Opens URLs in default browser | Calls `/api/open-url` to prevent rendering sites in-app |

Sources: [mailmaster/static/app.js:30-49](mailmaster/static/app.js#L30-L49), [mailmaster/desktop.py:38-65](mailmaster/desktop.py#L38-L65)

### Keyboard Event Handling
On macOS, the frontend intercepts `Cmd+V`, `Cmd+C`, `Cmd+X`, and `Cmd+A` within the app window. It manually processes these shortcuts to ensure they function correctly inside the native web view, which otherwise might suppress these standard system commands.
Sources: [mailmaster/static/app.js:56-72](mailmaster/static/app.js#L56-L72)

## Summary

The frontend application logic serves as a robust orchestrator that manages state, user interactions, and cross-platform desktop integration. By leveraging a centralized state object and a bridge to native Python APIs, it provides a seamless desktop experience for managing complex email workflows across multiple providers while ensuring data remains strictly local.

Sources: [README.md:16-16](README.md#L16), [mailmaster/static/app.js:1-10](mailmaster/static/app.js#L1-L10)
