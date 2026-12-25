---
title: "React.memo, useMemo, and useCallback: Preventing Unnecessary Re-Renders in a Data Dashboard"
date: "2026-12-25"
tags: ["web-development", "react", "performance"]
excerpt: "When one filter change re-renders every chart on the page, the fix is usually one of three memoization tools — and knowing which one actually applies."
---

A common dashboard bug isn't a bug at all — it's just slow. You flip a filter, and every chart on the page flickers and recomputes, even the ones the filter didn't touch. React re-renders a component whenever its parent re-renders, by default, regardless of whether its own props actually changed. For a data portfolio with several chart components on one page, that adds up fast. Three built-in tools fix this, and they solve three different problems.

**1. `React.memo`** — wraps a component so React skips re-rendering it if its props are shallowly equal to last time. This is the fix for "my filter input re-renders, and so does the unrelated chart three components down."
```jsx
const RevenueChart = React.memo(function RevenueChart({ data, color }) {
  return <LineChart data={data} stroke={color} />;
});
```
`React.memo` only helps if the props themselves don't change identity on every render. If you're passing an inline object, array, or function as a prop (`<RevenueChart data={rows.filter(r => r.active)} />`), a brand-new array is created every render, the shallow comparison always fails, and `React.memo` does nothing. That's where the next two come in.

**2. `useMemo`** — caches the *result* of an expensive calculation between renders, recomputing only when its dependencies change. This is for data transformations, not components: filtering a large dataset, aggregating totals, or sorting rows before handing them to a chart.
```jsx
const filteredRows = useMemo(
  () => rawRows.filter(r => r.region === selectedRegion),
  [rawRows, selectedRegion]
);
```
Without `useMemo`, that `.filter()` call runs on every render of the parent — including renders caused by something unrelated, like a tooltip hover state. With it, the filter only re-runs when `rawRows` or `selectedRegion` actually changes, and `filteredRows` keeps the same array identity in between — which also makes `React.memo` on a child component actually work, since the prop stops changing identity on unrelated renders.

**3. `useCallback`** — the same idea as `useMemo`, but for functions instead of values. A function defined inline inside a component body is a new function on every render, which breaks `React.memo` on any child it's passed to as a prop (like an `onClick` or `onFilterChange` handler).
```jsx
const handleRegionChange = useCallback(
  (region) => setSelectedRegion(region),
  []
);
```
```jsx
<RegionPicker onChange={handleRegionChange} />
```
If `RegionPicker` is wrapped in `React.memo` but receives a new `onChange` function reference every render, it re-renders anyway — `useCallback` is what keeps that reference stable.

**4. The order that actually matters** — reach for these in this sequence, not all at once:
- First, check whether the slow component is even re-rendering for a good reason. Open React DevTools' Profiler and look at what's actually re-rendering when you interact with the page.
- If a component with no relevant prop changes is re-rendering just because its parent did, wrap it in `React.memo`.
- If `React.memo` isn't helping because a prop is a freshly created array, object, or function each render, stabilize *that* with `useMemo` (for values) or `useCallback` (for functions) — don't skip straight to memoizing everything "just in case."

**5. The trade-off worth knowing** — all three add a comparison cost of their own (checking dependencies, checking props) in exchange for skipping a render or recalculation. On a handful of lightweight components, that overhead can cost more than the re-render it prevents. They earn their keep specifically on expensive work: a chart library re-rendering an SVG with thousands of points, a sort/filter over a large array, or a component tree deep enough that one unnecessary render cascades into dozens of child re-renders.

The pattern to avoid is wrapping every component and every inline function in memoization reflexively. Profile first, memoize the specific thing that's actually slow, and let the rest of the component tree re-render freely — React is fast enough at that by default.
