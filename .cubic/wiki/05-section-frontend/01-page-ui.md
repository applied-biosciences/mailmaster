---
title: "Dashboard UI Layout"
wiki_page_id: "page-ui"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/templates/index.html](mailmaster/templates/index.html)
- [mailmaster/static/style.css](mailmaster/static/style.css)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/app.py](mailmaster/app.py)
- [mailmaster/classifier.py](mailmaster/classifier.py)
</details>

# Dashboard UI Layout

The Dashboard UI Layout provides a unified interface for managing multiple email accounts, including Outlook, Gmail, and IMAP providers. It organizes emails into specific categories such as Priority, Transactions, and Mailing Lists to streamline inbox cleanup and subscription management.

The interface consists of a sticky top header, a category-based navigation section (Cards), a functional toolbar for bulk actions, and a primary scrollable list for email items. The layout adjusts to different screen sizes using CSS media queries and utilizes a centralized state object in JavaScript to manage data synchronization with the local Flask server.

Sources: [mailmaster/templates/index.html:1-35](mailmaster/templates/index.html#L1-L35), [mailmaster/static/app.js:1-5](mailmaster/static/app.js#L1-L5), [mailmaster/app.py:1-15](mailmaster/app.py#L1-L15), [README.md](README.md)

## UI Component Architecture

The dashboard is structured as a Single Page Application (SPA) where the `index.html` file defines the skeleton and `app.js` dynamically populates components based on data from the `/api/summary` endpoint.

### Application Shell
The shell includes the main navigation and action areas:
*  **Header (`.top`):** Contains the brand logo, version info, and global controls like Account filtering and Refresh.
*  **Category Cards (`#cards`):** Displays eight automated categories with real-time email counts.
*  **Toolbar:** Houses search, selection, and primary action buttons (Delete, Unsubscribe).
*  **Email List (`#list`):** Renders individual email rows or grouped sender views.

```mermaid
flowchart TD
    Header[Header: Global Filters/Actions]
    Cards[Category Cards: Navigation]
    Toolbar[Toolbar: Search/Bulk Actions]
    List[Email List: Data Display]
    Modals[Modals: Account/Settings/Confirm]

    subgraph Main_App[Main Application Container]
    Header --> Cards
    Cards --> Toolbar
    Toolbar --> List
    end
    
    Main_App -.-> Modals
```

Sources: [mailmaster/templates/index.html:16-41](mailmaster/templates/index.html#L16-L41), [mailmaster/static/style.css:26-38](mailmaster/static/style.css#L26-L38), [mailmaster/static/app.js:235-255](mailmaster/static/app.js#L235-L255)

## Navigation and Classification

The dashboard uses a "Category Card" system for navigation. The `classifier.py` module defines eight distinct categories that the UI renders as interactive cards.

| Category | CSS Variable | Description |
| :--- | :--- | :--- |
| Priority | `--Priority` | Important emails or those from specific people. |
| Transactions | `--Transactions` | Receipts, invoices, and shipping updates. |
| Updates | `--Updates` | Security alerts, notifications, and reminders. |
| Promotions | `--Promotions` | Sales, coupons, and marketing offers. |
| Mailing List | `--MailingList` | Newsletters and list emails with unsubscribe headers. |
| Unclassified | `--Unclassified` | Automated emails with no clear topic. |
| Junk | `--Junk` | Emails found in Spam/Junk folders. |
| Deleted Mail | `--DeletedMail` | Emails currently in Trash/Deleted Items. |

Sources: [mailmaster/classifier.py:7-35](mailmaster/classifier.py#L7-L35), [mailmaster/static/style.css:1-7](mailmaster/static/style.css#L1-L7), [mailmaster/static/app.js:235-240](mailmaster/static/app.js#L235-L240)

## Component Logic and Data Flow

The frontend maintains a `state` object that tracks the active category, selected email IDs, and current mailbox data. When a user interacts with the UI, `app.js` triggers API calls and updates this local state before re-rendering the relevant DOM elements.

```mermaid
sequenceDiagram
    participant User as "User Interface"
    participant JS as "app.js (State)"
    participant API as "app.py (Flask API)"
    
    User->>JS: Click Category Card
    JS->>JS: Update state.active
    JS->>User: Re-render list filtered by category
    
    User->>JS: Click Refresh
    JS->>API: GET /api/summary?refresh=1
    API-->>JS: JSON (accounts, items, categories)
    JS->>JS: Update state.data
    JS->>User: Update UI counters and rows
```

Sources: [mailmaster/static/app.js:2-5](mailmaster/static/app.js#L2-L5), [mailmaster/static/app.js:216-234](mailmaster/static/app.js#L216-L234), [mailmaster/app.py:270-276](mailmaster/app.py#L270-L276)

## Bulk Actions and Grouping

The toolbar facilitates batch processing of emails. A key feature is the "Group by sender" toggle, which transforms the flat email list into a sender-aggregated view.

### Grouping Logic
When `groupBy` is checked, the `render()` function in `app.js` organizes items by `fromAddress`. This allows users to:
1.  See the count of emails per sender within the active category.
2.  Perform bulk deletion of all emails from a specific sender.
3.  Unsubscribe from a sender across all their messages.

### Unsubscribe Modal
The unsubscribe system handles three methods: "one-click", "email", and "link". The UI displays a modal to confirm the action and offers an option to delete all previous emails from that sender concurrently.

```mermaid
flowchart TD
    Select[User selects emails] --> ToolbarUpdate[Toolbar enables Delete/Unsubscribe]
    ToolbarUpdate --> UnsubClick[Click Unsubscribe]
    UnsubClick --> Modal[Display Unsubscribe Modal]
    Modal --> Options{Delete all?}
    Options -- Yes --> API_Unsub[POST /api/unsubscribe with deleteAll=true]
    Options -- No --> API_Unsub[POST /api/unsubscribe with deleteAll=false]
    API_Unsub --> Toast[Show Result Toast]
```

Sources: [mailmaster/static/app.js:254-280](mailmaster/static/app.js#L254-L280), [mailmaster/static/app.js:315-334](mailmaster/static/app.js#L315-L334), [mailmaster/templates/index.html:44-53](mailmaster/templates/index.html#L44-L53)

## Responsive Design Implementation

The layout uses a flexible grid system defined in `style.css` to accommodate mobile and desktop views.

*  **Desktop:** The categories (`.cards`) are displayed in an 8-column grid. The email rows (`.row`) use a 4-column grid layout: `28px` (checkbox), `210px` (sender), `1fr` (body), and `auto` (meta/date).
*  **Mobile (< 800px):** The category grid collapses to 3 or 4 columns. Email rows shift to a 2-column layout where the message body and metadata wrap below the sender information to maintain readability on narrow screens.

Sources: [mailmaster/static/style.css:48-68](mailmaster/static/style.css#L48-L68), [mailmaster/static/style.css:76-80](mailmaster/static/style.css#L76-L80), [mailmaster/static/style.css:102-110](mailmaster/static/style.css#L102-L110)

## Summary

The Dashboard UI Layout serves as the central hub for MailMaster's cleanup operations. By combining automated classification with powerful bulk actions like sender grouping and multi-account filtering, it provides a high-density, actionable view of user mailboxes. All UI interactions are protected by a local server guard that ensures commands only originate from the authenticated MailMaster window.

Sources: [mailmaster/app.py:34-42](mailmaster/app.py#L34-L42), [README.md](README.md)
