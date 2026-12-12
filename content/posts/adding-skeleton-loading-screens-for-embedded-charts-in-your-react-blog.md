---
title: "Adding Skeleton Loading Screens for Embedded Charts in Your React Blog"
date: "2026-12-12"
tags: ["web-development", "react", "ux"]
excerpt: "Swapping a blank gap or spinner for a skeleton placeholder while a chart embed or async dashboard loads, so the page feels instant instead of broken."
---

A Recharts visualization, an embedded Power BI tile, or any component that fetches its own data before it can render all share the same awkward moment: there's a beat — sometimes half a second, sometimes much longer on a slow connection — where that part of the page is just empty space. A reader's first instinct when a chunk of a blog post is blank is to assume it's broken, not loading. A skeleton screen closes that gap.

**1. Build a skeleton that matches the shape of what's coming.** A skeleton isn't a generic spinner — it's a gray placeholder sized and shaped like the real content, so the layout doesn't jump when the data arrives. For a chart, that means a rectangle roughly the chart's aspect ratio, maybe with a couple of thin bars mimicking an axis label or legend.

```jsx
function ChartSkeleton() {
  return (
    <div className="animate-pulse rounded-lg bg-gray-200 dark:bg-gray-700 h-64 w-full" aria-hidden="true">
      <div className="h-4 w-24 bg-gray-300 dark:bg-gray-600 rounded m-4" />
    </div>
  );
}
```

Tailwind's `animate-pulse` class does the subtle fade in and out for you — no custom keyframes needed.

**2. Reserve the exact final size, not an approximation.** The single biggest mistake is giving the skeleton a slightly different height than the chart it's standing in for. If the skeleton is 240px tall and the rendered chart turns out to be 280px, the page still jumps the moment the real content swaps in — a layout shift that's just as jarring as having no skeleton at all, and one that actively hurts your Cumulative Layout Shift score. Measure the real component's rendered height first and hardcode that exact value on the skeleton's wrapper.

**3. Gate the swap on a simple loading state, not a timeout.** Track whether the chart's data has actually arrived, and swap the skeleton out only then:

```jsx
function ChartEmbed({ fetchData }) {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetchData().then(setData);
  }, [fetchData]);

  return data ? <RealChart data={data} /> : <ChartSkeleton />;
}
```

Resist the temptation to fake it with `setTimeout(() => setLoading(false), 500)` — on a fast connection that just adds artificial delay, and on a slow one it swaps to a half-rendered chart before the data is really there.

**4. Add `aria-live="polite"` to the container, not the skeleton itself.** Screen reader users get no value from being told "loading, loading, loading" as a skeleton pulses — but they do benefit from being told once that content has appeared. Put the live region on the wrapper that holds either the skeleton or the real chart, so assistive tech announces the state change exactly once, when the swap actually happens.

**5. Skip the skeleton entirely for anything that resolves in under ~150ms.** If a chart's data is bundled at build time or comes from a cache that resolves almost instantly, showing a skeleton for one render frame before immediately replacing it just adds a flicker. A short `if (typeof data !== 'undefined') return <RealChart data={data} />` guard before the loading branch keeps genuinely fast cases flicker-free, and reserves the skeleton for the cases where there's an actual wait worth smoothing over.

The payoff isn't just aesthetic — a page that shows structure immediately, even before the data lands, reads as responsive rather than slow, which matters more for how a post *feels* to read than the raw number of milliseconds behind the scenes.
