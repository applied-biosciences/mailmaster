---
title: "Theming and Categorical Styling"
wiki_page_id: "page-theme"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/static/style.css](mailmaster/static/style.css)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/templates/index.html](mailmaster/templates/index.html)
- [mailmaster/classifier.py](mailmaster/classifier.py)
- [mailmaster/app.py](mailmaster/app.py)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# Theming and Categorical Styling

Theming and Categorical Styling in MailMaster defines the visual presentation of email categories and account identifiers. The system uses a centralized set of CSS variables and JavaScript constants to ensure consistent color-coding across category cards, email badges, and the primary application interface.

This module ensures that every sorted email is visually associated with its specific category (e.g., Priority, Transactions) and its source account. The styling logic integrates backend classification results with frontend CSS custom properties to provide a cohesive user experience.

## Categorical Color System

MailMaster assigns specific hexadecimal colors to each email category. These colors are defined as CSS custom properties in the root selector to allow for easy updates and consistent application across different UI components.

### Category Color Mapping

The following table details the primary categories and their associated color values:

| Category | CSS Variable | Hex Color | Description |
| :--- | :--- | :--- | :--- |
| Priority | `--Priority` | `#2453d4` | Primary focus emails |
| Transactions | `--Transactions` | `#1a8a5a` | Receipts and orders |
| Updates | `--Updates` | `#7a4fd0` | Account notifications |
| Promotions | `--Promotions` | `#d4781c` | Marketing and deals |
| Mailing List | `--MailingList` | `#1f8fa8` | Newsletters |
| Junk | `--Junk` | `#8a8f99` | Spam folder content |
| Deleted Mail | `--DeletedMail` | `#5b6270` | Trash/Bin content |
| Unclassified | `--Unclassified` | `#a0785a` | Automated emails with no rule match |

Sources: [mailmaster/static/style.css:4-8](mailmaster/static/style.css#L4-L8), [mailmaster/static/style.css:88](mailmaster/static/style.css#L88), [mailmaster/static/style.css:98](mailmaster/static/style.css#L98), [mailmaster/classifier.py:7](mailmaster/classifier.py#L7)

### Component Styling Logic

Category styling is applied dynamically to "cards" in the main interface. Each card uses the `--c` custom property, which is mapped to the corresponding category variable.

```mermaid
flowchart TD
    A[classifier.py] -- Returns Category --> B[app.py]
    B -- JSON Summary --> C[app.js]
    C -- Sets data-cat & --c --> D[index.html Card]
    D -- CSS var --c --> E[style.css Border-Top Color]
```

The application uses the `cssVar(c)` function in JavaScript to transform a category name into a CSS variable reference by removing spaces. For example, "Mailing List" becomes `var(--MailingList)`.
Sources: [mailmaster/static/app.js:12](mailmaster/static/app.js#L12), [mailmaster/static/app.js:154-157](mailmaster/static/app.js#L154-L157), [mailmaster/static/style.css:29-33](mailmaster/static/style.css#L29-L33)

## Account Visualization

When multiple email accounts are connected, MailMaster uses a separate color palette to distinguish them. These colors are applied to account badges next to email subjects.

### Account Color Palette
The system cycles through a predefined array of seven colors for accounts:
1. `#2453d4` (Blue)
2. `#d93025` (Red)
3. `#1a8a5a` (Green)
4. `#7a4fd0` (Purple)
5. `#d4781c` (Orange)
6. `#1f8fa8` (Teal)
7. `#b0307a` (Pink)

Sources: [mailmaster/static/app.js:3](mailmaster/static/app.js#L3), [mailmaster/static/app.js:94-97](mailmaster/static/app.js#L94-L97)

### Account Badge Implementation
The `accColor(id)` function determines the color for an account by finding its index in the account list and using the modulo operator against the `ACC_COLORS` array length.

```javascript
function accColor(id) {
  const i = (state.data?.accounts || []).findIndex((a) => a.id === id);
  return ACC_COLORS[(i < 0 ? 0 : i) % ACC_COLORS.length];
}
```

Sources: [mailmaster/static/app.js:94-97](mailmaster/static/app.js#L94-L97), [mailmaster/static/app.js:168-171](mailmaster/static/app.js#L168-L171)

## Global Theming and Branding

The application's global theme underwent a transition in version 1.2 to match the new logo branding.

### Brand Gradient and Accents
The top header and branding elements utilize a specific linear gradient and primary brand color:
- **Primary Brand Color:** `#3a45f0`
- **Brand Gradient:** `linear-gradient(90deg, #12d6f5 0%, #1f6bff 45%, #6a2cf5 80%, #c04cf2 100%)`

The `top` header class uses an `::after` pseudo-element to display this gradient as a 3px border at the bottom of the navigation bar.
Sources: [mailmaster/static/style.css:93-97](mailmaster/static/style.css#L93-L97), [CHANGELOG.md:46](CHANGELOG.md#L46)

### UI State Styling
The CSS defines specific classes for feedback and interaction states:

| Class | Property | Purpose |
| :--- | :--- | :--- |
| `.primary` | `background: var(--brand)` | Main action buttons |
| `.danger` | `background: var(--danger)` | Delete and destructive actions |
| `.unread` | `font-weight: 700` | Unread email subject styling |
| `.active` | `box-shadow: 0 0 0 2px var(--c)` | Selected category card highlight |

Sources: [mailmaster/static/style.css:12-14](mailmaster/static/style.css#L12-L14), [mailmaster/static/style.css:32](mailmaster/static/style.css#L32), [mailmaster/static/style.css:48](mailmaster/static/style.css#L48)

## Summary of Visual Architecture

Theming in MailMaster is structured to separate data classification from visual representation.

```mermaid
sequenceDiagram
    participant C as Classifier
    participant S as Server (app.py)
    participant F as Frontend (app.js)
    participant CSS as Stylesheet
    
    C->>S: Classify Email (e.g. "Transactions")
    S->>F: Send Items JSON
    F->>CSS: Apply --c: var(--Transactions)
    CSS->>F: Render Color #1a8a5a
```

This architecture allows the system to remain flexible. Tuning the classification rules in `classifier.py` automatically updates the visual distribution of emails in the frontend without requiring CSS changes.
Sources: [mailmaster/classifier.py:53-85](mailmaster/classifier.py#L53-L85), [mailmaster/static/app.js:154-157](mailmaster/static/app.js#L154-L157)
