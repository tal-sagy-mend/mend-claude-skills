# Mend Platform Design System

Design system reference for the Mend Platform UI — tokens, components, and layout patterns. Use this when building any HTML/React/Figma mock that should match Mend Platform (SmartCode, Findings, Applications, Dashboards, Reports, Workflows, Forge). Covers the navy-and-teal app bar, filter chips, severity-with-score pills, the green ladder for remediation status, the blue ladder for time-to-remediate, KPI tiles, and toggle groups.

This skill captures the visual language of the Mend Platform UI, extracted from three reference frames (Findings page, exported PDF report, Remediation Overview dashboard). Use it when re-skinning a mock to match Mend, designing a new Mend feature, or generating a PDF/dashboard export that should feel native to the product.

## When to use

- "Make this mock look like Mend"
- "Design a new dashboard widget for SmartCode / Findings / Applications"
- "Generate an export/report in Mend Platform style"
- Any task where the deliverable needs to read as a real Mend surface, not a generic dashboard

## Core tokens (paste into :root)

```css
:root {
  /* Chrome — navy app bar + teal accent */
  --mend-navy: #1B2942;
  --mend-navy-2: #243352;        /* tenant pill bg, slightly lighter than appbar */
  --mend-navy-hover: #2C3D5C;    /* nav item hover, JL avatar bg */
  --mend-teal: #2DD4BF;          /* logo */
  --mend-teal-soft: #5EEAD4;     /* logo highlight */

  /* Text + surfaces */
  --mend-text: #1A2942;          /* primary headings, body */
  --mend-text-muted: #6B7280;    /* secondary labels */
  --mend-border: #E5E7EB;
  --mend-border-soft: #EEF0F3;
  --mend-bg: #FFFFFF;
  --mend-bg-alt: #F9FAFB;        /* main content area, section title bars */

  /* Action color */
  --mend-blue: #2563EB;          /* primary buttons, links */
  --mend-blue-soft: #DBEAFE;     /* active filter chip bg */
  --mend-blue-soft-bd: #BFDBFE;  /* active filter chip border */

  /* Semantic */
  --mend-amber-soft: #FEF3C7;    /* BETA, AI-GENERATED tag bg */
  --mend-amber-fg: #92400E;      /* BETA tag text */

  /* Severity pill (paired label + score) */
  --mend-crit-bg: #9B1F4D;       /* dark maroon */
  --mend-crit-fg: #FFFFFF;
  --mend-crit-score-bg: #FCE7F0; /* cream/pink score chip */
  --mend-crit-score-fg: #7A1738;

  /* Green ladder — "remediation perspective" (Remediations / Suppressions / Open Findings) */
  --mend-green-rem: #047857;
  --mend-green-sup: #34D399;
  --mend-green-opn: #D1D5DB;

  /* Blue ladder — time to remediate (15 / 30 / 60 / 90 / 90+ days) */
  --mend-blue-15:  #1E3A8A;
  --mend-blue-30:  #2563EB;
  --mend-blue-60:  #3B82F6;
  --mend-blue-90:  #60A5FA;
  --mend-blue-90p: #BFDBFE;
}
```

## Two color palettes — when to use which

Mend uses two distinct palettes depending on the data perspective:

**Severity ladder** (Critical / High / Medium / Low) — for findings, vulnerabilities, alerts. Reds → oranges → ambers → blues. Use this when answering "how bad is it?"

- Critical: maroon `#9B1F4D` / red `#EF4444`
- High: orange `#C2410C` / `#F97316`
- Medium: amber `#B45309` / `#F59E0B`
- Low: blue `#1D4ED8` / `#3B82F6`

**Remediation ladder** (Remediations / Suppressions / Open Findings) — for status of work. All greens, plus light gray for "open." Use this when answering "are we closing things?"

- Remediations: `#047857`
- Suppressions: `#34D399`
- Open Findings: `#D1D5DB`

A single page often shows both — e.g., the Remediation Overview dashboard has a severity-stacked trend AND a remediation-stacked trend. **Don't mix the palettes within a single chart.**

## Layout pattern

Standard Mend page anatomy, top to bottom:

1. **App bar** (56px, navy, full-width) — logo + tenant pill + nav + right cluster (help, notifications, avatar)
2. **Page title row** (32px padding, white bg) — H1 with optional pill (BETA / AI-GENERATED) + secondary actions
3. **Filter chip bar** (white bg, 1px bottom border) — paired-token chips (label + value) + Reset link
4. **Main content** (`#F9FAFB` bg) — grid of widgets/cards
5. **Optional floating dock** (chat assistant, etc.)

## Component patterns

- **App bar** with logo, tenant pill, icon-prefixed nav, help/notification/avatar
- **Filter chip** (label + value form) — default, active, with caret
- **Severity pill** — paired dark label + soft score chip (e.g., maroon "Critical" + cream "9.8")
- **KPI tile** — title, big number, delta pill, optional sparkline
- **Section title bar** — gray-bg row inside a card framing a chart
- **Toggle group** in card header — "View by [option] [option] [option]"
- **Stat tile with arrow delta** — for PDF reports (icon + count + ↑ change)
- **Stacked progress bar with legend pills** — for remediation status summary
- **Data table** with bar-cells, severity pills, and category-bar accents on row labels (for dense PDF tables)

## Quickstart for a new mock

```html
<!DOCTYPE html>
<html>
<head>
<style>
/* paste the :root tokens block from above */
body { font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; margin: 0; background: var(--mend-bg); color: var(--mend-text); }
</style>
</head>
<body>
<!-- 1. App bar -->
<!-- 2. Header with title + AI-GENERATED pill -->
<!-- 3. Filter chip bar -->
<!-- 4. Main content grid -->
</body>
</html>
```

## Don'ts

- Don't use pure black `#000` for the app bar — Mend is navy `#1B2942`
- Don't use pill buttons for primary actions — Mend uses `border-radius: 8px` rounded rectangles
- Don't mix severity and remediation palettes in a single chart
- Don't use bottom-border underlines for active nav items — Mend uses a darker bg highlight (`#2C3D5C`)
- Don't use a gradient brand mark — the Mend logo is a solid teal circle with a wave glyph
- Don't drop the SmartCode tenant pill — it always appears as the second slot in the app bar, after the logo
