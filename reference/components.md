# Mend Platform — Component Patterns (wss-app-fe)

All components are MUI v5-based, styled with `makeStyles` from `@mui/styles`, use `clsx` for conditional classes, and `FontAwesome Pro` icons. Never use MUI's base components directly — always use the wrapped versions from `/src/components/`.

---

## Typography

Source: `/src/theme/typography.ts`  
Font family: **`'Noto Sans, sans-serif'`** — always use this, never Inter or system fonts.  
Base size: **14px** · Line height: **1.3625**

### Type scale

| Variant | Size | Weight | Usage |
|---|---|---|---|
| `h1` | 96px | 400 | Display / hero (rare in-app) |
| `h2` | 60px | 400 | Large display text |
| `h3` | 52px | **600** | Section display |
| `h4` | 32px | **600** | Dashboard big numbers, KPI values |
| `h5` | 24px | 400 | Page titles, `SectionTitle` component |
| `h6` | 20px | 400 | Drawer titles, card titles |
| `subtitle1` | 16px | **600** | Card headers (`type="body1"`), form section labels |
| `subtitle2` | 14px | **600** | Card headers (default), table column headers, active filter labels |
| `body1` | 16px | 400 | Primary body text |
| `body2` | 14px | 400 | Secondary body text, description text |
| `button` | 14px | 400 | Button labels (no text-transform) |
| `caption` | 12px | **700** | Small bold labels |
| `overline` | 12px | 400 | Chip labels (no text-transform) |
| `largeIndicator` | 16px | **700** | Stat values, metric highlights |

Font weights: light=300, regular=400, medium=**600**, bold=**700**

### Usage in React

```tsx
import { Typography } from '@mui/material';

// Page title
<Typography variant="h5">My Page</Typography>

// Card header
<Typography variant="subtitle2">Open Findings</Typography>

// Body text
<Typography variant="body2" color="text.secondary">
  Last updated 2 hours ago
</Typography>

// KPI value
<Typography variant="h4">1,234</Typography>

// Chip label (overline — used internally by Chip component)
<Typography variant="overline">Critical</Typography>

// Large metric
<Typography variant="largeIndicator">42%</Typography>
```

### Quick reference visual hierarchy

```
h5 (24px 400)     — page title
h6 (20px 400)     — drawer / modal title
subtitle1 (16px 600) — section heading
subtitle2 (14px 600) — card header, bold label
body1 (16px 400)  — primary body
body2 (14px 400)  — secondary body ← most common
overline (12px 400) — chip labels
caption (12px 700) — small bold badge text
```

---

## 1. Button

Source: `/src/components/Button.tsx`

```tsx
import Button from '@components/Button';
import { faPlus } from '@fortawesome/pro-solid-svg-icons/faPlus';
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';

// Primary action
<Button variant="contained" color="primary" onClick={handleSave}>Save</Button>

// Secondary / cancel
<Button variant="outlined" onClick={handleCancel}>Cancel</Button>

// Ghost / link-style
<Button variant="text" onClick={handleAction}>View details</Button>

// With start icon
<Button variant="contained" startIcon={<FontAwesomeIcon icon={faPlus} />}>
  Add item
</Button>

// Disabled
<Button variant="contained" disabled>Submit</Button>
```

**Specs:** contained/outlined height 34px · text 32px · padding `0 12px` · `disableRipple` · `transition: none` · contained hover `#042E7E` · text hover underline/transparent

---

## 2. IconButton

Source: `/src/components/IconButton.tsx` — thin wrapper over `Button` for icon-only usage.

```tsx
import IconButton from '@components/IconButton';
import { faXmark } from '@fortawesome/pro-regular-svg-icons/faXmark';

<IconButton variant="text" onClick={handleClose}>
  <FontAwesomeIcon icon={faXmark} />
</IconButton>

<IconButton variant="contained" size="large" onClick={handleAction}>
  <FontAwesomeIcon icon={faGear} />
</IconButton>
```

---

## 3. Chip

Source: `/src/components/Chip.tsx`

```tsx
import Chip from '@components/Chip';
import { faFilter } from '@fortawesome/pro-light-svg-icons/faFilter';

<Chip label="Critical" color="error" />
<Chip label="SCA" color="info" iconName={faFilter} />
<Chip label="Active filter" color="enabled" onDelete={handleDelete} />
<Chip label="Long label..." color="default" toolTipTitle="Full label text" />
```

**Color variants:**

| Variant | Background | Text color |
|---|---|---|
| `default` | `#EDEEEF` | `text.primary` |
| `success` | `#e9f8f4` | `#007C5D` |
| `error` | `#FEEBEE` | `#CF273F` |
| `info` | `#E7F5FD` | `#0E8CD2` |
| `warning` | `#FEF2EB` | `#CE4A00` |
| `selected` | `#022170` | white |
| `enabled` | white + `#022170` border | `#022170` |
| `disabled` | — | `text.secondary` |
| `dark` | `rgba(255,255,255,0.1)` | white |

**Specs:** border-radius 80px · height 24px · label uses `overline` (12px, 400) · delete icon `faCircleXmark`

---

## 4. SeverityChip

Source: `/src/global/components/SeverityChip.tsx`

Two-cell pill: colored level initial on left + white score on right.

```tsx
import SeverityChip from '@global/components/SeverityChip';

<SeverityChip id="vuln-123" level="HIGH" score={9.1} />
<SeverityChip id="vuln-456" level="MEDIUM" score={6.4} />
<SeverityChip id="vuln-789" level="LOW" score={3.2} />
<SeverityChip id="vuln-abc" level="HIGH" score={8.0} margin />
```

**Specs:** width 60px · border `1px solid #CBD0D2` · 4px radius · level cell colored bg (H `#F73C57`, M `#F09C4F`, L `#F6BC35`), white text, weight 600, shows first letter only · score cell white bg

---

## 5. ScanStatusChip

Source: `/src/components/scanStatuses/ScanStatusChip.tsx`

Wraps `Chip` with semantic scan status colors. Pass `warningsLogs > 0` with `FINISHED` to get the warnings variant.

```tsx
import { ScanStatusChip } from '@components/scanStatuses/ScanStatusChip';
import { ScanStatus } from '@components/scanStatuses/types';

<ScanStatusChip status={ScanStatus.FINISHED} />
<ScanStatusChip status={ScanStatus.FINISHED} warningsLogs={3} />  // shows warning triangle
<ScanStatusChip status={ScanStatus.FAILED} />
<ScanStatusChip status={ScanStatus.RUNNING} />
<ScanStatusChip status={ScanStatus.PARTIAL} />
<ScanStatusChip status={ScanStatus.FINISHED} size="medium" />
```

**Status → colors:**

| Status | Background | Text |
|---|---|---|
| `FINISHED` | `#e9f8f4` | `#007C5D` |
| `FINISHED_WITH_WARNINGS` | `#FEF2EB` | `#CE4A00` + FA `faTriangleExclamation` |
| `FAILED` | `#FEEBEE` | `#CF273F` |
| `RUNNING` | `#E7F5FD` | `#0E8CD2` |
| `PARTIAL` | `#FEF2EB` | `#CE4A00` |

---

## 6. Card

Source: `/src/components/Card.tsx`

```tsx
import Card from '@components/Card';
import { EngineType } from '@global/interfaces/types';

<Card title="Open Findings"><p>Content</p></Card>

// subtitle1 header
<Card title="Summary" type="body1"><p>Content</p></Card>

// Solution left border
<Card type="solution" solution={EngineType.SCA} title="SCA Findings"><p>Content</p></Card>

// Highlighted (grey) header
<Card title="Results" highlightTitle><p>Content</p></Card>

// Full height for grid
<Card title="Widget" fullHeight><p>Content</p></Card>

// With footer
<Card title="Actions" footer={<Button variant="text">See all</Button>}><p>Content</p></Card>
```

**Specs:** `shadows[2]` · solution left border 8px (SCA `#3453C1`, IMG `#4BC4D4`, SAST `#4D94FF`) · header bg white or `grey[200]` · footer `borders.primary`

---

## 7. CommonModal

Source: `/src/components/CommonModal.tsx`

```tsx
import CommonModal from '@components/CommonModal';

<CommonModal
  id="delete-modal"
  open={isOpen}
  onClose={handleClose}
  onConfirm={handleDelete}
  title="Delete Finding"
  size="medium"
  options={{ confirmText: 'Delete', cancelText: 'Cancel' }}
  disabled={isProcessing}
  loading={isProcessing}
>
  <Typography variant="body2">Are you sure?</Typography>
</CommonModal>

// No action buttons
<CommonModal id="info" open={isOpen} onClose={handleClose} title="Details"
  options={{ hideActions: true }}>
  <p>Content</p>
</CommonModal>

// Custom actions
<CommonModal id="export" open={isOpen} onClose={handleClose} title="Export"
  options={{
    dialogActions: [
      <Button key="csv" variant="outlined">CSV</Button>,
      <Button key="pdf" variant="contained">PDF</Button>,
    ],
    noCancelButton: true,
  }}>
  <p>Choose format</p>
</CommonModal>
```

**Sizes:** small 20% · medium 30% · large 40% · xLarge 60% · min-width 400px  
**Specs:** dialog bg `primary.main` (`#073C8C`) · title white text, padding 10px 16px · content/actions white bg · `elevation={0}` · close `faX`

---

## 8. Drawer

Source: `/src/components/Drawer.tsx`

Right-side slide-out panel. Default width 650px, resizable 400–1250px via left-edge dragger.

```tsx
import Drawer from '@components/Drawer';

<Drawer
  id="finding-drawer"
  open={isOpen}
  onClose={handleClose}
  title="CVE-2024-1234"
  width={700}
  footer={
    <>
      <Button variant="outlined" onClick={handleClose}>Close</Button>
      <Button variant="contained" onClick={handleSuppress}>Suppress</Button>
    </>
  }
>
  <DrawerSection title="Overview">
    <Typography variant="body2">Content here</Typography>
  </DrawerSection>
  <DrawerSection title="Details" info="Additional context">
    <Typography variant="body2">More content</Typography>
  </DrawerSection>
</Drawer>
```

**Specs:** anchor right · `temporary` variant · title bar white bg + `divider` border-bottom · title `Typography variant="h6"` · content padding `20px 12px` · footer border-top `surface.paperElevation[0]` (`#DFDFDF`) · dragger hover/active `dataVisualization.dv11` (`#0C62E4`) · `zIndex: 1220`

---

## 9. DrawerHeader

Source: `/src/components/DrawerHeader.tsx`

Rich header for detail drawers — name, type, engine, breadcrumbs, navigator arrows, status chips.

```tsx
import DrawerHeader from '@components/DrawerHeader';
import { EngineType } from '@global/interfaces/types';

<DrawerHeader
  data={{
    name: 'lodash',
    origin: 'npm',
    engineType: EngineType.SCA,
    statusChips: <ScanStatusChip status={ScanStatus.FINISHED} />,
    statusActions: <Button variant="outlined">Suppress</Button>,
    findingsNavigator: {
      hasPrevious: true,
      hasNext: true,
      selectPrevious: handlePrev,
      selectNext: handleNext,
      loading: false,
    },
  }}
/>
```

**Specs:** name uses `Typography variant="h6"`, clamped to 2 lines · engine indicator next to name · navigator shows FA `faArrowUp`/`faArrowDown` icon buttons

---

## 10. DrawerSection

Source: `/src/components/DrawerSection.tsx`

Groups content within a drawer with an optional title and info tooltip.

```tsx
import DrawerSection from '@components/DrawerSection';

<DrawerSection title="Vulnerability Details" info="CVSS score breakdown">
  <Typography variant="body2">Content</Typography>
</DrawerSection>

// Mandatory field marker
<DrawerSection title="Required field" mandatory>
  <Input value={val} onChange={setVal} />
</DrawerSection>

// Custom title variant
<DrawerSection title="Section" titleVariant="subtitle2">
  <p>Content</p>
</DrawerSection>
```

**Specs:** padding `0 12px` · title bottom-padding 8px · mandatory asterisk in `error.main` · info icon `faCircleInfo` via `SimpleTooltip`

---

## 11. Accordion

Source: `/src/components/accordion/Accordion.tsx`

```tsx
import { Accordion, AccordionDetails, AccordionSummary } from '@mui/material';
import { faChevronDown } from '@fortawesome/pro-light-svg-icons/faChevronDown';

<Accordion defaultExpanded={false} disableGutters>
  <AccordionSummary expandIcon={<FontAwesomeIcon icon={faChevronDown} />}>
    <Typography variant="subtitle2">Section title</Typography>
  </AccordionSummary>
  <AccordionDetails>
    <p>Content</p>
  </AccordionDetails>
</Accordion>
```

**Specs:** summary height 44px · `1px solid divider` border · 4px radius · no box-shadow · margin-bottom 12px

---

## 12. PageHeader

Source: `/src/global/components/header/PageHeader.tsx`

Standard page title bar — white bg, bottom border, contains H1 + optional back button, tabs, refresh, and right navigation links.

```tsx
import { PageHeader } from '@global/components/header/PageHeader';

// Basic
<PageHeader id="findings-page" pageTitle="Search Findings" />

// With back button
<PageHeader id="detail-page" pageTitle="CVE Details"
  showBackButton onBackButtonClick={() => navigate(-1)} />

// With tabs below the title
<PageHeader id="project-page" pageTitle="My Project" tabs={<PageTabs id="tabs" tabs={tabDefs} />} />

// With refresh
<PageHeader id="dashboard" pageTitle="Dashboard" onRefresh={refetch} lastUpdateKey={updateCount} />

// With right component
<PageHeader id="page" pageTitle="Reports"
  rightComponent={<Button variant="contained">Export</Button>} />
```

**Specs:** white bg · `borders.primary` bottom · height 66px (84px with tabs) · left padding `theme.spacing(3)` · title uses `PageTitle` (h5 variant)

---

## 13. FilterPageHeader

Source: `/src/global/components/header/FilterPageHeader.tsx`

Dashboard-specific filter bar that renders a `SolutionTypeSelector`, `LabelSelector`, and optional trend comparison picker, with a flex-wrap layout.

```tsx
import FilterPageHeader from '@global/components/header/FilterPageHeader';

<FilterPageHeader>
  {/* Additional filter controls as children */}
  <FilterButton title="Severity" filters={[...]} />
  <FilterButton title="Scan Engine" filters={[...]} />
</FilterPageHeader>

// Disable solution type selector
<FilterPageHeader disableSolutionType>
  <FilterButton title="Status" filters={[...]} />
</FilterPageHeader>

// With trend comparison period
<FilterPageHeader showTrends />
```

---

## 14. PageTabs / CommonTabs

Source: `/src/global/components/tabs/PageTabs.tsx`, `/src/components/CommonTabs.tsx`

Route-synced tab navigation. Active tab is inferred from the current URL pathname.

```tsx
import { PageTabs, IPageTab } from '@global/components/tabs/PageTabs';
import { faShieldHalved } from '@fortawesome/pro-regular-svg-icons/faShieldHalved';

const tabs: IPageTab[] = [
  { id: 'tab-security', label: 'Security', route: '/orgs/MyOrg/project/123/security' },
  { id: 'tab-licenses', label: 'Licenses', route: '/orgs/MyOrg/project/123/licenses' },
  { id: 'tab-settings', label: 'Settings', route: '/orgs/MyOrg/project/123/settings', disabled: true },
  { id: 'tab-icon', label: 'Dashboard', route: '/...', icon: <FontAwesomeIcon icon={faShieldHalved} /> },
];

<PageTabs id="project-tabs" tabs={tabs} />
```

**Specs:** indicator color `primary.main` · tab height 40px · border-bottom `1px solid grey[100]` · active tab color `primary.main` · `disableRipple`

---

## 15. OrganizationTopBar (App Bar)

Source: `/src/global/components/topbar/OrganizationTopBar.tsx`

The full application shell top bar. Contains the Mend logo, org selector, nav items, and right-side profile/help cluster. Rendered by `MainAppContent` — consume its sub-components only for testing or storybook; don't render it directly in feature code.

**Structure:**
```
TopBarComponent (primary.main bg, full width)
├── Logo (left)
├── DrawerOrganizationList (org switcher)
├── Nav items (left-items array): Dashboards, Applications, Projects, [Findings, Scans, Reports, Workflows, ...]
└── Right items: Assistant button (optional), Help menu, Profile+Settings menu
```

**Nav item FA icons:**
| Section | Icon |
|---|---|
| Dashboards | `faGauge` |
| Applications | `faCube` |
| Projects | `faFolder` |
| Scans | `faRadar` |
| Findings | `faMagnifyingGlass` |
| Reports | `faFileArrowDown` |
| Workflows | `faArrowProgress` |
| Settings | `faCog` |

**To add a new top-level nav item**, add an entry to the `leftItems` array in `OrganizationTopBar.tsx` following the `ITopBarMenuItem` shape:
```tsx
{
  id: 'myFeatureMenu',
  label: t('MY_FEATURE'),
  icon: faMyIcon,
  route: appRoutes.myFeature().root(),
}
```

---

## 16. SideBarComponent + PageWithSideBarLayout

Source: `/src/global/components/layouts/SideBarComponent.tsx`, `PageWithSideBarLayout.tsx`

Collapsible left sidebar navigation used in feature pages (Admin Center, Settings, etc.).

```tsx
import { PageWithSideBarLayout, ISideBarMenuItem } from '@global/components/layouts/PageWithSideBarLayout';

const sidebarItems: ISideBarMenuItem[] = [
  {
    id: 'general-group',
    title: 'General',
    items: [
      { label: 'Overview', route: '/orgs/MyOrg/admin/overview' },
      { label: 'Users', route: '/orgs/MyOrg/admin/users' },
    ],
  },
  {
    id: 'security-group',
    title: 'Security',
    items: [
      { label: 'Policies', route: '/orgs/MyOrg/admin/policies' },
      { label: 'Integrations', route: '/orgs/MyOrg/admin/integrations', disabled: true },
    ],
  },
];

// Wrap the page content
<PageWithSideBarLayout id="admin-page" headerHeight={66} sideBarItems={sidebarItems}>
  <MyPageContent />
</PageWithSideBarLayout>
```

**Specs:**
- Open width: 250px (`theme.spacing(31.25)`)
- Collapsed width: 64px
- Transition: `0.25s`
- Background: white · right border `1px solid divider`
- Group divider: `new_grey[200]` (`#E7E8EB`)
- Active item: left accent border in `primary.main` (handled by router match)
- Content area: `padding: 24px`, `overflowY: auto`

---

## 17. FilterButton

Source: `/src/components/filters/FilterButton.tsx`

The standard filter dropdown chip — shows a title, displays the active value when set, and opens a popover with filter content.

```tsx
import FilterButton from '@components/filters/FilterButton';
import { FilterMultiSelect } from '@components/filters/FilterMultiSelect';

// Single filter
<FilterButton
  title="Severity"
  filters={[{
    filterId: 'severity',
    component: FilterMultiSelect,
    options: ['Critical', 'High', 'Medium', 'Low'],
  }]}
/>

// With removal (X button instead of caret)
<FilterButton
  title="Status"
  filters={[...]}
  onRemove={() => clearFilter('status')}
/>

// Controlled (not URL-bound)
<FilterButton
  title="Engine"
  filters={[...]}
  controlled={{
    controlledValue: engineFilter,
    onChange: (id, val) => setEngineFilter(val),
  }}
/>

// Inside a modal (needs higher z-index)
<FilterButton title="Type" filters={[...]} popperZIndex={1300} />
```

**Visual states:**

| State | Background | Border | Text |
|---|---|---|---|
| Idle (no value) | `rgba(black, 0.06)` | transparent | `text.primary`, `subtitle2` |
| Has value | `action.hover` (`#DBE8F8`) | `action.hover` | `primary.main`, `body2` |
| Open | `action.hover` | `primary.main` 1.5px | `primary.main` |

**Specs:** height 24px · 4px radius · caret rotates 180° when open · value truncated at 16 chars with `+N` overflow chip · value chip bg `primary.main`, white text

---

## 18. SearchBar

Source: `/src/global/components/search/SearchBar.tsx`

Search input with FA magnifier start adornment and clear-X end adornment.

```tsx
import { SearchBar } from '@global/components/search/SearchBar';

// Controlled
<SearchBar
  id="findings-search"
  value={searchQuery}
  onChange={(e) => setSearchQuery(e.target.value)}
  placeholder="Search findings..."
/>

// With character limit
<SearchBar id="search" value={val} onChange={handleChange} limit={100} />

// New design (light magnifier icon)
<SearchBar id="search" value={val} onChange={handleChange} newDesign />

// With extra controls (e.g. a filter button alongside)
<SearchBar
  id="search"
  value={val}
  onChange={handleChange}
  controls={[<FilterButton key="sev" title="Severity" filters={[...]} />]}
/>
```

**Specs:** wraps `Input` (34px height) · start adornment: `faMagnifyingGlass` (solid) or `faMagnifyingGlassLight` · end adornment: clear `faXmark` button, visible when value non-empty · clear hover bg `new_grey[100]`

---

## 19. CommonToggleButtonGroup + CommonToggleButton

Source: `/src/global/components/toggle/CommonToggleButtonGroup.tsx`, `CommonToggleButton.tsx`

Toggle button group with automatic dividers. Used for chart pivot controls, view-mode selectors, etc.

```tsx
import { CommonToggleButtonGroup } from '@global/components/toggle/CommonToggleButtonGroup';
import { CommonToggleButton } from '@global/components/toggle/CommonToggleButton';
import { faList, faGrid } from '@fortawesome/pro-regular-svg-icons';

// Text variant (default)
<CommonToggleButtonGroup value={view} exclusive onChange={(_, v) => v && setView(v)}>
  <CommonToggleButton value="severity" label="Severity" />
  <CommonToggleButton value="engine" label="Engine" />
  <CommonToggleButton value="off" label="Off" />
</CommonToggleButtonGroup>

// Small size
<CommonToggleButtonGroup value={view} exclusive onChange={(_, v) => v && setView(v)} size="small">
  <CommonToggleButton value="list" label="List" size="small" />
  <CommonToggleButton value="grid" label="Grid" size="small" />
</CommonToggleButtonGroup>

// Icon-only variant
<CommonToggleButtonGroup value={mode} exclusive onChange={(_, v) => v && setMode(v)}>
  <CommonToggleButton value="list" variant="icon" icon={<FontAwesomeIcon icon={faList} />} />
  <CommonToggleButton value="grid" variant="icon" icon={<FontAwesomeIcon icon={faGrid} />} />
</CommonToggleButtonGroup>

// Icon + text variant
<CommonToggleButton value="security" variant="icon-text"
  icon={<FontAwesomeIcon icon={faShieldHalved} />} label="Security" />

// With tooltip on disabled button
<CommonToggleButton value="off" label="Off" disabled tooltipTitle="Not available" showTooltipWhenDisabled />

// With selection checkbox icon
<CommonToggleButton value="opt" label="Option" selectionIcon selected={isSelected} />
```

**Sizes:**

| Size | Group height | Button height |
|---|---|---|
| `default` | 34px | 28px |
| `small` | 28px | 22px |

**States:**
- Default: white bg, `text.primary`
- Hover: `agGrid.hover` (`#F3F4F8`)
- Selected: `agGrid.selected` (`#DBE8F8`) bg, `primary.dark` text
- Selected hover: `agGrid.selectedHover` (`#D0E1F6`)
- Disabled: `text.disabled`, no hover

**Group container:** white bg · `1px solid divider` border · 4px radius · dividers between buttons use `new_grey[200]`

---

## 20. Input / TextField

Source: `/src/components/Input/Input.tsx`

```tsx
import Input from '@components/Input';
import { faMagnifyingGlass } from '@fortawesome/pro-light-svg-icons/faMagnifyingGlass';

<Input label="Project name" value={val} onChange={handleChange} fullWidth />
<Input placeholder="Enter value" value={val} onChange={handleChange} />
<Input value="Read-only" InputProps={{ readOnly: true }} />
<Input
  placeholder="Search"
  InputProps={{ startAdornment: <FontAwesomeIcon icon={faMagnifyingGlass} /> }}
/>
```

**Specs:** height 34px · variant `outlined` · unfocused border `1px solid text.secondary` · hover `primary.main` · focus `2px solid primary.dark` · read-only bg `surface.default` (`#F3F3F3`)

---

## 21. Select

Source: `/src/components/Select.tsx`

```tsx
import Select from '@components/Select';
import { MenuItem } from '@mui/material';
import { faFilter } from '@fortawesome/pro-regular-svg-icons/faFilter';

<Select id="severity-select" value={selected} onChange={setSelected} label="Severity">
  <MenuItem value="critical">Critical</MenuItem>
  <MenuItem value="high">High</MenuItem>
  <MenuItem value="medium">Medium</MenuItem>
</Select>

// With placeholder
<Select id="engine" value={val} onChange={setVal} placeholder="All engines">
  <MenuItem value="sca">SCA</MenuItem>
  <MenuItem value="sast">SAST</MenuItem>
</Select>

// With icon adornment
<Select id="type" value={val} onChange={setVal} icon={faFilter}>
  <MenuItem value="a">Option A</MenuItem>
</Select>

// Label on the left
<Select id="scope" value={val} onChange={setVal} label="Scope" leftLabel>
  <MenuItem value="org">Organization</MenuItem>
</Select>
```

**Specs:** height 34px · border `1px solid text.secondary` · hover border `primary.main` · focus border `primary.dark` · selected item gets 3px left accent in `primary.main` + `action.hover` bg · dropdown shadow `shadows[1]` · menu item hover `new_grey[100]`

---

## 22. AutoComplete

Source: `/src/components/AutoComplete.tsx`

```tsx
import AutoComplete from '@components/AutoComplete';

<AutoComplete
  options={severityOptions}
  value={selectedSeverity}
  onChange={(_, val) => setSelectedSeverity(val)}
  label="Severity"
  getOptionLabel={(opt) => opt.label}
  fullWidth
/>

// Multi-select
<AutoComplete
  multiple
  options={engineOptions}
  value={selectedEngines}
  onChange={(_, val) => setSelectedEngines(val)}
  label="Scan engines"
/>
```

**Specs:** input height 34px · option hover `new_grey[100]` · option active `secondary.main`

---

## 23. Checkbox

Source: `/src/components/Checkbox.tsx`

Custom SVG-based checkbox with primary color check. No ripple.

```tsx
import Checkbox from '@components/Checkbox';

// Standalone
<Checkbox checked={isChecked} onChange={(e) => setChecked(e.target.checked)} />

// With label
<Checkbox label="Enable notifications" checked={val} onChange={handleChange} />

// Indeterminate
<Checkbox indeterminate checked={false} onChange={handleChange} />

// Disabled
<Checkbox checked disabled label="Read-only option" />
```

**States:** unchecked = dark outline SVG · checked = `primary.main` filled SVG · hover = `primary.main` outline · disabled = `#C4C6CB` icon · `disableRipple`

---

## 24. AntSwitch

Source: `/src/components/AntSwitch.tsx`

iOS-style toggle switch. Used in settings pages and ag-Grid cell renderers.

```tsx
import { AntSwitch } from '@components/AntSwitch';

<AntSwitch checked={isEnabled} onChange={(e) => setEnabled(e.target.checked)} />

// With label (wrap in FormControlLabel)
import { FormControlLabel } from '@mui/material';
<FormControlLabel
  control={<AntSwitch checked={val} onChange={handleChange} />}
  label="Auto-remediation"
/>

// Disabled
<AntSwitch checked={false} disabled />
```

**Specs:** `size="small"` · unchecked track opacity 0.38 · checked hover ring `rgba(primary.main, 0.12)` · disabled thumb bg `new_grey[50]`

---

## 25. Snackbar (Toast notifications)

Source: `/src/components/Snackbar.tsx` — rendered via `notistack`

```tsx
import { useSnackbar } from 'notistack';

const { enqueueSnackbar } = useSnackbar();

// Success
enqueueSnackbar('Export complete', { variant: 'success',
  description: 'Your PDF is ready to download.' });

// Error
enqueueSnackbar('Export failed', { variant: 'error',
  description: 'Please try again.' });

// Warning
enqueueSnackbar('Partial results', { variant: 'warning',
  description: 'Some scans are still running.' });

// Info
enqueueSnackbar('Scan started', { variant: 'info' });

// Notice (amber — for non-critical alerts)
enqueueSnackbar('License expires soon', { variant: 'notice' });

// With action button
enqueueSnackbar('Suppression applied', { variant: 'success',
  action: <Button variant="text" onClick={handleUndo}>Undo</Button> });
```

**Layout:** colored left-panel icon strip · title `subtitle2` + description `body2` · close `faClose` icon button · border matches variant color · max-width 480px · shadow `shadows[6]`

**Colors:**

| Variant | Strip bg | Border | Icon |
|---|---|---|---|
| `success` | `#e9f8f4` | `#28B694` | `faCircleCheck` |
| `info` | `#E7F5FD` | `#109BE9` | `faCircleInfo` |
| `warning` | `#FEF2EB` | `#F9823F` | `faTriangleExclamation` |
| `error` | `#FEEBEE` | `#F73C57` | `faCircleXmark` |
| `notice` | `#FFF5D1` | `#F9CE3F` | `faCircleInfo` |

---

## 26. SimpleTooltip

Source: `/src/global/components/tooltip/SimpleTooltip.tsx`

Standard tooltip used throughout the app. Black bg, white text, arrow, top placement by default.

```tsx
import { SimpleTooltip } from '@global/components/tooltip/SimpleTooltip';

// Always shown
<SimpleTooltip title="This is a tooltip">
  <span>Hover me</span>
</SimpleTooltip>

// Conditionally shown (hide when no content)
<SimpleTooltip title={tooltipContent} show={!!tooltipContent}>
  <Button>Action</Button>
</SimpleTooltip>

// Different placement
<SimpleTooltip title="Opens settings" placement="bottom">
  <IconButton variant="text"><FontAwesomeIcon icon={faCog} /></IconButton>
</SimpleTooltip>

// Disable interactive (tooltip closes on mouse-leave without delay)
<SimpleTooltip title="Read-only info" disableInteractive>
  <span>{truncatedText}</span>
</SimpleTooltip>
```

**Specs:** bg `common.black` · text white · `arrow` enabled · max-width 360px · `whiteSpace: pre-wrap` · default placement `top`

---

## 27. Badge

Source: `/src/components/Badge.tsx`

Icon-in-box badge for scan engine type indicators, integration icons, etc.

```tsx
import { Badge } from '@components/Badge';
import { faShieldHalved } from '@fortawesome/pro-regular-svg-icons/faShieldHalved';

// Default (24px)
<Badge icon={faShieldHalved} color="#3453C1" />

// Large (36px, colored bg)
<Badge icon={faShieldHalved} color="#3453C1" iconColor="#FFFFFF" size="large" />

// Small (20px)
<Badge icon={faShieldHalved} color="#3453C1" size="small" />

// Custom SVG element as icon
<Badge icon={<MyCustomSvg />} size="default" />
```

**Specs:**

| Size | Box | Icon |
|---|---|---|
| `small` | 20px | 12px |
| `default` | 24px | 16px |
| `large` | 36px | 20px |

Default/small: white bg + `1px solid divider` + colored icon · Large: colored bg + white icon · 4px radius

---

## 28. SectionTitle

Source: `/src/global/components/title/SectionTitle.tsx`

Standardized section heading — renders `Typography variant="h5"` (24px, 400) with consistent bottom margin.

```tsx
import SectionTitle from '@global/components/title/SectionTitle';

<SectionTitle id="overview-section">Overview</SectionTitle>
<SectionTitle id="findings-section" className={myClass}>Security Findings</SectionTitle>
```

**Specs:** `h5` (24px, weight 400) · `marginBottom: theme.spacing(1.25)` = 10px

---

## 29. Loader

Source: `/src/global/components/loader/Loader.tsx`

Full-area centered loading state using the Mend animated wave GIF.

```tsx
import Loader from '@global/components/loader/Loader';

// Default (absolute positioned, fills container)
<Loader />

// Specific height (auto-sizes width)
<Loader height="200px" />

// Specific width
<Loader width="300px" />

// Relative positioning (inside a flow layout)
<Loader position="relative" />
```

**Specs:** `position: absolute` by default · centered via `Grid` with `justifyContent/alignItems: center` · image `wave-loading.gif` · max-width `min(550px, 100%)`

---

## 30. EmptyDataTable

Source: `/src/global/components/empty-states/EmptyDataTable.tsx`

Standard empty-state card for tables that return no results.

```tsx
import EmptyDataTable from '@global/components/empty-states/EmptyDataTable';

// Basic
<EmptyDataTable id="findings-empty" />

// With custom messaging
<EmptyDataTable
  id="projects-empty"
  title="No projects found"
  subtitle="Try adjusting your filters or add a new project."
/>

// Inside a table that has filters above + pagination below
<EmptyDataTable id="table-empty" filters pagination />

// No border (when used inside an already-bordered container)
<EmptyDataTable id="no-border" borderless />
```

**Specs:** `Card elevation={0}` · border `borders.primary` (unless `borderless`) · inner `NoDataFoundWithIcon` centered content

---

## 31. AppliedFiltersChips

Source: `/src/components/AppliedFiltersChips.tsx`

Horizontal row of active filter `Chip` components, each deletable.

```tsx
import AppliedFiltersChips from '@components/AppliedFiltersChips';

<AppliedFiltersChips
  filters={[
    { key: 'severity', label: 'Critical', value: 'CRITICAL' },
    { key: 'engine', label: 'SCA', value: 'sca' },
  ]}
  onRemove={(filterKey) => removeFilter(filterKey)}
  onClear={clearAllFilters}
/>
```

Each chip uses `color="enabled"`. Clear button is `Button variant="text"`.

---

## 32. Lozenge

Source: `/src/components/Lozenge.tsx`

Small inline status badge for policy results, license types, etc.

```tsx
import Lozenge from '@components/Lozenge';

<Lozenge color="success">Approved</Lozenge>
<Lozenge color="error">Violated</Lozenge>
<Lozenge color="warning">Review</Lozenge>
<Lozenge color="info">Pending</Lozenge>
```

---

## 33. Alert / Banner

Source: `/src/components/Alert.tsx`, `/src/components/Banner.tsx`

```tsx
import Alert from '@components/Alert';

<Alert severity="error">Failed to load findings. Try again.</Alert>
<Alert severity="warning">Results may be incomplete.</Alert>
<Alert severity="success">Export complete.</Alert>
<Alert severity="info">Scan is in progress.</Alert>
```

---

## 34. ProgressBar

Source: `/src/global/components/progressbar/ProgressBar.tsx`

Gradient-fill horizontal bar for `warning` or `error` severity levels. Width 156px, height 6px.

```tsx
import { ProgressBar } from '@global/components/progressbar/ProgressBar';

// Warning (yellow gradient)
<ProgressBar type="warning" progress={65} />

// Error (red gradient)
<ProgressBar type="error" progress={90} />
```

**Gradients:**

| Type | Start | End |
|---|---|---|
| `warning` | `#F7C14E` | interpolated toward `#5A4528` |
| `error` | `#F02222` | interpolated toward `#430909` |

**Specs:** width 156px · height 6px · 4px radius · `alpha(white, 0.1)` track bg · min displayed progress 5%

---

## 35. BulkActionsToolbar

Source: `/src/components/agGrid/utils/BulkActionsToolbar.tsx`

Floating dark toolbar that appears above the table when rows are selected. Absolutely positioned, horizontally centered, 30px from the bottom of the grid container.

```tsx
import { BulkActionsToolbar } from '@components/agGrid/utils/BulkActionsToolbar';
import { faTrash } from '@fortawesome/pro-regular-svg-icons/faTrash';
import { faShieldHalved } from '@fortawesome/pro-regular-svg-icons/faShieldHalved';
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';

// Basic usage — wrap the grid in a `position: relative` container
<div style={{ position: 'relative' }}>
  <AgGridReact ... />
  <BulkActionsToolbar
    selectedCount={selectedRows.length}
    onClose={() => gridApi.deselectAll()}
    actions={[
      {
        id: 'suppress',
        text: 'Suppress',
        icon: <FontAwesomeIcon icon={faShieldHalved} />,
        onClick: handleSuppress,
      },
      {
        id: 'delete',
        text: 'Delete',
        icon: <FontAwesomeIcon icon={faTrash} />,
        onClick: handleDelete,
      },
    ]}
  />
</div>

// With overflow actions in a "More" menu
<BulkActionsToolbar
  selectedCount={selectedRows.length}
  onClose={handleClose}
  actions={[
    { id: 'suppress', text: 'Suppress', icon: <FontAwesomeIcon icon={faShieldHalved} />, onClick: handleSuppress },
  ]}
  moreActions={[
    { id: 'export', text: 'Export CSV', onClick: handleExport },
    { id: 'assign', text: 'Assign label', onClick: handleAssign },
  ]}
/>

// Disabled actions are filtered out automatically
actions={[
  { id: 'suppress', text: 'Suppress', onClick: handleSuppress, disabled: !canSuppress },
]}
```

**`IMenuList` shape:**
```ts
interface IMenuList {
  id?: string;
  text: string;
  icon?: React.ReactNode;    // FA icon element
  onClick?: () => void;
  disabled?: boolean;
}
```

**Behavior:**
- Returns `null` when `selectedCount === 0` or `actions` is empty — safe to always render
- Disabled actions are silently filtered before rendering
- When all actions are disabled, shows a "No actions available" message instead
- "More" button only appears when `moreActions` has at least one enabled entry
- "More" dropdown opens above the toolbar (`anchorOrigin: { vertical: -4 }`)
- Close button (`faXmark`) always shown on the right

**Specs:** height 34px · dark bg `text.primary` (`#232F3E`) · white text · `shadows[1]` · 4px radius · absolute centered `left: 50%`, `bottom: 30px` · vertical `Divider` between every section, color `rgba(white, 0.1)` · action button hover `rgba(white, 0.12)` · disabled action text `rgba(white, 0.3)` · count shows `subtitle2` weight · `faCircleInfo` info icon at 60% opacity next to count

---

## 36. ag-Grid table with SeverityChip cell

```tsx
import { AgGridReact } from 'ag-grid-react';
import SeverityChip from '@global/components/SeverityChip';

const columnDefs = [
  { field: 'name', headerName: 'Finding' },
  {
    field: 'severity',
    headerName: 'Severity',
    cellRenderer: ({ data }) => (
      <SeverityChip id={data.id} level={data.severity} score={data.cvssScore} />
    ),
  },
];

// Row state colors (from /src/theme/agGridStyles.ts):
// Hover:          #F3F4F8  (agGrid.hover)
// Selected:       #DBE8F8  (agGrid.selected)
// Selected hover: #D0E1F6  (agGrid.selectedHover)
// Grey row:       #F5F6F8  (agGrid.greyRow)
// Grey row hover: #EEEFF2  (agGrid.greyRowHover)

// Defaults:
// Row height:    44px
// Header height: 38px
```

### Pagination

Pagination is customised by `UserService.enableRowSelector`. When the flag is on, the new layout applies:

**Layout**

| Left | Right |
|---|---|
| "Showing [25 ▾]" page-size picker | "1 - 50 of 200" row summary + prev/next arrows |

- Page-size picker is moved to the left via `order: -1` on `.ag-paging-page-size`.
- Row summary is pushed to the right via `marginLeft: auto` on `.ag-paging-row-summary`.
- Available page sizes: `[25, 50, 100]`. Default: **50**.
- The separator between start and end of the current range uses `"-"` (not "to") — set via `localeText.to = '-'`.
- The label before the picker reads **"Showing"** — set via `localeText.pageSizeSelectorLabel = 'Showing'`.

**Picker styling**

```
height:        28px   (theme.spacing(3.5))
border-radius: 4px    (theme.spacing(0.5))
border:        1px solid theme.palette.divider  (#DFDFDF)
hover bg:      theme.palette.agGrid.hover       (#F3F4F8)
```

**Select list item states** (same 3px left-border pattern as MenuItem/Select):

```
default:  white bg,  no left border
hover:    agGrid.hover bg (#F3F4F8), no left border
selected: primary.main 3px left border + agGrid.selected bg (#DBE8F8)
```

**Custom icon** — a chevron-down SVG replaces the default ag-Grid picker arrow. Rendered as an inline SVG background-image on `.ag-picker-field-icon`.

```tsx
// localeText props to pass to AgGridReact:
localeText={{
  to: '-',                     // renders "1 - 50 of 200"
  pageSizeSelectorLabel: 'Showing',  // renders "Showing [50 ▾]"
}}
paginationPageSize={50}
paginationPageSizeSelector={UserService.enableRowSelector ? [25, 50, 100] : false}
```

---

## Page layout skeleton (React)

```tsx
import { Box } from '@mui/material';
import { makeStyles } from '@mui/styles';
import { Theme } from '@mui/material';
import { PageHeader } from '@global/components/header/PageHeader';
import { PageTabs } from '@global/components/tabs/PageTabs';
import { FilterButton } from '@components/filters/FilterButton';
import { SearchBar } from '@global/components/search/SearchBar';
import Card from '@components/Card';
import EmptyDataTable from '@global/components/empty-states/EmptyDataTable';
import Loader from '@global/components/loader/Loader';

const useStyles = makeStyles((theme: Theme) => ({
  page: {
    display: 'flex',
    flexDirection: 'column',
    height: '100%',
    backgroundColor: theme.palette.new_grey[50],
  },
  filterBar: {
    display: 'flex',
    gap: theme.spacing(1),
    padding: theme.spacing(1.5, 3),
    backgroundColor: theme.palette.common.white,
    borderBottom: theme.borders.primary,
  },
  content: {
    flex: 1,
    padding: theme.spacing(2),
    display: 'grid',
    gridTemplateColumns: 'repeat(auto-fill, minmax(320px, 1fr))',
    gap: theme.spacing(2),
    overflowY: 'auto',
  },
}));

export const MyPage = () => {
  const classes = useStyles();
  if (isLoading) return <Loader />;
  return (
    <Box className={classes.page}>
      <PageHeader id="my-page" pageTitle="My Page"
        tabs={<PageTabs id="tabs" tabs={tabDefs} />} />
      <Box className={classes.filterBar}>
        <SearchBar id="search" value={search} onChange={handleSearch} placeholder="Search..." />
        <FilterButton title="Severity" filters={[...]} />
        <FilterButton title="Engine" filters={[...]} />
      </Box>
      <Box className={classes.content}>
        {items.length === 0
          ? <EmptyDataTable id="empty" title="No results" subtitle="Adjust filters" />
          : items.map(item => <Card key={item.id} title={item.name}><p>{item.desc}</p></Card>)
        }
      </Box>
    </Box>
  );
};
```

---

## Global style conventions

- **No ripple** — `disableRipple` on all interactive elements
- **No CSS transitions** — `transition: 'none !important'`
- **No text-transform** — `textTransform: 'none'`
- **`makeStyles` for all component styles** — not `sx` (use `sx` only for one-off layout)
- **`clsx` for conditional classes** — `className={clsx(classes.root, isActive && classes.active)}`
- **FontAwesome Pro icons** — `@fortawesome/pro-{variant}-svg-icons/{iconName}`
- **`theme.palette.new_grey`** — not `theme.palette.grey`
- **`theme.borders.primary`** — not hardcoded `1px solid #...`
- **Always use wrapped components** — `Button`, `Chip`, `Select`, `Input`, etc. from `/src/components/`, not raw MUI
