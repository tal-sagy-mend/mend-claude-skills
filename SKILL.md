# Mend Platform Design System

Design system reference for the Mend Platform UI (`wss-app-fe`). Use this when building new React components, mocks, or features that must visually match the Mend Platform product. Covers the full MUI v5 theme (palette, typography, shadows, spacing), all shared components (Button, Chip, Card, SeverityChip, CommonModal, Accordion, etc.), layout anatomy, and do/don't rules.

Source of truth: `/src/theme/` and `/src/components/` in the `wss-app-fe` repo.

## When to use

- "Build a new page/widget that matches Mend"
- "Make this component consistent with the design system"
- "What colors / spacing / typography should I use for X?"
- "Generate an HTML mock that looks like the Mend Platform UI"
- Any task where the deliverable needs to read as a real Mend surface

## Tech stack

| Layer | Choice |
|---|---|
| UI framework | Material-UI (MUI) v5.16.7 |
| Styling | `makeStyles` from `@mui/styles` + Emotion |
| Icons | FontAwesome Pro (duotone / light / regular / solid) via `@fortawesome/react-fontawesome` |
| Data tables | ag-grid-enterprise with custom cell renderers |
| Charts | MUI X Charts v7 |
| Conditional classnames | `clsx` |
| Theme access | `useTheme()` hook or `makeStyles((theme) => ...)` |

## Core color palette

All values come from `/src/theme/palette.ts`.

### Brand / primary

| Token | Value | Usage |
|---|---|---|
| `primary.main` | `#073C8C` | Primary buttons, links, active states, focus rings |
| `primary.light` | `#0B7E9E` | Hover accent |
| `primary.dark` | `#022170` | Button hover, selected chip bg |
| `primary.contrastText` | `#FFFFFF` | Text on primary bg |

### Secondary

| Token | Value | Usage |
|---|---|---|
| `secondary.main` | `#CDD8E8` | Secondary backgrounds |
| `secondary.light` | `#E6EBF3` | Light secondary surface |
| `secondary.dark` | `#BAC1DA` | Secondary dark |

### Semantic status

| Token | Main | Light | Dark |
|---|---|---|---|
| `success` | `#28B694` | `#e9f8f4` | `#007C5D` |
| `error` | `#F73C57` | `#FEEBEE` | `#CF273F` |
| `warning` | `#F9823F` | `#FEF2EB` | `#CE4A00` |
| `info` | `#109BE9` | `#E7F5FD` | `#0E8CD2` |
| `notice` | `#F9CE3F` | `#FFF5D1` | `#996B00` |

### Severity (findings / vulnerabilities)

| Level | Background | Light bg | Hover |
|---|---|---|---|
| Critical | `#A72461` | `#F6E9EF` | `#B95081` |
| High | `#F73C57` | — | — |
| Medium | `#F09C4F` | — | — |
| Low | `#F6BC35` | — | — |
| Unknown | `#CBD0D2` | — | — |

Access via `theme.palette.severity.critical`, `.high`, `.medium`, `.low`, `.unknown`.

### Text

| Token | Value |
|---|---|
| `text.primary` | `#232F3E` |
| `text.secondary` | `#71767C` |
| `text.disabled` | `#C4C6CB` |

### Surfaces & backgrounds

| Token | Value | Usage |
|---|---|---|
| `background.paper` | `#FFFFFF` | Card/modal backgrounds |
| `background.default` | `#FFFFFF` | Page background |
| `surface.default` | `#F3F3F3` | Read-only input bg |
| `divider` | `#DFDFDF` | Dividers |

### Grey scales

**Updated grey (preferred for new work)** — `theme.palette.new_grey`:

| Step | Value |
|---|---|
| 0 | `#FFFFFF` |
| 50 | `#F5F6F8` |
| 100 | `#F3F4F8` |
| 200 | `#E7E8EB` |
| 300 | `#D7D8DA` |
| 400 | `#BCBFC3` |
| 500 | `#9FA2A6` |
| 600 | `#82868C` |
| 700 | `#61676F` |
| 800 | `#484F59` |
| 900 | `#2C3643` |

### Action states

| Token | Value |
|---|---|
| `action.hover` | `#DBE8F8` |
| `action.darkHover` | `#042E7E` |
| `action.disabled` | `#C4C6CB` |
| `action.disabledBackground` | `#EDEEEF` |
| `action.active` | `#073C8C` |
| `action.selected` | `#022170` |

### Solution / scan engine accent colors

| Engine | Color |
|---|---|
| SAST / Code | `#4D94FF` |
| SCA / Dependencies | `#3453C1` |
| Images (IMG) | `#4BC4D4` |
| IaC / DAST | `#76E0C7` |

Access via `theme.palette.solutions.sast`, `.sca`, `.img`, `.iac`.

### Data visualization palette (charts — 12 steps, all blue family)

`dv1 #0E368C` → `dv2 #1A4BA9` → `dv3 #2661C6` → `dv4 #326FCC` → `dv5 #3276E2` → `dv6 #3B86F8` → `dv7 #5197FF` → `dv8 #78AEFF` → `dv9 #B2D1FF` → `dv10 #D8E8FF` → `dv11 #0C62E4` → `dv12 #E1EDFF`

### Value dashboard palette

| Metric | Color |
|---|---|
| Open Findings | `#C7E2E4` |
| Remediations | `#007C5D` |
| Suppressions | `#28B694` |
| Projects Count | `#073C8C` |

### ag-Grid row colors

| State | Color |
|---|---|
| Row hover | `#F3F4F8` |
| Selected row | `#DBE8F8` |
| Selected + hover | `#D0E1F6` |
| Grey row | `#F5F6F8` |
| Grey row hover | `#EEEFF2` |

---

## Typography

Font: **Noto Sans, sans-serif** (`theme.typography.fontFamily`)  
Base size: **14px**

| Variant | Size | Weight | Line height |
|---|---|---|---|
| h1 | 96px | 400 | 1.3625 |
| h2 | 60px | 400 | 1.3625 |
| h3 | 52px | 600 | 1.3625 |
| h4 | 32px | 600 | 1.3625 |
| h5 | 24px | 400 | 1.3625 |
| h6 | 20px | 400 | 1.3625 |
| subtitle1 | 16px | 600 | 1.3625 |
| subtitle2 | 14px | 600 | 1.364 |
| body1 | 16px | 400 | 1.3625 |
| body2 | 14px | 400 | 1.364 |
| button | 14px | 400 | 1.364 |
| caption | 12px | **700** | 1.358 |
| overline | 12px | 400 | 1.358 (no text-transform) |
| largeIndicator | 16px | **700** | 1.375 |

Font weights: light=300, regular=400, medium=600, bold=700.

---

## Spacing

MUI default: `theme.spacing(n)` = `n × 8px`

Common values used in components:

| Call | px |
|---|---|
| `spacing(0.25)` | 2px |
| `spacing(0.5)` | 4px |
| `spacing(0.75)` | 6px |
| `spacing(1)` | 8px |
| `spacing(1.5)` | 12px |
| `spacing(2)` | 16px |
| `spacing(3)` | 24px |
| `spacing(4)` | 32px |
| `spacing(4.25)` | 34px — button/input height |
| `spacing(5.5)` | 44px — accordion summary height |

---

## Shape & borders

- Default border radius: `theme.shape.borderRadius` = **4px** (`theme.spacing(0.5)`)
- Fully-rounded (chips): `theme.spacing(10)` = 80px

Border definitions (`theme.borders`):

| Name | Value |
|---|---|
| `borders.primary` | `1px solid #CBD0D2` |
| `borders.brand` | `1px solid #1A1F6C` |
| `borders.main` | `1px solid #EFF1F2` |

---

## Shadows

Cards use `theme.shadows[2]`. Modals use `elevation={0}`.

| Index | Value |
|---|---|
| 1 | `0px 4px 20px rgba(0,0,0,0.2)` |
| 2 | `0px 0px 20px rgba(0,0,0,0.1)` — **cards** |
| 3 | `0px 4px 10px rgba(0,0,0,0.2)` |
| 4 | `0px 0px 20px rgba(0,0,0,0.2)` |
| 5 | `0px 0px 10px rgba(0,0,0,0.1)` |
| 6 | `0px 0px 30px rgba(0,0,0,0.15)` |
| 7 | `-4px 0px 20px rgba(0,0,0,0.2)` — left drawer |
| 8 | stacked MUI-style drop shadow |
| 9 | `0px -2px 20px 0px rgba(0,0,0,0.10)` — bottom drawer |

---

## Layout anatomy

Standard Mend page, top to bottom:

1. **App bar** — MUI `AppBar` with primary bg (`#073C8C`), contains: logo, organization selector (`ContextSelector`), main nav tabs, right cluster (help, notifications, avatar)
2. **Page header row** — `PageHeader` or `FilterPageHeader` component — H1 title (`typography.h5` or `subtitle1`) + optional action buttons
3. **Filter bar** — `AppliedFiltersChips` component — horizontal row of `Chip` components representing active filters + reset
4. **Main content** — white or `#F5F6F8` background, grid of `Card` components
5. **Optional side panel** — `Drawer` component, `shadows[7]`

---

## Component patterns

See `reference/components.md` for full copy-paste React/MUI patterns. Summary:

- **Button** — MUI `Button` wrapped in `/src/components/Button.tsx`; contained (34px, primary bg), outlined (34px, primary border), text (32px, underline hover). `disableRipple`. No transitions.
- **Chip** — Fully-rounded (80px radius), 24px tall, 8 color variants. Chip label uses `overline` typography. FontAwesome delete icon.
- **SeverityChip** — Two-cell inline-flex: colored level initial (H/M/L) + white score. Width `theme.spacing(7.5)` = 60px. Border `borders.primary`.
- **Card** — `shadows[2]`, optional solution left-border (8px, engine color), optional highlighted header. Radius 4px.
- **CommonModal** — Primary-colored dialog title, white content + actions. Sizes: small/medium/large/xLarge. `elevation={0}`.
- **Accordion** — 44px summary, no box-shadow, 1px divider border. Expand icon rotates.
- **Input** — 34px height, outlined. Unfocused border: secondary text. Hover: primary main. Focus: 2px primary dark.
- **AutoComplete** — 34px input, option hover `new_grey[100]`.
- **ag-Grid table** — Custom cell renderers, `SeverityChip` in severity column, row hover `#F3F4F8`, selected `#DBE8F8`.

---

## Design principles & consistency notes

These rules reflect the current direction of the platform UI. Apply them to all new work.

### Spacing & layout

- **Use multiples of 4px for all spacing, padding, and gap values.** The MUI spacing unit is 8px, so use `spacing(0.5)` = 4px, `spacing(1)` = 8px, `spacing(1.5)` = 12px, `spacing(2)` = 16px, `spacing(3)` = 24px. Avoid arbitrary values like 5px, 7px, 10px.
- **Prefer `gap` over `margin` for spacing between siblings** in flex and grid containers — it's the pattern used throughout the codebase and avoids margin-collapse issues.
- **Standard content padding is 16–24px** — `spacing(2)` inside cards, `spacing(3)` for page-level content areas (`PageWithSideBarLayout` uses 24px).
- **Page background vs card background** — content areas use `new_grey[50]` (`#F5F6F8`). Cards and paper surfaces are always white (`#FFFFFF`). Never render a white card on a white background.

### Typography

- **`body2` (14px, weight 400) is the standard for most microcopy** — descriptions, table cell text, drawer content, form helper text. Default to `body2` unless there's a reason to deviate.
- **`subtitle2` (14px, weight 600) for labels that need emphasis** — column headers, active filter values, card section labels.
- **`overline` (12px, weight 400, no text-transform) for chip labels** — used automatically by the `Chip` component.
- **`textTransform: none` is a global reset** applied to `*` and all `.MuiButtonBase-root` via `GlobalStyles.tsx`. Never set `textTransform` on any element — it's already handled.

### Icons

- **Icons are 16×16px (`spacing(2)`) in most UI contexts** — toolbars, table cells, buttons, chips, list items. Use 12px (`spacing(1.5)`) only for very tight contexts like chip delete icons.
- **FontAwesome Pro variant convention — default is `pro-regular`:**
  - `pro-regular` — **use this for everything unless there's a specific reason not to.** Navigation, actions, toolbars, form controls, table cells, buttons. It is the dominant variant in the codebase (167 usages vs 74 light vs 52 solid).
  - `pro-light` — thinner stroke, for decorative or purely informational contexts only (info tooltip triggers, empty state illustrations, search input adornments).
  - `pro-solid` — filled/heavy weight, for emphasis only: delete actions, close buttons (`faXmark`), critical status indicators.
  - `pro-duotone` — reserved; avoid in new work.

  When in doubt: use `pro-regular`.

### Visual style (flat design direction)

- **Avoid box-shadow on cards and containers.** The platform is actively removing shadows from the UI. Use `borders.primary` (`1px solid #CBD0D2`) to define surfaces instead of `shadows[2]`. Only use shadows for floating elements that truly need depth (modals, drawers, dropdowns, the `BulkActionsToolbar`).
- **Border radius is 4px everywhere** — buttons, inputs, cards, chips overrides, badges. Never use larger radii except for the `Chip` component (80px pill shape, enforced by the component itself) and the floating dock (12px).
- **Dividers use `theme.palette.divider`** (`#DFDFDF`) — don't hardcode divider colors.

### Interactive states

- **All interactive form controls are 34px tall** — `Input`, `Select`, `AutoComplete`, `Button` (contained/outlined), `FilterButton`. New controls must match this height to align in filter bars and form rows.
- **Link styling (globally set in `GlobalStyles.tsx`)** — `primary.main` color (`#073C8C`), no underline by default, hover color `action.darkHover` (`#042E7E`). Don't add underlines in the resting state.
- **Selected items in menus and lists** — `action.hover` bg (`#DBE8F8`) + 3px solid `primary.main` left border. This is enforced globally for `MuiMenuItem`. Don't use background-only selection.
- **No ripple, no transitions** — `disableRipple` on all buttons and toggles; `transition: 'none !important'` on contained/outlined buttons.

---

## Quickstart for a new component

```tsx
import { Theme } from '@mui/material';
import { makeStyles } from '@mui/styles';
import clsx from 'clsx';

const useStyles = makeStyles((theme: Theme) => ({
  root: {
    backgroundColor: theme.palette.background.paper,
    border: theme.borders.primary,
    borderRadius: theme.shape.borderRadius,
    boxShadow: theme.shadows[2],
    padding: theme.spacing(2),
    fontFamily: theme.typography.fontFamily,
    color: theme.palette.text.primary,
  },
}));

export const MyComponent = () => {
  const classes = useStyles();
  return <div className={classes.root}>…</div>;
};
```

---

## Don'ts

- Don't use `#1B2942` (old navy) as a primary color — Mend primary is `#073C8C`
- Don't use Inter or system fonts — use **Noto Sans**
- Don't add ripple effects — all buttons use `disableRipple`
- Don't add CSS transitions on interactive elements — set `transition: 'none !important'`
- Don't use `border-radius > 4px` on buttons/inputs/cards — 4px is the design system default
- Don't mix the severity palette (red/orange/yellow) with the solution palette (blues/teals) in a single chart
- Don't hardcode hex values that exist in `theme.palette` — always reference the theme token
- Don't use `theme.palette.grey` for new work — use `theme.palette.new_grey` instead
- Don't default to `pro-light` or `pro-solid` icons — always start with `pro-regular` and only deviate with a specific reason
- Don't add `boxShadow` to cards or containers — use `borders.primary` instead; shadows are being removed from the UI
- Don't use arbitrary spacing values (5px, 10px, 7px) — stick to multiples of 4px via `theme.spacing()`
- Don't use `pro-solid` FA icons for general UI — reserve solid for delete, close, and critical status
- Don't use `MUI Chip` directly — always use the wrapped `Chip` from `/src/components/Chip.tsx`
- Don't use `MUI Button` directly — always use the wrapped `Button` from `/src/components/Button.tsx`
- Don't use `MUI Select` or `MUI TextField` directly — use the wrapped `Select` and `Input` from `/src/components/`
- Don't underline links in their resting state — underline is for hover only (set globally)
- Don't use background-only selection for list items — always pair with the 3px primary left border
