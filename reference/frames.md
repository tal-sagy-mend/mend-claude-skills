# Reference Frames

Three Mend Platform UI screenshots that seeded this design system. The originals were inline image attachments and don't persist on disk, so each frame is described in detail below — enough to reconstruct the patterns or compare against new mocks.

**Color values in this document have been verified against the wss-app-fe source code (`/src/theme/palette.ts`).**

---

## Frame 1 — Search Findings page (in-app, BETA)

**URL pattern:** `/findings` (or similar)
**State:** Filter applied — Severity = Critical

### Overall layout

Full-width page with the standard Mend chrome on top. Below the chrome: H1 page title, then a left sidebar (Findings BETA / Dependencies / Code / Containers), then the main content (filter chips + data table), and a vertical "Columns" tab on the right edge.

### Chrome

- App bar (primary blue `#073C8C`, ~56px tall): Mend logo (left) → organization selector → nav items (Dashboards / Applications / Projects / Findings / Scans / Reports / Workflows / Forge) → help icon, notifications icon, avatar circle (right)
- Active nav item has a darker bg highlight, not a bottom border
- All nav items show a FontAwesome icon next to the label

### Page header

- H1 "Search Findings" — `text.primary` `#232F3E`, ~24–28px (`typography.h5` or `subtitle1`), weight 600

### Left sidebar

- White bg, narrow column
- Active item ("Findings") has a left accent border in `primary.main` (`#073C8C`) + a small `Chip color="warning"` BETA badge
- Other items are plain `text.secondary` (`#71767C`) text

### Main content

- Search instruction text in `text.secondary`
- Toggle: "Finding | Element" segmented control (active item has `action.hover` bg `#DBE8F8`)
- Search input with FontAwesome magnifier icon, 34px height
- Filter chip row: chips using the `Chip` component — inactive use `color="default"`, active filters use `color="enabled"` (white bg, primary border)
- Severity chip in table: `SeverityChip` component — colored initial (H/M/L) + white CVSS score, 60px wide, `borders.primary`

### Severity colors in use (from palette.ts)

- Critical: `#A72461` (bg), white text
- High: `#F73C57` (bg), white text
- Medium: `#F09C4F` (bg), white text
- Low: `#F6BC35` (bg), white text

### Pagination

- Bottom: "Rows per page" select + row count + navigation arrows
- Right edge: vertical "Columns" sidebar tab

### What this frame establishes

- The full chrome (app bar with `primary.main` bg, org selector, nav with FA icons, right cluster)
- The Mend filter chip pattern using the `Chip` component with `enabled`/`default` colors
- The `SeverityChip` paired-cell pattern
- The `Chip color="warning"` BETA badge for new features

---

## Frame 2 — Remediation Overview (PDF report, exported)

**Surface:** Static PDF export, not interactive
**Header:** "Organization: SmartCode | Date Range: 08/01/24 - 08/31/24 | Created By: Peter Quill"

### Sections (top to bottom)

#### 1. Overview

- Three stat tiles in a row: Applications / Projects / Scans
- Each tile: bold title (`typography.subtitle2`), big number (`typography.h4` 32px), then "↑ N in last 180 days" delta
- Tile: `1px solid #CBD0D2` border (`borders.primary`), 4px radius, white bg

#### 2. Remediation Overview

- Subsection card "Total Cumulative Findings by Remediation Status"
- "2.1K Total Findings" headline in `text.primary`
- Three legend pills: dot + label + count
  - Remediations: `#007C5D` (dark green)
  - Suppressions: `#28B694` (medium green)
  - Open Findings: `#C7E2E4` (light blue-green)
- Below: thick stacked progress bar with the same three colors

#### 3. Remediation Analysis

- Finding Reduction: 30% (28K Findings)
- Mean Time to Remediate: 6 Days
- Uses `typography.largeIndicator` (16px, weight 700) for the big numbers

#### 4. Total Findings vs. Remediations (stacked bar chart)

- X-axis: Oct '23 → Mar '24
- Three stacks per month using the value dashboard palette:
  - Remediations: `#007C5D`
  - Suppressions: `#28B694`
  - Open Findings: `#C7E2E4`
- Use `theme.palette.valueDashboard` colors for this chart

#### 5. Time to Remediate (stacked bar chart, data visualization palette)

- X-axis: Oct '23 → Mar '24
- Multi-step blue ladder from `theme.palette.dataVisualization`:
  - 15 days: `#0E368C` (dv1, darkest)
  - 30 days: `#2661C6` (dv3)
  - 60 days: `#3B86F8` (dv6)
  - 90 days: `#78AEFF` (dv8)
  - 90+ days: `#D8E8FF` (dv10, lightest)

#### 6. Bottom data table

- Columns: label / monthly dates
- Each row label has a 3px-wide colored vertical bar on its left, matching the chart legend
- Numeric cells show "430 (39%)" — number in `text.primary`, percentage in `text.secondary`
- Table uses ag-Grid styling conventions

### What this frame establishes

- The PDF/report stat tile (big number + arrow delta)
- The `valueDashboard` palette for remediation status charts
- The `dataVisualization` palette for time-to-remediate charts
- The dense data table with category-bar accents on row labels

---

## Frame 3 — Remediation Overview dashboard (in-app, interactive)

Same content as Frame 2, but the live in-app version.

### Top of page

Filter chip bar — `AppliedFiltersChips` component — chips for Timeframe, Severity, Scan Engine, Scope + "Clear all" text button

### Section: Overview

- H2 "Overview" with FontAwesome `faCircleInfo` info icon in `text.secondary`
- Three stat tiles (more horizontal than PDF): small FA icon + big number + "37 in selected timeframe" subtext in `text.secondary`

### Section: Remediation Overview

- Two `Card` components side by side:
  - **Total Cumulative Findings by Remediation Status** (left): legend pills + stacked progress bar
  - **Remediation Analysis** (right): two mini stat tiles

### Section: Total Findings vs. Remediations

- `Card` with `section-title` header bar inside (gray `new_grey[50]` bg row with title + info icon)
- Top-right of card: toggle group — `Chip` components for "Severity | Remediations | Suppressions | Open Findings | Off"
- Active toggle chip: `color="selected"` (dark primary bg, white text)
- Inactive toggle chip: `color="default"`
- Stacked bar chart, `valueDashboard` palette

### Section: Time to Remediate

- Same `Card` structure
- Stacked bar chart using `dataVisualization` palette (dv1–dv10)
- Below: legend row with colored dots (matching chart colors)
- Below: dense ag-Grid data table from Frame 2

### What this frame establishes

- The in-app filter chip bar at page level using `AppliedFiltersChips`
- The section title bar pattern (gray bg row inside a card framing a chart)
- The `Chip` toggle group for chart pivoting (selected vs default colors)
- That in-app and PDF surfaces share the same data and color conventions

---

## Cross-frame consistency

### What's identical across all three frames

- App bar: `primary.main` (`#073C8C`) bg, Mend logo, org selector, FA icon nav, avatar
- Filter chip pattern: `Chip` component, `enabled` when active, `default` when inactive
- Color discipline: `valueDashboard` palette for remediation status, `dataVisualization` (blue) for time-based metrics, `severity` palette for findings
- FA `faCircleInfo` icons on every section/card title
- Card chrome: white bg, `borders.primary`, `shadows[2]`, 4px radius
- Typography: Noto Sans, `text.primary` `#232F3E`, `text.secondary` `#71767C`, weight 600 for titles

### What's surface-specific

| Pattern | PDF export | In-app dashboard | Findings page |
|---|---|---|---|
| Layout | Vertical stacking, larger numbers | Tighter horizontal, filter bar at page level | Sidebar + filter chips + table |
| Interactive elements | None | Toggle chips, filter chips | Filter chips, segmented control, pagination |
| SeverityChip | No | No | Yes (CVSS scores) |
| Section title bar | No | Yes (inside cards) | No |
| ag-Grid table | Simplified | Full interactive | Full interactive |

If a new mock includes the correct `primary.main` app bar, Noto Sans font, `borders.primary` borders, `shadows[2]` cards, and correct semantic colors — it will read as a genuine Mend Platform surface.
