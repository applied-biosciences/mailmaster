---
title: "Main Dashboard UI"
wiki_page_id: "page-dashboard-ui"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/templates/index.html](mailmaster/templates/index.html)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/static/style.css](mailmaster/static/style.css)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/classifier.py](mailmaster/classifier.py)
- [mailmaster/desktop.py](mailmaster/desktop.py)
- [README.md](README.md)
</details>

# Main Dashboard UI

The Main Dashboard UI provides a centralized interface for managing multiple email accounts, including Outlook, Gmail, and various IMAP providers. It consolidates messages into categorized views, allows for bulk actions such as deletion and unsubscription, and manages account-specific configurations. The UI is delivered as a local web application, typically served at `http://localhost:3500`, and can be rendered within a native desktop window or a standard web browser.

Sources: [README.md:9-16](README.md#L9-L16), [mailmaster/app.py:11-13](mailmaster/app.py#L11-L13), [mailmaster/desktop.py:108-124](mailmaster/desktop.py#L108-L124)

## Layout and Components

The dashboard follows a standard header-main-footer structure, utilizing CSS Grid and Flexbox for a responsive, single-page application experience.

### Header and Global Navigation
The header contains the application branding, version info, and global controls.
*  **Account Filter**: A dropdown to switch between "All accounts" or a specific connected account.
*  **Global Actions**: Buttons for "Refresh", "Settings", and "Accounts" management.

Sources: [mailmaster/templates/index.html:19-28](mailmaster/templates/index.html#L19-L28), [mailmaster/static/app.js:237-241](mailmaster/static/app.js#L237-L241)

### Category Cards
The dashboard displays eight category cards that act as the primary navigation for filtering mail. Each card shows a message count and corresponds to a classification rule.

| Category | Description | Source |
| :--- | :--- | :--- |
| **Priority** | High importance, flagged, or personal emails. | [mailmaster/classifier.py:5-52](mailmaster/classifier.py#L5-L52) |
| **Transactions** | Receipts, invoices, and shipping updates. | [mailmaster/classifier.py:9-14](mailmaster/classifier.py#L9-L14) |
| **Updates** | Security alerts, notifications, and account reminders. | [mailmaster/classifier.py:20-24](mailmaster/classifier.py#L20-L24) |
| **Promotions** | Sales, discounts, and marketing offers. | [mailmaster/classifier.py:15-19](mailmaster/classifier.py#L15-L19) |
| **Mailing List** | Newsletters and list-based communications. | [mailmaster/classifier.py:59-60](mailmaster/classifier.py#L59-L60) |
| **Unclassified** | Automated emails matching no other specific rules. | [mailmaster/classifier.py:65-66](mailmaster/classifier.py#L65-L66) |
| **Junk** | Emails found in the provider's Spam/Junk folder. | [mailmaster/classifier.py:46-47](mailmaster/classifier.py#L46-L47) |
| **Deleted Mail** | Messages currently in the Trash/Deleted Items folder. | [mailmaster/classifier.py:44-45](mailmaster/classifier.py#L44-L45) |

Sources: [mailmaster/templates/index.html:32](mailmaster/templates/index.html#L32), [mailmaster/static/app.js:255-259](mailmaster/static/app.js#L255-L259), [mailmaster/classifier.py:5](mailmaster/classifier.py#L5)

### Toolbar and Search
The toolbar provides context-sensitive actions for the currently active category:
*  **Selection**: "Select all" checkbox and individual message checkboxes.
*  **Search**: Real-time filtering by sender or subject.
*  **Grouping**: "Group by sender" toggle to collapse the list view.
*  **Bulk Actions**: "Unsubscribe" and "Delete" (with a "Delete permanently" option).

Sources: [mailmaster/templates/index.html:34-44](mailmaster/templates/index.html#L34-L44), [mailmaster/static/app.js:275-296](mailmaster/static/app.js#L275-L296)

## Data Flow and API Interaction

The UI maintains a local `state` object and synchronizes with the Python backend via a JSON API.

```mermaid
sequenceDiagram
    participant UI as Browser / WebView
    participant App as Flask Server (app.py)
    participant Store as In-Memory Store
    participant Prov as Email Provider (IMAP/MS)

    UI->>App: GET /api/summary?refresh=1
    App->>Prov: Fetch messages (Parallel)
    Prov-->>App: Raw message data
    App->>App: classify(message)
    App->>Store: Clear and Update Store
    Store-->>App: Data populated
    App-->>UI: JSON Summary (items, categories, accounts)
    UI->>UI: render() updated state
```

The application uses `fetch` for all API calls, including a custom `X-MailMaster` header to prevent CSRF attacks from external websites.

Sources: [mailmaster/static/app.js:2-6](mailmaster/static/app.js#L2-L6), [mailmaster/app.py:44-51](mailmaster/app.py#L44-L51), [mailmaster/static/app.js:77-81](mailmaster/static/app.js#L77-L81)

## Key Logic and Features

### Grouping and Rendering
The dashboard supports two primary list rendering modes: standard and grouped. In "Group by sender" mode, the UI aggregates messages by `fromAddress`, displaying the sender's name and the count of messages.

Sources: [mailmaster/static/app.js:263-274](mailmaster/static/app.js#L263-L274)

### Delete and Unsubscribe Flow
The UI implements custom modal dialogs for critical actions, as native browser `confirm()` and `alert()` calls are often restricted in desktop webview environments.

```mermaid
flowchart TD
    Start[User Clicks Unsubscribe] --> Check[Bulk or Single?]
    Check -- Single --> Modal[Show Single Unsub Modal]
    Check -- Bulk --> BulkModal[Show Bulk Unsub Modal]
    Modal --> Confirm{Confirm?}
    BulkModal --> Confirm
    Confirm -- Yes --> API[POST /api/unsubscribe]
    API --> Res[Process Results]
    Res --> Apply[Update UI State via applyChanges]
    Apply --> Toast[Show Toast Notification]
```

Sources: [mailmaster/static/app.js:336-400](mailmaster/static/app.js#L336-L400), [mailmaster/templates/index.html:48-58](mailmaster/templates/index.html#L48-L58)

### Account Management UI
The Account modal allows users to add different providers. For Microsoft/Outlook, the UI triggers a backend flow that opens the user's default system browser to reuse existing sessions. For IMAP providers (Gmail, iCloud, Yahoo), a form is presented with specific "App Password" instructions and "Paste all settings" functionality.

Sources: [mailmaster/templates/index.html:61-102](mailmaster/templates/index.html#L61-L102), [mailmaster/static/app.js:154-184](mailmaster/static/app.js#L154-L184)

## State Management

The frontend state is managed through a central `state` object:

```javascript
const state = { 
  data: null,      // Full response from /api/summary
  info: null,      // Account/Config info from /api/accounts
  active: "Priority", // Current category view
  selected: new Set(), // IDs of selected messages
  pending: null    // Data for active modal operations
};
```

Sources: [mailmaster/static/app.js:2](mailmaster/static/app.js#L2)

## Summary

The Main Dashboard UI acts as a thin, highly interactive client for the MailMaster backend. It focuses on rapid sorting and cleanup by providing categorized views, sender-based grouping, and integrated unsubscription tools. By running locally and utilizing system-level components like the macOS Keychain or Windows Credential Manager via the backend, it maintains user privacy while offering a desktop-native feel.

Sources: [README.md:18-20](README.md#L18-L20), [mailmaster/static/app.js:462-463](mailmaster/static/app.js#L462-L463)
