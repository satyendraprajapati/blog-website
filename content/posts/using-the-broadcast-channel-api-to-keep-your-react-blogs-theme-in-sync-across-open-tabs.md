---
title: "Using the Broadcast Channel API to Keep Your React Blog's Theme in Sync Across Open Tabs"
date: "2026-12-27"
tags: ["web-development", "react", "javascript"]
excerpt: "How to make a dark/light toggle update instantly in every open tab of your site, using the Broadcast Channel API instead of a polling loop or a backend."
---

A `localStorage`-backed theme toggle persists a visitor's choice between visits, but it has a gap: if someone has your blog open in two tabs and flips to dark mode in one, the other tab stays light until they manually refresh it. `localStorage` writes don't notify other tabs on their own in any way components can easily react to. The Broadcast Channel API closes that gap with a few lines of code and no server involved.

**1. A `BroadcastChannel` is a same-origin message bus between tabs.** Any tab that creates a channel with the same name can post messages to it, and every *other* tab with a channel of that name receives them — a tab never receives its own messages back, which avoids an infinite loop by default.
```js
const channel = new BroadcastChannel("theme-sync");
```

**2. Post a message whenever the toggle changes the theme.** Extend the toggle handler from a typical dark/light setup so that, alongside updating the DOM class and `localStorage`, it also tells other tabs what just happened:
```jsx
function toggle() {
  const next = !isDark;
  document.documentElement.classList.toggle("dark", next);
  localStorage.setItem("theme", next ? "dark" : "light");
  channel.postMessage({ theme: next ? "dark" : "light" });
  setIsDark(next);
}
```

**3. Listen for messages in the component that owns the theme state.** A `useEffect` that subscribes once on mount applies an incoming message the same way a user action would, then cleans up the listener on unmount:
```jsx
useEffect(() => {
  function handleMessage(event) {
    const { theme } = event.data;
    document.documentElement.classList.toggle("dark", theme === "dark");
    setIsDark(theme === "dark");
  }
  channel.addEventListener("message", handleMessage);
  return () => channel.removeEventListener("message", handleMessage);
}, []);
```
Now flipping the toggle in one tab updates every other open tab within the same event loop tick — no refresh, no delay the user would notice.

**4. Close the channel when it's no longer needed, if you create it inside a component.** If the channel is module-scoped (created once, outside any component, as in step 1) it can simply live for the page's lifetime. If you instead create one per component instance, call `channel.close()` in the same cleanup function that removes the listener, so tabs don't accumulate open channels across remounts.

**5. Fall back gracefully for the rare browser without support.** Broadcast Channel has been in every major browser for years, but it's cheap insurance to guard the constructor call rather than let a `ReferenceError` take down the whole toggle on an unsupported one:
```js
const channel = typeof BroadcastChannel !== "undefined"
  ? new BroadcastChannel("theme-sync")
  : null;
```
Everywhere else, just check `channel?.postMessage(...)` before sending.

**6. The same pattern generalizes past theme.** A "mark post as read" flag, a logged-in/out state change, or a filter preference on a dashboard page all have the same shape — one tab changes something that's meant to be shared, and every other tab should reflect it immediately rather than on the next page load. Broadcast Channel is the right tool for all of them, without reaching for `localStorage`'s `storage` event, which only fires in *other* tabs and comes with its own quirks around timing and payload size.

It's a small addition, but it's the kind of polish that makes a site feel like a coherent application rather than a collection of independent pages that happen to share a database.
