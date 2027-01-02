---
title: "CSS Custom Properties: Design Tokens Your JavaScript (and Charts) Can Actually Read"
date: "2027-01-02"
tags: ["web-development", "css", "react"]
excerpt: "Why defining colors and spacing as CSS custom properties, instead of only Tailwind classes, matters once a chart library needs to read them in JavaScript."
---

Tailwind classes are great for styling elements, but they have a blind spot: a canvas- or SVG-based chart library doesn't know what `bg-emerald-600` means. It needs an actual color value in JavaScript. CSS custom properties (often called CSS variables) solve this by defining a design token once and making it readable from both your stylesheets and your scripts.

**1. Define your tokens once, at the root.** In `index.css`, alongside your Tailwind imports, declare the colors and spacing values your site reuses as custom properties on `:root`:
```css
:root {
  --color-accent: #2563eb;
  --color-accent-dark: #60a5fa;
  --chart-grid: #e5e7eb;
  --spacing-card: 1.25rem;
}

.dark {
  --color-accent: #60a5fa;
  --color-accent-dark: #2563eb;
  --chart-grid: #374151;
}
```
Because the values live in plain CSS, they automatically pick up your existing dark-mode class toggle — no duplicate JavaScript theme logic required.

**2. Reference them anywhere in CSS, including inside Tailwind with arbitrary values.** Tailwind's bracket syntax can point straight at a custom property:
```html
<div className="bg-[var(--color-accent)] p-[var(--spacing-card)]">
```
This keeps the single source of truth in one place instead of repeating a hex code across multiple Tailwind classes scattered through your components.

**3. Read the same value from JavaScript with `getComputedStyle`.** This is the part Tailwind classes alone can't do. A chart library like Recharts, D3, or a raw Canvas call needs an actual string, not a class name:
```js
function getToken(name) {
  return getComputedStyle(document.documentElement)
    .getPropertyValue(name)
    .trim();
}

const accentColor = getToken("--chart-grid"); // "#e5e7eb" or "#374151"
```
Call this inside the component that renders your chart, and the chart's gridlines or bar fill automatically match whichever theme — light or dark — is currently active, without hardcoding two separate color sets in your chart component.

**4. Re-read the token when the theme changes, not just on first render.** Since `getComputedStyle` only reflects the DOM at the moment you call it, a chart built once on mount will keep stale colors after a theme toggle. Watch for the change and re-read:
```jsx
useEffect(() => {
  const observer = new MutationObserver(() => {
    setGridColor(getToken("--chart-grid"));
  });
  observer.observe(document.documentElement, { attributes: true, attributeFilter: ["class"] });
  return () => observer.disconnect();
}, []);
```
A `MutationObserver` watching the `<html>` element's `class` attribute catches the exact moment your theme toggle adds or removes `dark`, which is more reliable than trying to guess the theme from React state alone.

**5. Keep the token list small and named by purpose, not by value.** Name things `--color-accent`, not `--blue-600` — the whole benefit disappears if you later want to change your accent color and the variable name no longer matches what it holds.

This pattern matters specifically because chart libraries render outside of Tailwind's reach — once you have even one chart, a gauge, or a canvas sparkline on your site, custom properties stop being a nice-to-have and become the one clean way to keep its colors in sync with everything else on the page.
