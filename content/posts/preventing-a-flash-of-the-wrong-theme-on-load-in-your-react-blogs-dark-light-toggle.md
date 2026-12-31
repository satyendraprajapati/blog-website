---
title: "Preventing a Flash of the Wrong Theme on Load in Your React Blog's Dark/Light Toggle"
date: "2026-12-31"
tags: ["react", "css", "web-development", "performance"]
excerpt: "Why a React dark/light toggle flashes the wrong theme for a split second on page load, and the inline-script fix that stops it."
---

If your blog's theme toggle works fine once the page has loaded, but every reload briefly flashes light mode before snapping to dark, you've hit one of the most common CSS/React timing bugs: the "flash of incorrect theme," or FOIT's cousin for color schemes. It happens because of the order things actually run in the browser.

**1. Understand why it happens.** Your HTML and CSS load and paint first. Only after that does your JavaScript bundle download, parse, and run — which is when a `useEffect` reading `localStorage` and setting a `dark` class on `<html>` actually fires. For that gap, however short, the page renders with whatever the default theme is, regardless of what the user picked last time.

**2. The fix is to stop relying on React for the first paint.** You can't make React run before the browser paints, so move the theme decision out of React entirely and into a tiny inline `<script>` tag placed in `index.html`, before anything else loads:
```html
<script>
  (function () {
    const stored = localStorage.getItem("theme");
    const prefersDark = window.matchMedia("(prefers-color-scheme: dark)").matches;
    const theme = stored || (prefersDark ? "dark" : "light");
    document.documentElement.classList.toggle("dark", theme === "dark");
  })();
</script>
```
Because this runs synchronously, inline, before the rest of the page renders, the `dark` class is already on `<html>` by the time the browser paints anything — there's no gap left for the wrong theme to flash in.

**3. Keep your React ThemeToggle component as the source of truth for changes, not initial load.** Your component still reads and writes `localStorage` and toggles the class when the user clicks the toggle — that logic doesn't change. The inline script only handles the very first render; everything after that is normal React state management.

**4. Watch for a hydration mismatch warning if you're pre-rendering.** If your build prerenders HTML (via a plugin, or a framework with SSR), React may complain that the server-rendered class list doesn't match what the inline script set client-side. The usual fix is to read the class Attribute directly from `document.documentElement` on mount instead of defaulting your component's state to `"light"`, so React's first client render agrees with what's already on the page.

**5. Test it correctly — a hot reload won't show the bug.** The flash only appears on a true cold load (hard refresh or first visit), because that's the only time there's a real gap between CSS paint and JS execution. Toggling themes during development with Vite's HMR active will never reproduce it, which is why this one is easy to ship without noticing.

It's a small fix — a dozen lines in `index.html` — but it's the difference between a toggle that feels instant and one that visibly flickers every single time someone opens the site.
