---
title: "Using the Page Visibility API to Pause Expensive Chart Animations and Polling When the Tab Isn't Active"
date: "2026-12-14"
tags: ["web-development", "react", "performance"]
excerpt: "Detecting when a browser tab is backgrounded with the Page Visibility API, so a dashboard's chart animations and data polling stop burning CPU and battery when nobody's looking at it."
---

A data dashboard with a live-updating chart often keeps animating and re-fetching data even after the reader has switched to another tab to check email. The browser still runs your JavaScript in a backgrounded tab (just slower), so a `setInterval` poll and a chart's redraw loop both keep firing for no benefit — burning CPU, battery, and API quota on a tab nobody's watching. The Page Visibility API gives you a direct signal for when that's happening, so you can pause the expensive parts instead of guessing.

**1. Read `document.hidden` to check the current state.** It's a boolean exposed on every `document` object, `true` the moment a tab is backgrounded, minimized, or covered by another window, with no setup required:
```javascript
console.log(document.hidden); // true if the tab isn't currently visible
```

**2. Listen for the `visibilitychange` event instead of polling the flag yourself.** The browser fires it every time the tab's visibility state flips in either direction:
```javascript
document.addEventListener("visibilitychange", () => {
  if (document.hidden) {
    console.log("Tab backgrounded — pause expensive work");
  } else {
    console.log("Tab visible again — resume");
  }
});
```

**3. Wrap it in a small React hook so any component can react to it.** This keeps the visibility logic in one place instead of re-implementing the listener on every dashboard widget:
```javascript
import { useEffect, useState } from "react";

function useIsTabVisible() {
  const [isVisible, setIsVisible] = useState(!document.hidden);

  useEffect(() => {
    const handleChange = () => setIsVisible(!document.hidden);
    document.addEventListener("visibilitychange", handleChange);
    return () => document.removeEventListener("visibilitychange", handleChange);
  }, []);

  return isVisible;
}
```

**4. Gate your polling interval behind it.** A chart that refreshes from an API every 10 seconds doesn't need to keep doing that while the tab is backgrounded — the data will still be there, just a little stale, by the time the reader comes back:
```javascript
function useLiveMetric(fetchMetric, intervalMs = 10000) {
  const isVisible = useIsTabVisible();

  useEffect(() => {
    if (!isVisible) return; // skip scheduling entirely while hidden

    const id = setInterval(fetchMetric, intervalMs);
    return () => clearInterval(id);
  }, [isVisible, fetchMetric, intervalMs]);
}
```

**5. Pause CSS or canvas-based chart animations the same way.** A looping CSS animation can be stopped with `animation-play-state: paused` toggled via a class, and a canvas-based chart running its own `requestAnimationFrame` loop should check `document.hidden` at the top of each frame and simply return early instead of scheduling the next one — `requestAnimationFrame` already throttles in background tabs, but an explicit check avoids wasted redraw work the moment it's allowed to run again.

**6. Do one immediate refresh on the way back, not just a resumed interval.** When `visibilitychange` fires with the tab newly visible, fire an immediate fetch before restarting the interval timer, so the reader sees current numbers right away instead of waiting out a full polling cycle for the first update.

This isn't about making the dashboard look different — it's entirely invisible to someone actively watching it. The payoff shows up in battery life on a laptop with a dozen background tabs, and in not hammering a rate-limited API with requests nobody's reading the results of.
