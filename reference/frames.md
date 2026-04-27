# Reference Frames

Three Mend Platform UI screenshots that seeded this design system. The originals were inline image attachments and don't persist on disk, so each frame is described in detail below — enough to reconstruct the patterns or compare against new mocks.

---

## Frame 1 — Search Findings page (in-app, BETA)

**URL pattern:** `/findings` (or similar)
**State:** Filter applied — Severity = Critical

### Overall layout

Full-width page with the standard Mend chrome on top. Below the chrome: H1 page title, then a left sidebar (Findings BETA / Dependencies / Code / Containers), then the main content (filter chips + data table), and a vertical "Columns" tab on the right edge.

### Chrome

- App bar (navy `#1B2942`, ~56px tall): teal circular logo (left) → SmartCode tenant pill → nav items (Dashboards / Applications / Projects / Findings / Scans / Reports / Workflows / Forge) → help icon, chat/notification icon, JL avatar circle (right)
- Active nav item ("Findings") has a darker bg highlight (`#2C3D5C`), not a bottom border
- All nav items show a small icon next to the label

### Page header

- H1 "Search Findings" — navy `#1A2942`, ~28px, weight 600

### Left sidebar

- White bg, narrow column
- Active item ("Findings") has a left blue accent border + a small amber "BETA" pill next to the label
- Other items (Dependencies / Code / Containers) are plain gray text

### Main content

- Search instruction text in gray
- Toggle: "Finding | Element" segmented control (active item has blue-tinted bg)
- Search input with magnifier icon, placeholder "Search"
- Filter chip row: `Finding ▾` / `Element ▾` / `Type ▾` / `Severity` (active blue-soft) / `Critical ▾` (active blue-soft) / `Risk Factors ▾` / `Scan Engine ▾` / `+ More Filters` (blue link) / `Reset` (blue link)
- Data table with columns: Finding / Type / Element / Application / Project / Severity / Score
  - Severity column shows the paired pill: dark maroon "Critical" + cream "9.8"
  - Score column shows the same numeric value separately

### Pagination

- Bottom: "Rows per page: 50 ▾" left, "1 - 27 of 27" + arrows right
- Right edge: vertical "Columns" sidebar tab

### What this frame established

- The full chrome (app bar layout + tenant pill + nav with icons + right cluster)
- The Mend filter chip pattern (inactive = white with gray border, active = blue-soft)
- The signature paired severity pill
- The amber BETA tag for new features

---

## Frame 2 — Remediation Overview (PDF report, exported)

**Surface:** Static PDF export, not interactive
**Header:** "Organization: SmartCode | Date Range: 08/01/24 - 08/31/24 | Created By: Peter Quill"

### Sections (top to bottom)

#### 1. Overview (with ⓘ info icon next to the section title)

- Three stat tiles in a row: Applications / Projects / Scans
- Each tile: bold title, big number (32px+), then "↑ N in last 180 days" delta
- Tile has a 1px gray border, ~8px radius, white bg

#### 2. Remediation Overview

- Subsection card "Total Cumulative Findings by Remediation Status"
- "2.1K Total Findings" headline
- Three legend pills in a row: green dot + "Remediations 1.4K" / mint dot + "Suppressions 50" / gray dot + "Open Findings 650"
- Below: a thick stacked progress bar showing the 67% / 2% / 31% split with the same three colors

#### 3. Remediation Analysis (two stat tiles side by side)

- Finding Reduction: 30% (28K Findings)
- Mean Time to Remediate: 6 Days

#### 4. Total Findings vs. Remediations (stacked bar chart)

- X-axis: Oct '23 → Mar '24
- Y-axis: 0 → 1.5K
- Three stacks per month, same green ladder
- Below the chart: a line/scatter showing "Projects" growth over the same months (2nd y-axis)

#### 5. Time to Remediate (stacked bar chart, blue ladder)

- X-axis: Oct '23 → Mar '24
- Y-axis: 0 → 2.5K
- Five blue stacks: 15 days (darkest) / 30 / 60 / 90 / 90+ days (lightest)
- Plus Suppressions (mint) and Open Findings (light gray) stacked below

#### 6. Bottom data table

- Columns: (label) / Oct '23 / Nov '23 / Dec '23 / Jan '24 / Feb '24 / Mar '24
- Rows: Total Findings / Remediations / 15 days / 30 days / 60 days / 90 days / 90+ days / Suppressions / Open Findings
- Each row label has a 3px-wide colored vertical bar on its left, matching the chart legend color
- Numeric cells often show "430 (39%)" — number bold, percentage in lighter gray

### What this frame established

- The PDF/report-style stat tile (big number + arrow delta inline)
- The legend pill summary row + thin stacked progress bar pattern
- The dense data table with category-bar accents on row labels
- The ⓘ info icon next to every section/card title
- The fact that Mend has a deliberate two-palette story: green family for remediation status, blue family for time-to-remediate

---

## Frame 3 — Remediation Overview dashboard (in-app, interactive)

Same content as Frame 2, but the live in-app version. Closest analog to a Canvas-style dashboard.

### Top of page

Filter chip bar — identical pattern to Frame 1, but with different chips: `Timeframe: Last 30 days` (active) / `Severity: Critical, High` (active) / `Scan Engine ▾` / `Scope ▾` / `↻ Reset` (blue link)

### Section: Overview

- H2 "Overview" with ⓘ icon
- Three stat tiles, but more horizontal: small icon (cube / folder / scan) + big number + "37 in selected timeframe / 5 in previous timeframe" inline (small gray text)

### Section: Remediation Overview

- H2 "Remediation Overview" with ⓘ
- Two card containers side by side:
  - **Total Cumulative Findings by Remediation Status** (left): same legend pills + stacked progress bar as the PDF
  - **Remediation Analysis** (right): two mini stat tiles (Finding Reduction / Mean Time to Remediate)

### Section: Total Findings vs. Remediations

- Card with a **section title bar** at the top: gray-bg row "Findings by Remediation Status Over Time" + ⓘ
- Top-right of card: **toggle group** — "View by Severity | Remediations | Suppressions | Open Findings | Off" (Off is active, navy bg)
- Stacked bar chart, same green ladder as PDF

### Section: Time to Remediate

- Section title bar header
- Stacked bar chart with blue ladder (15 / 30 / 60 / 90 / 90+ days)
- Below the chart: legend with five blue dots
- Below that: the same dense data table from the PDF, with the colored bar accents on row labels

### What this frame established

- The in-app filter chip bar at the page level (vs. inside a card)
- The section title bar pattern (gray-bg row inside a card framing a chart)
- The toggle group in card header — used to pivot the chart by a dimension
- That the same data + same table appear in both the in-app dashboard and the PDF export — they share components, not just data
- That the stat tiles have a more horizontal layout in-app than in the PDF

---

## Cross-frame consistency

### What's identical across all three frames

- App bar (navy + teal logo + SmartCode pill + nav with icons + JL avatar)
- Filter chip pattern (label + value, blue-soft when active)
- Color discipline: greens for remediation, blues for time-to-remediate, severity ladder for findings
- ⓘ info icons on every section/card
- Card chrome (white bg, ~10px radius, 1px gray border, subtle shadow)
- Type: navy headings, gray secondary labels, weight 600 for titles

### What's surface-specific

| Pattern | PDF | In-app dashboard | Findings page |
|---|---|---|---|
| Layout | Vertical stacking, larger text | Tighter horizontal, filter bar at page level | Sidebar + filter chips + table |
| Interactive elements | None | Toggle groups, filter chips | Filter chips, segmented control, pagination |
| Severity pills | No | No | Yes (CVSS scores) |
| Section title bar | No | Yes (inside cards) | No |

If a future mock matches all the cross-frame consistency points, it'll read as "Mend Platform" regardless of surface.
