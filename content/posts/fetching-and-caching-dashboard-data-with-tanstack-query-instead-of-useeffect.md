---
title: "Fetching and Caching Dashboard Data with TanStack Query Instead of useEffect"
date: "2026-12-15"
tags: ["web-development", "react", "data-fetching"]
excerpt: "A hand-rolled useEffect fetch works until a dashboard needs caching, refetching, and loading states for more than one panel -- TanStack Query handles all three for free."
---

A `useEffect` plus `fetch` plus a few `useState` calls is enough to get one chart's data onto the page, and that's the pattern most React data-portfolio tutorials reach for first. It stops being enough the moment a dashboard has more than one panel pulling from the same API, or a filter that should refetch without a full-page flash of "Loading…" every time. TanStack Query (formerly React Query) is a dedicated data-fetching library built around exactly that gap, and it's a different tool from the AbortController-based custom hook pattern — it replaces the hook entirely rather than improving it.

**1. A query replaces the fetch-plus-three-useState pattern with one hook.** Instead of manually tracking data, loading, and error state, `useQuery` gives you all three from a single call, keyed by a query key that identifies what's being fetched:

```jsx
import { useQuery } from '@tanstack/react-query'

function RevenueByRegion() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['revenue', 'by-region'],
    queryFn: () => fetch('/api/revenue?group=region').then(res => res.json()),
  })

  if (isLoading) return <p>Loading…</p>
  if (error) return <p>Something went wrong.</p>
  return <Chart data={data} />
}
```

**2. The query key is what makes caching automatic.** Any two components that call `useQuery` with the same key share the same cached result — if your dashboard has a KPI card and a chart both built from `['revenue', 'by-region']`, the second one reuses the first's data instead of firing a duplicate request. Change a filter and include it in the key (`['revenue', 'by-region', selectedYear]`), and TanStack Query treats it as a distinct cache entry, fetching fresh data for a new year while instantly re-showing the cached result if the visitor flips back to a year they'd already selected.

**3. Stale data shows immediately while fresh data loads behind it.** By default, a query refetches in the background on mount and on window refocus, but it keeps rendering the previous result while that happens instead of clearing the screen back to a loading spinner. That single behavior is what a hand-rolled `useEffect` hook usually gets wrong first — without deliberately tracking "is this a refetch or a first load," every filter change flashes the whole panel blank, even when the new data is nearly identical to what was already on screen.

**4. `staleTime` controls how aggressively it refetches.** A dashboard built on a dataset that updates once a day doesn't need TanStack Query's default behavior of refetching on every window refocus — set `staleTime` on the query to tell it how long cached data should be treated as still fresh:

```jsx
useQuery({
  queryKey: ['revenue', 'by-region'],
  queryFn: fetchRevenue,
  staleTime: 1000 * 60 * 60, // treat data as fresh for 1 hour
})
```

**5. Mutations and query invalidation replace manual refetch-after-save logic.** If your portfolio site has any write path — a contact form hitting an endpoint, a "save this view" button — `useMutation` runs the request and lets you call `queryClient.invalidateQueries` on success, which marks related queries stale and triggers their refetch automatically instead of you writing a manual "refetch the dashboard after the form submits" callback.

**6. It's additive, not a rewrite.** TanStack Query doesn't replace React Router, Context, or your chart library — it sits specifically at the data-fetching layer, wrapping your app in a `QueryClientProvider` once at the root and then handling fetch lifecycle wherever `useQuery` gets called. A portfolio site with two or three API-backed panels can adopt it one `useEffect` hook at a time rather than converting everything at once.

The tradeoff is a new dependency and a slightly different mental model — caching and background refetching happen for you, which is less obvious to a reader of your code than an explicit `useEffect`, but it's also exactly the behavior most hand-rolled fetch hooks end up reimplementing badly once a dashboard outgrows its first chart.
