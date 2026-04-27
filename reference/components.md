# Mend Platform — Component Patterns

Copy-paste HTML/CSS for every distinctive component pattern. All components reference CSS variables from tokens.css.

---

## 1. App bar

The signature element. 56px tall, navy bg, full-width, four zones: brand → tenant pill → nav → right cluster.

```html
<div class="appbar">
  <div class="brand">
    <div class="brand-mark">
      <!-- Teal circle with white wave glyph -->
      <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
        <path d="M2 9c2-3 5-3 6 0s4 3 6 0" stroke="#1B2942" stroke-width="2" stroke-linecap="round"/>
      </svg>
    </div>
  </div>
  <div class="tenant">
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
      <rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/>
      <rect x="3" y="14" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/>
    </svg>
    <span>SmartCode</span>
    <span class="caret">▾</span>
  </div>
  <nav>
    <a href="#"><span class="nav-ico">…</span>Dashboards</a>
    <a href="#" class="active"><span class="nav-ico">…</span>Findings</a>
    <!-- … -->
  </nav>
  <div class="right">
    <div class="icon-btn" title="Help">…</div>
    <div class="icon-btn" title="Notifications">…</div>
    <div class="avatar">JL</div>
  </div>
</div>
```

```css
.appbar {
  display: flex; align-items: stretch;
  padding: 0 16px; background: var(--mend-navy); color: #fff;
  height: 56px; gap: 4px;
}
.appbar .brand { display: flex; align-items: center; padding-right: 12px; }
.appbar .brand-mark {
  width: 28px; height: 28px; border-radius: 50%;
  background: radial-gradient(circle at 30% 30%, var(--mend-teal-soft) 0%, var(--mend-teal) 70%);
  display: inline-flex; align-items: center; justify-content: center;
}
.appbar .tenant {
  display: flex; align-items: center; gap: 8px;
  background: var(--mend-navy-2); padding: 0 14px;
  height: 40px; align-self: center;
  border-radius: 8px; font-size: 13px; font-weight: 500; cursor: pointer;
}
.appbar nav { display: flex; align-items: stretch; flex: 1; padding-left: 8px; }
.appbar nav a {
  color: #fff; text-decoration: none;
  display: flex; align-items: center; gap: 8px;
  padding: 0 16px; font-size: 13px; font-weight: 500;
  opacity: 0.85; border-radius: 8px; margin: 8px 2px;
}
.appbar nav a.active { background: var(--mend-navy-hover); opacity: 1; }
.appbar .icon-btn {
  width: 36px; height: 36px; border-radius: 50%;
  display: inline-flex; align-items: center; justify-content: center;
  color: #fff; opacity: 0.85; cursor: pointer;
}
.appbar .avatar {
  width: 32px; height: 32px; border-radius: 50%;
  background: var(--mend-navy-2); border: 1px solid rgba(255,255,255,0.15);
  display: inline-flex; align-items: center; justify-content: center;
  color: #fff; font-size: 12px; font-weight: 600;
}
```

---

## 2. Filter chip bar

White bg, 1px bottom border. Each chip has a label + value form. Chips with values have a blue-soft active style; empty chips have a default style. Reset link is blue.

```html
<div class="filter-bar">
  <div class="fchip"><span class="lbl">Timeframe</span><span class="val">Last 30 days</span><span class="caret">▾</span></div>
  <div class="fchip"><span class="lbl">Severity</span><span class="val">Critical, High</span><span class="caret">▾</span></div>
  <div class="fchip"><span class="lbl">Scan Engine</span><span class="caret">▾</span></div>
  <div class="fchip"><span class="lbl">Scope</span><span class="caret">▾</span></div>
  <span class="reset">↻ Reset</span>
</div>
```

```css
.filter-bar {
  display: flex; align-items: center; gap: 10px; flex-wrap: wrap;
  padding: 10px 32px; border-bottom: 1px solid var(--mend-border); background: #fff;
}
.fchip {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 6px 12px; border-radius: 6px;
  background: var(--mend-blue-soft); border: 1px solid var(--mend-blue-soft-bd);
  font-size: 12px; cursor: pointer;
}
.fchip .lbl { color: var(--mend-blue-text); opacity: 0.75; font-weight: 500; }
.fchip .val { color: var(--mend-blue-text); font-weight: 600; }
.fchip .caret { color: var(--mend-blue-text); opacity: 0.6; font-size: 10px; }
.reset {
  color: var(--mend-blue); font-size: 12px; cursor: pointer; font-weight: 500;
}
```

---

## 3. Severity pill (paired label + score chip)

Two attached parts: dark label on the left, soft score chip on the right. 4px radius, no gap between the two parts (they share an outer border-radius via `overflow: hidden`).

```html
<span class="sev crit">
  <span class="lbl">Critical</span>
  <span class="scr">9.8</span>
</span>
```

```css
.sev {
  display: inline-flex; align-items: stretch;
  font-size: 11px; font-weight: 600;
  border-radius: 4px; overflow: hidden; line-height: 1;
}
.sev .lbl { padding: 4px 8px; }
.sev .scr { padding: 4px 8px; font-weight: 500; }
.sev.crit .lbl { background: var(--mend-crit-bg); color: var(--mend-crit-fg); }
.sev.crit .scr { background: var(--mend-crit-score-bg); color: var(--mend-crit-score-fg); }
.sev.high .lbl { background: var(--mend-high-bg); color: var(--mend-high-fg); }
.sev.high .scr { background: var(--mend-high-score-bg); color: var(--mend-high-score-fg); }
.sev.med  .lbl { background: var(--mend-med-bg);  color: var(--mend-med-fg);  }
.sev.med  .scr { background: var(--mend-med-score-bg);  color: var(--mend-med-score-fg);  }
.sev.low  .lbl { background: var(--mend-low-bg);  color: var(--mend-low-fg);  }
.sev.low  .scr { background: var(--mend-low-score-bg);  color: var(--mend-low-score-fg);  }
.sev.ok   .lbl { background: var(--mend-ok-bg);   color: var(--mend-ok-fg);   }
.sev.ok   .scr { background: var(--mend-ok-score-bg);   color: var(--mend-ok-score-fg);   }
```

> When you don't have a score (e.g., showing "Top severity" only), drop the `.scr` element and add `padding: 4px 8px` to the outer `.sev`.

---

## 4. KPI tile

Top-left: small title + sub. Big number. Delta pill (up = bad for findings, down = good). Optional sparkline.

```html
<div class="widget kpi">
  <div class="head">
    <div>
      <div class="ttl">Open critical findings</div>
      <div class="sub">Across all apps · last 30d</div>
    </div>
    <div class="menu">⋯</div>
  </div>
  <div class="value">412</div>
  <div class="delta up">▲ 8% vs prior 30d</div>
  <div class="spark"><canvas></canvas></div>
</div>
```

```css
.widget {
  background: #fff; border: 1px solid var(--mend-border);
  border-radius: 10px; padding: 16px 18px;
  box-shadow: 0 1px 2px rgba(27, 41, 66, 0.04);
}
.widget .ttl { font-size: 14px; font-weight: 600; color: var(--mend-text); }
.widget .sub { font-size: 12px; color: var(--mend-text-muted); margin-top: 3px; }
.kpi .value { font-size: 30px; font-weight: 700; color: var(--mend-text); margin-top: 10px; letter-spacing: -0.02em; }
.kpi .delta {
  font-size: 12px; margin-top: 8px;
  display: inline-flex; align-items: center; gap: 4px;
  padding: 2px 8px; border-radius: 4px; font-weight: 600;
}
.kpi .delta.up   { background: #FEE2E2; color: #991B1B; }
.kpi .delta.down { background: #DCFCE7; color: #166534; }
```

---

## 5. Stat tile (PDF report style — with arrow delta)

Used in the PDF export. Wider, more horizontal. Big number on left, ↑ delta + descriptive text inline.

```html
<div class="stat-tile">
  <div class="stat-head">Applications</div>
  <div class="stat-row">
    <div class="stat-num">82</div>
    <div class="stat-delta">↑ 37 <span>in last 180 days</span></div>
  </div>
</div>
```

```css
.stat-tile {
  border: 1px solid var(--mend-border); border-radius: 8px;
  padding: 14px 16px; background: #fff;
}
.stat-head { font-size: 13px; font-weight: 600; color: var(--mend-text); margin-bottom: 6px; }
.stat-row { display: flex; align-items: baseline; gap: 16px; }
.stat-num { font-size: 32px; font-weight: 700; color: var(--mend-text); }
.stat-delta { font-size: 12px; color: var(--mend-text); font-weight: 600; }
.stat-delta span { color: var(--mend-text-muted); font-weight: 400; margin-left: 4px; }
```

---

## 6. Section title bar (inside a card)

A subtle gray-bg row that frames a chart's heading inside a larger card. Used in the in-app dashboard.

```html
<div class="section-bar">
  <span>Findings by Remediation Status Over Time</span>
  <span class="info-i">ⓘ</span>
</div>
```

```css
.section-bar {
  display: flex; align-items: center; gap: 6px;
  padding: 10px 14px; background: var(--mend-bg-alt);
  border-bottom: 1px solid var(--mend-border-soft);
  font-size: 13px; font-weight: 600; color: var(--mend-text);
  margin: -16px -18px 14px -18px;  /* extend to card edges */
}
.info-i { color: var(--mend-text-muted); font-size: 12px; cursor: help; }
```

---

## 7. Toggle group in card header

Right-side of a card head, lets the user pivot the chart by a dimension. Active state is navy bg with white text.

```html
<div class="toggle-grp">
  <span class="label">View by</span>
  <span class="opt active">Severity</span>
  <span class="opt">App</span>
  <span class="opt">Off</span>
</div>
```

```css
.toggle-grp { display: inline-flex; align-items: center; gap: 4px; font-size: 12px; }
.toggle-grp .label { color: var(--mend-text-muted); margin-right: 6px; }
.toggle-grp .opt {
  padding: 4px 10px; border-radius: 4px; cursor: pointer;
  color: var(--mend-text); font-weight: 500;
}
.toggle-grp .opt:hover  { background: var(--mend-bg-alt); }
.toggle-grp .opt.active { background: var(--mend-navy); color: #fff; }
```

---

## 8. Stacked progress bar with legend pills

Used to summarize "X total split into A / B / C". Shows three labeled pill chips and a thin segmented bar underneath.

```html
<div class="rem-summary">
  <div class="rem-pill"><span class="dot rem"></span><span>Remediations</span><strong>1.4K</strong></div>
  <div class="rem-pill"><span class="dot sup"></span><span>Suppressions</span><strong>50</strong></div>
  <div class="rem-pill"><span class="dot opn"></span><span>Open Findings</span><strong>650</strong></div>
  <div class="rem-stack-bar">
    <div class="seg rem" style="width:67%"></div>
    <div class="seg sup" style="width:2%"></div>
    <div class="seg opn" style="width:31%"></div>
  </div>
</div>
```

```css
.rem-summary {
  display: flex; flex-wrap: wrap; align-items: center; gap: 14px;
  padding: 12px 14px; background: var(--mend-bg-alt);
  border: 1px solid var(--mend-border-soft); border-radius: 8px;
}
.rem-pill {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 6px 12px; background: #fff;
  border: 1px solid var(--mend-border); border-radius: 6px; font-size: 12px;
}
.dot { width: 10px; height: 10px; border-radius: 2px; display: inline-block; }
.dot.rem { background: var(--mend-green-rem); }
.dot.sup { background: var(--mend-green-sup); }
.dot.opn { background: var(--mend-green-opn); }
.rem-stack-bar {
  flex: 1; min-width: 200px;
  display: flex; height: 10px; border-radius: 5px; overflow: hidden;
  background: var(--mend-border-soft);
}
.seg.rem { background: var(--mend-green-rem); }
.seg.sup { background: var(--mend-green-sup); }
.seg.opn { background: var(--mend-green-opn); }
```

---

## 9. Data table with bar-cells, severity pills, and category-bar accents

The dense table at the bottom of a PDF report. Each row label has a thin colored bar accent on its left; numeric cells are right-aligned; numbers in parentheses are softer color.

```html
<table class="mend-table">
  <thead>
    <tr><th></th><th>Oct '23</th><th>Nov '23</th><th>Dec '23</th></tr>
  </thead>
  <tbody>
    <tr><td><span class="cat-bar rem"></span>Remediations</td><td>430 <em>(39%)</em></td><td>525 <em>(33%)</em></td><td>540 <em>(26%)</em></td></tr>
    <tr><td><span class="cat-bar b15"></span>15 days</td><td>30</td><td>45</td><td>270</td></tr>
    <tr><td><span class="cat-bar b30"></span>30 days</td><td>400</td><td>200</td><td>190</td></tr>
  </tbody>
</table>
```

```css
.mend-table { width: 100%; border-collapse: collapse; font-size: 13px; }
.mend-table th {
  text-align: left; padding: 10px 8px;
  color: var(--mend-text-muted); font-weight: 600;
  border-bottom: 1px solid var(--mend-border);
}
.mend-table td { padding: 10px 8px; border-bottom: 1px solid var(--mend-border-soft); color: var(--mend-text); }
.mend-table td em { color: var(--mend-text-muted); font-style: normal; font-size: 11px; }
.cat-bar {
  display: inline-block; width: 3px; height: 14px;
  margin-right: 10px; vertical-align: middle; border-radius: 2px;
}
.cat-bar.rem { background: var(--mend-green-rem); }
.cat-bar.sup { background: var(--mend-green-sup); }
.cat-bar.b15 { background: var(--mend-blue-15); }
.cat-bar.b30 { background: var(--mend-blue-30); }
.cat-bar.b60 { background: var(--mend-blue-60); }
.cat-bar.b90 { background: var(--mend-blue-90); }
```

---

## 10. Buttons

```css
button {
  background: #fff; border: 1px solid var(--mend-border);
  border-radius: 8px; padding: 8px 14px;
  font-size: 13px; color: var(--mend-text); cursor: pointer; font-weight: 500;
}
button:hover { background: var(--mend-bg-alt); }
button.primary {
  background: var(--mend-blue); color: #fff; border-color: var(--mend-blue);
}
button.primary:hover { background: var(--mend-blue-dark); border-color: var(--mend-blue-dark); }
```

---

## 11. BETA / AI-GENERATED tag

Small amber-tinted tag that sits next to feature names or page titles.

```html
<h1>Findings <span class="beta-tag">BETA</span></h1>
<h1>My Canvas <span class="beta-tag ai">AI-GENERATED</span></h1>
```

```css
.beta-tag {
  font-size: 11px; padding: 3px 9px;
  background: var(--mend-amber-soft); color: var(--mend-amber-fg);
  border-radius: 4px; font-weight: 600; letter-spacing: 0.06em;
}
```
