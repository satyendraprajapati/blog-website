---
title: "The Resize Observer API: Resizing Dashboard Charts Without a Window Resize Listener"
date: "2026-12-26"
tags: ["web-development", "javascript", "performance"]
excerpt: "ResizeObserver tells a chart when its own container changes size, which is a more accurate and cheaper signal than listening for window resize."
---

If you've built a chart or dashboard panel that needs to redraw when its container changes size, the instinctive approach is a `window.addEventListener("resize", ...)` handler. That works for browser window resizing, but it misses a lot of cases that actually matter in a data dashboard: a sidebar collapsing, a grid layout reflowing when a sibling panel loads its data, a container inside a CSS Grid changing track size without the window itself resizing at all. `ResizeObserver` watches the element directly, so it catches all of those.

**1. Create an observer and point it at the element you care about, not the window.**
```javascript
const chartContainer = document.querySelector(".chart-panel");

const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const { width, height } = entry.contentRect;
    redrawChart(width, height);
  }
});

observer.observe(chartContainer);
```
This fires whenever `chartContainer` itself changes size — whether that's a window resize, a flex sibling growing, or a layout toggle — without ever checking `window.innerWidth`.

**2. Use `contentRect` instead of re-measuring with `getBoundingClientRect()`.** The callback already hands you the new width and height in `entry.contentRect`, measured after layout has settled, so there's no need for a follow-up DOM read that could trigger a layout thrash.

**3. In React, wrap it in a `useEffect` and disconnect on cleanup.** The observer holds a reference to the DOM node, so it needs to be torn down when the component unmounts or the ref changes, same as any other subscription.
```javascript
useEffect(() => {
  const el = containerRef.current;
  if (!el) return;

  const observer = new ResizeObserver(([entry]) => {
    setSize({
      width: entry.contentRect.width,
      height: entry.contentRect.height,
    });
  });
  observer.observe(el);

  return () => observer.disconnect();
}, []);
```
Charting libraries that take explicit width/height props (rather than reading their container's size themselves) need exactly this pattern — observe the wrapper div, feed the measured size down as props.

**4. Debounce the redraw, not the observation.** `ResizeObserver` can fire multiple times during a single layout change (for instance, during a CSS transition), so if redrawing is expensive — recalculating a D3 layout, re-rendering a large SVG — debounce the actual redraw call inside the callback rather than trying to throttle the observer itself.
```javascript
let frame;
const observer = new ResizeObserver((entries) => {
  cancelAnimationFrame(frame);
  frame = requestAnimationFrame(() => redrawChart(entries[0].contentRect));
});
```
Wrapping the redraw in `requestAnimationFrame` batches rapid-fire callbacks into one redraw per paint, which is usually enough to keep things smooth without a separate debounce utility.

**5. It's a better fit than a `MutationObserver` or manual polling for "did my container change size."** A `MutationObserver` tells you when DOM nodes or attributes change, not when rendered size changes — a CSS-only resize (a flex item growing because a sibling shrank) wouldn't trigger one at all. `ResizeObserver` is purpose-built for exactly the size-change signal a responsive chart needs, and it's supported in every current browser without a polyfill.

For any dashboard built as a grid of resizable or collapsible panels, this is the one API that makes "the chart inside stays correctly sized" something the browser handles for you instead of something stitched together from window resize events and layout guesswork.
