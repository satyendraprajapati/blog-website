---
title: "Styling Data Table Rows by Their Own Cell Values with CSS :has() — No JavaScript Required"
date: "2026-11-30"
tags: ["web-development", "css", "data-visualization"]
excerpt: "The :has() pseudo-class lets a row's style depend on what's inside one of its own cells, which used to require a line of JavaScript for every row."
---

Highlighting a table row because one of its cells crosses some threshold — a negative variance, an over-budget flag, a status column that says "overdue" — is a common ask on any data-heavy page. The usual fix is a bit of JavaScript (or a React conditional) that checks the value and adds a class to the row. The `:has()` CSS pseudo-class does the same thing with zero script, because it lets a selector match a parent based on what's inside it.

**1. `:has()` is a "parent selector" — it lets CSS look forward instead of only backward.** Ordinary CSS can style a child based on its parent (`.row.negative td`), but never the other way around. `:has()` reverses that: a `tr` can be styled based on something inside one of its own `td` elements.

```css
tr:has(td[data-negative="true"]) {
  background-color: #fde8e8;
}
```

**2. Pair it with a data attribute your templating code already sets, not text matching.** Trying to match cell *text* (`contains("negative")`) isn't something CSS selectors can do reliably, and it's fragile against formatting changes anyway. Writing a `data-negative="true"` attribute onto the cell once, wherever your rows are rendered, gives `:has()` something clean and stable to match against.

**3. The same pattern works for thresholds, not just booleans.** If your rows are rendered with a data attribute that already reflects a bucket (`data-status="over-budget"`, `data-status="on-track"`), you can style each bucket differently without a single `if` statement in your component:

```css
tr:has([data-status="over-budget"]) { background: #fff4f4; }
tr:has([data-status="on-track"])    { background: #f1fbf3; }
```

**4. Browser support is no longer a real blocker.** Chrome, Firefox, and Safari have all shipped `:has()` since 2023, which covers the overwhelming majority of visitors to a personal blog or internal dashboard. If a project specifically needs to support much older browsers, keep a JS-based class toggle as a fallback rather than skipping the feature — but for most data-analyst-facing tools, this is a non-issue today.

**5. It composes with `:checked` for interaction without any component state.** A checkbox in one cell and `tr:has(input:checked)` in your CSS gets you "click to highlight this row" with no `onChange` handler and no state variable — the browser is doing the matching, not your component.

```css
tr:has(input[type="checkbox"]:checked) {
  background-color: #eef6ff;
}
```

**6. Be mindful of it on very large, frequently-updating tables.** `:has()` asks the browser to re-evaluate a relationship between a row and its children, which is more selector-matching work than a flat class check. For a typical table of a few hundred rows this is unnoticeable. For a virtualized table re-rendering thousands of rows on every scroll frame, a JS-set class is still the safer choice — reach for `:has()` on the tables that render once and sit still, not the ones scrolling continuously.

The appeal here isn't that `:has()` can do something JavaScript couldn't — it's that for a large class of "style this row based on its own data" problems, it removes the need for a conditional class in the first place, which is one less thing that can drift out of sync with the data it's describing.
