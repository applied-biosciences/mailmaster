---
title: "Theming and CSS"
wiki_page_id: "page-theming"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [mailmaster/static/style.css](mailmaster/static/style.css)
- [mailmaster/static/app.js](mailmaster/static/app.js)
- [mailmaster/templates/index.html](mailmaster/templates/index.html)
- [mailmaster/classifier.py](mailmaster/classifier.py)
- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# Theming and CSS

The MailMaster interface uses a modern, card-based design implemented via standard CSS3 and vanilla JavaScript. It prioritizes clarity through a categorical color system that helps you distinguish between different types of emails such as transactions, promotions, and priority messages. The visual theme utilizes a blue-to-violet gradient for branding and specific color coding for each email category defined in the system.

Sources: [mailmaster/static/style.css:1-10](mailmaster/static/style.css#L1-L10), [mailmaster/static/app.js:3-8](mailmaster/static/app.js#L3-L8), [CHANGELOG.md:43-46](CHANGELOG.md#L43-L46)

## Core Visual Framework

The system defines its visual identity through CSS Custom Properties (variables) in the `:root` selector. This allows for consistent application of background colors, panel surfaces, and typography across the entire application.

### Global Design Variables

| Variable | Usage | Hex Value |
| :--- | :--- | :--- |
| `--bg` | Application background | `#f6f7f9` |
| `--panel` | Card and modal surfaces | `#fff` |
| `--ink` | Primary text color | `#1d2330` |
| `--muted` | Secondary/Hint text | `#6b7385` |
| `--brand` | Primary action/brand color | `#3a45f0` |
| `--danger` | Destructive actions (Delete) | `#c8372d` |

Sources: [mailmaster/static/style.css:1-5](mailmaster/static/style.css#L1-L5), [mailmaster/static/style.css:91-92](mailmaster/static/style.css#L91-L92)

### Brand Identity
The application branding utilizes a multi-color gradient in the header and logo. The `--brand-grad` variable defines a linear gradient spanning from cyan (`#12d6f5`) to violet (`#c04cf2`).

```mermaid
flowchart TD
    A[Root Variables] --> B[Color Palettes]
    A --> C[Branding]
    B --> D[Structural: bg, panel, ink]
    B --> E[Categorical: Priority, Junk, etc.]
    C --> F[Brand Gradient]
    C --> G[Accent Colors]
```

The diagram shows how the CSS variable structure flows from global root definitions to specific categorical and structural applications.
Sources: [mailmaster/static/style.css:91-94](mailmaster/static/style.css#L91-L94)

## Categorical Color System

MailMaster assigns unique colors to email categories. These colors are applied to category cards and account badges in the mail list. The `classifier.py` module defines the categories, while `style.css` provides the visual mapping.

### Category Color Mapping

| Category | CSS Variable | Color Hex |
| :--- | :--- | :--- |
| Priority | `--Priority` | `#2453d4` |
| Transactions | `--Transactions` | `#1a8a5a` |
| Updates | `--Updates` | `#7a4fd0` |
| Promotions | `--Promotions` | `#d4781c` |
| Mailing List | `--MailingList` | `#1f8fa8` |
| Unclassified | `--Unclassified` | `#a0785a` |
| Junk | `--Junk` | `#8a8f99` |
| Deleted Mail | `--DeletedMail` | `#5b6270` |

Sources: [mailmaster/static/style.css:4-6](mailmaster/static/style.css#L4-L6), [mailmaster/static/style.css:84](mailmaster/static/style.css#L84), [mailmaster/static/style.css:100](mailmaster/static/style.css#L100), [mailmaster/classifier.py:6](mailmaster/classifier.py#L6)

### Dynamic Color Application
The `app.js` file contains a helper function `cssVar(c)` that converts a category name into a CSS variable reference. This is used when rendering the category cards to set the `border-top` and shadow colors dynamically.
Sources: [mailmaster/static/app.js:12](mailmaster/static/app.js#L12), [mailmaster/static/app.js:203-206](mailmaster/static/app.js#L203-L206)

## UI Components and Layout

The application follows a responsive grid layout. The primary container uses `max-width: 1100px` and centers itself on the screen.

### Layout Structure
- **Header (`.top`)**: A sticky navigation bar containing the brand logo, account filters, and action buttons. It features a 3px gradient bottom border.
- **Cards (`.cards`)**: A grid container for category selectors. It adjusts from 8 columns on large screens to 4 columns on medium screens and 3 columns on small screens.
- **Mail List (`.list`)**: A panel containing rows for individual emails.
- **Toolbar (`.toolbar`)**: A flexible container for bulk actions like "Select all", searching, and "Delete".

Sources: [mailmaster/static/style.css:15-18](mailmaster/static/style.css#L15-L18), [mailmaster/static/style.css:25-30](mailmaster/static/style.css#L25-L30), [mailmaster/static/style.css:101-105](mailmaster/static/style.css#L101-L105)

### Responsive Grid Flow

```mermaid
graph TD
    Screen[Screen Size] --> Large[>1100px: 8 Columns]
    Screen --> Medium[>800px: 4 Columns]
    Screen --> Small[<800px: 3 Columns]
    Large --> Layout[Grid: cards]
    Medium --> Layout
    Small --> Layout
```

This diagram illustrates the responsive behavior of the category card grid based on viewport breakpoints defined in the media queries.
Sources: [mailmaster/static/style.css:76-80](mailmaster/static/style.css#L76-L80), [mailmaster/static/style.css:87](mailmaster/static/style.css#L87), [mailmaster/static/style.css:104](mailmaster/static/style.css#L104)

## Account and Badge Styling

When multiple accounts are connected, the UI differentiates them using colored badges. The system uses a predefined array of colors for these accounts.

### Account Badge Logic
The `ACC_COLORS` constant in `app.js` defines seven distinct colors:
`["#2453d4", "#d93025", "#1a8a5a", "#7a4fd0", "#d4781c", "#1f8fa8", "#b0307a"]`.

The `accColor(id)` function calculates an index based on the account's position in the list and applies the color via a CSS variable `--ac` to the `.acct` class.
Sources: [mailmaster/static/app.js:3](mailmaster/static/app.js#L3), [mailmaster/static/app.js:68-71](mailmaster/static/app.js#L68-L71), [mailmaster/static/style.css:82](mailmaster/static/style.css#L82)

## Component-Specific Styling

### Buttons
Buttons use a consistent base style with 8px border radii. Specialized classes extend this:
- `.primary`: Brand blue background with white text.
- `.danger`: Red background for destructive actions.
- `.ghost`: Transparent background with border, used for secondary header actions.
- `.small`: Reduced padding (3px 9px) and font size (12px) for inline actions like "Unsubscribe".

Sources: [mailmaster/static/style.css:10-15](mailmaster/static/style.css#L10-L15)

### Modals and Overlays
The application uses a full-screen overlay (`.modal`) with a semi-transparent background (`rgba(20,25,35,.4)`). The content box (`.box`) uses a white background and 14px border radius. Toasts appear at the bottom center of the screen with a dark theme.
Sources: [mailmaster/static/style.css:69-74](mailmaster/static/style.css#L69-L74)

## Summary

Theming in MailMaster is a centralized system using CSS variables to manage both structural aesthetics and categorical data visualization. By mapping logic-derived categories to specific CSS properties, the interface provides immediate visual feedback to the user regarding the nature of their email content. The responsive design ensures this visual hierarchy remains effective across different screen dimensions.

Sources: [mailmaster/static/style.css:1-6](mailmaster/static/style.css#L1-L6), [mailmaster/static/app.js:203-207](mailmaster/static/app.js#L203-L207)
