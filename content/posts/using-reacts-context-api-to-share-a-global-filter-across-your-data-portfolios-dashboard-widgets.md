---
title: "Using React's Context API to Share a Global Filter Across Your Data Portfolio's Dashboard Widgets"
date: "2026-12-05"
tags: ["react", "web-development", "beginner"]
excerpt: "How to use React's built-in Context API so a date-range or category filter picked in one place updates every chart and table on a dashboard page, without passing props down through every component."
---

A dashboard page with a chart, a summary table, and a KPI card usually needs the same filter — a date range, a region, a category — applied to all three at once. The naive approach is to hold the filter state in the page component and pass it down as a prop to each widget. That works fine for three widgets. It stops working cleanly once a widget is nested two or three levels deep and every component in between has to accept and forward a prop it never actually uses itself — a pattern known as prop drilling. React's Context API exists specifically to skip that chain.

**1. Create a context for the filter value.** In a new file, `FilterContext.jsx`:

```jsx
import { createContext, useContext, useState } from "react";

const FilterContext = createContext(null);

export function FilterProvider({ children }) {
  const [dateRange, setDateRange] = useState({ start: null, end: null });
  const [region, setRegion] = useState("All");

  return (
    <FilterContext.Provider value={{ dateRange, setDateRange, region, setRegion }}>
      {children}
    </FilterContext.Provider>
  );
}

export function useFilters() {
  return useContext(FilterContext);
}
```

**2. Wrap the dashboard page in the provider, not the whole app.** Context only needs to cover the components that actually use it. Scoping it to the dashboard page — rather than wrapping it around your entire `App.jsx` — keeps the filter state out of pages that have nothing to do with it:

```jsx
function DashboardPage() {
  return (
    <FilterProvider>
      <RegionPicker />
      <RevenueChart />
      <OrdersTable />
    </FilterProvider>
  );
}
```

**3. Read and update the filter from any widget with one hook call.** Any component inside `FilterProvider` — no matter how deeply nested — can call `useFilters()` directly, with no props passed through its parents:

```jsx
function RevenueChart() {
  const { dateRange, region } = useFilters();
  const data = useMemo(
    () => filterSalesData(allSales, dateRange, region),
    [dateRange, region]
  );
  return <Chart data={data} />;
}
```

**4. Let the picker component update state without knowing who's listening.** The component that renders the actual dropdown or date picker just calls `setRegion` from the same hook — it doesn't need to know that a chart, a table, and a KPI card are all subscribed to that value and will re-render when it changes.

**5. Know when Context is the wrong tool.** Context re-renders every component that calls `useContext` whenever any value in the context changes, even if a given component only cares about one of several fields you bundled together. For a handful of dashboard widgets reading a couple of filter values, that's a non-issue. If you're building something with frequent, high-volume updates — live-streaming data, a text input that updates on every keystroke — a dedicated state library or splitting the filters into separate, more targeted contexts avoids unnecessary re-renders.

**6. Keep the URL in sync separately if filters need to be shareable.** Context solves cross-component state inside the page; it doesn't persist across a reload or make a filtered view linkable on its own. If you want someone to be able to share a link that reopens the dashboard with the same filter applied, you still need to sync the context value to the URL with `URLSearchParams` — Context and the URL are solving two different problems and often work best used together.

For a portfolio dashboard with a handful of coordinated widgets, Context is the right amount of machinery: no extra dependency to install, no boilerplate actions and reducers — just a provider, a hook, and one source of truth every widget reads from.
