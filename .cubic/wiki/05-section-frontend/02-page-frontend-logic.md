---
title: "Frontend JavaScript Application"
wiki_page_id: "page-frontend-logic"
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

# Frontend JavaScript Application

The Frontend JavaScript Application manages the user interface, client-side state, and asynchronous communication for MailMaster. It functions as a Single Page Application (SPA) that runs either within a native desktop window provided by `pywebview` or in a standard web browser. The application provides interfaces for email categorization, account management, and bulk actions like deletion and unsubscription.

Sources: [mailmaster/static/app.js:1-2](mailmaster/static/app.js#L1-L2), [mailmaster/desktop.py:118-132](mailmaster/desktop.py#L118-L132), [README.md:120-125](README.md#L120-L125)

## Core State Management

The application maintains a centralized `state` object to track loaded email data, account information, the active category, selected items, and pending operations.

| State Property | Description |
| :--- | :--- |
| `data` | The full summary of accounts and email items returned from the API. |
| `info` | Configuration info including account lists and IMAP presets. |
| `active` | The currently selected category (e.g., "Priority", "Junk"). |
| `selected` | A `Set` containing the IDs of currently checked email items. |
| `pending` | Stores IDs or bulk data for operations awaiting user confirmation. |

Sources: [mailmaster/static/app.js:2](mailmaster/static/app.js#L2), [mailmaster/static/app.js:338-340](mailmaster/static/app.js#L338-L340)

## Component Architecture and Data Flow

The frontend follows a reactive rendering pattern where user actions trigger API calls, and the subsequent responses update the global state and trigger a re-render of the UI components.

```mermaid
flowchart TD
    UI[User Interface] -->|Event Trigger| Handler[Event Handler]
    Handler -->|API Call| Backend[Flask API]
    Backend -->|JSON Response| Handler
    Handler -->|Update State| State[Global State Object]
    State -->|render| UI
    
    subgraph UI_Components [UI Components]
        Cards[Category Cards]
        Toolbar[Action Toolbar]
        List[Email List]
        Modals[Dialog Modals]
    end
```

The `render()` function is the primary entry point for updating the UI. It clears the email list and populates it based on the `active` category, `search` query, and `groupBy` setting.

Sources: [mailmaster/static/app.js:338-375](mailmaster/static/app.js#L338-L375), [mailmaster/templates/index.html:26-44](mailmaster/templates/index.html#L26-L44)

## Account Management and Authentication

The frontend supports adding two types of accounts: Microsoft (Outlook) via OAuth2 and standard IMAP (Gmail, iCloud, Yahoo, etc.).

### Microsoft Sign-in Flow
Microsoft authentication leverages the system's default browser to reuse existing sessions. The frontend polls the `/api/accounts` endpoint to detect when the authentication flow completes in the external browser.

```mermaid
sequenceDiagram
    participant JS as Frontend JS
    participant API as Local API
    participant Browser as System Browser
    participant MS as Microsoft Auth
    
    JS->>API: POST /api/ms-login/start
    API-->>JS: Success (Open URL)
    API->>Browser: Opens Auth URL
    Browser->>MS: User logs in
    MS-->>API: Callback with Token
    loop Polling
        JS->>API: GET /api/accounts
        API-->>JS: New account detected
    end
    JS->>JS: load() and refresh UI
```

Sources: [mailmaster/static/app.js:183-201](mailmaster/static/app.js#L183-L201), [mailmaster/app.py:126-150](mailmaster/app.py#L126-L150)

### IMAP Configuration
For IMAP accounts, the application provides a form that can be pre-filled using "Paste all settings" or "Use saved password." The "Use saved password" feature invokes a backend API that searches the macOS Keychain or Windows Credential Manager.

Sources: [mailmaster/static/app.js:154-180](mailmaster/static/app.js#L154-L180), [mailmaster/static/app.js:46-72](mailmaster/static/app.js#L46-L72), [mailmaster/templates/index.html:70-96](mailmaster/templates/index.html#L70-L96)

## Email Operations

The application supports single and bulk operations for deleting and unsubscribing.

### Unsubscribe Logic
Unsubscription methods vary based on the email headers: `one-click`, `email`, or `link`. The frontend determines the method and displays a confirmation modal with the option to also delete all messages from that sender.

```mermaid
flowchart TD
    Start[User clicks Unsubscribe] --> Check[Check Unsubscribe Method]
    Check -->|Link| Link[Show 'Confirm on site' button]
    Check -->|Email/One-Click| Internal[Process via API]
    Internal --> Success[Update UI and remove local items]
```

Sources: [mailmaster/static/app.js:402-452](mailmaster/static/app.js#L402-L452), [mailmaster/app.py:311-344](mailmaster/app.py#L311-L344)

### Bulk Deletion
When items are deleted, the frontend sends the IDs to the `/api/delete` endpoint. If the `permanent` checkbox is selected, items are removed from the server; otherwise, they are moved to the "Deleted Mail" folder.

Sources: [mailmaster/static/app.js:382-393](mailmaster/static/app.js#L382-L393), [mailmaster/static/app.js:395-400](mailmaster/static/app.js#L395-L400)

## Desktop Integration and Clipboard

When running in the desktop window, the application uses a custom `pywebview` API to handle clipboard operations and open external URLs. This bypasses security restrictions found in standard web views.

```javascript
// Example of cross-platform clipboard handling in app.js
async function readClipboard() {
  if (inAppWindow() && window.pywebview.api.read_clipboard) 
    return (await window.pywebview.api.read_clipboard()) || "";
  try { return await navigator.clipboard.readText(); }
  catch (e) { /* fallback toast message */ }
}
```

Sources: [mailmaster/static/app.js:34-44](mailmaster/static/app.js#L34-L44), [mailmaster/desktop.py:40-67](mailmaster/desktop.py#L40-L67)

## API Endpoint Reference

The frontend interacts with several key API endpoints managed by the Python backend.

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/api/summary` | GET | Fetches all accounts, categories, and email items. |
| `/api/accounts` | GET | Retrieves current accounts and IMAP presets. |
| `/api/delete` | POST | Deletes or moves specified email IDs to trash. |
| `/api/unsubscribe` | POST | Performs unsubscription for a single item. |
| `/api/settings` | POST | Saves load limits for Inbox, Junk, and Deleted folders. |
| `/api/open-url` | POST | Requests the host system to open a URL in the browser. |

Sources: [mailmaster/app.py:270-344](mailmaster/app.py#L270-L344), [mailmaster/static/app.js:101-105](mailmaster/static/app.js#L101-L105)

## Conclusion

The Frontend JavaScript Application acts as a thin client that orchestrates the MailMaster user experience. By offloading heavy processing (like email classification and IMAP/OAuth communication) to the Python backend, the frontend focuses on state synchronization, reactive UI updates, and providing a cohesive interface for managing multiple email accounts simultaneously.

Sources: [README.md:160-175](README.md#L160-L175), [mailmaster/static/app.js:522](mailmaster/static/app.js#L522)
