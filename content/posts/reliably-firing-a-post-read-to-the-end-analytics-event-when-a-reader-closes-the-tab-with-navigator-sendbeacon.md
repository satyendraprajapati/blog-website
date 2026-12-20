---
title: "Reliably Firing a 'Post Read to the End' Analytics Event When a Reader Closes the Tab With navigator.sendBeacon"
date: "2026-12-20"
tags: ["web-development", "javascript", "analytics"]
excerpt: "A normal fetch() call to log a page-leave analytics event gets cancelled the instant a tab closes -- navigator.sendBeacon is the browser API built specifically to survive that moment."
---

Knowing which posts people actually finish reading is more useful than knowing which ones they merely opened, but the obvious way to track it — fire a request when the page unloads — is exactly the moment browsers are least willing to cooperate. A regular `fetch()` or `XMLHttpRequest` call started in a `beforeunload` or `unload` handler frequently never reaches the server, because the browser is already tearing down the page and cancels in-flight requests. `navigator.sendBeacon` exists specifically to survive that window.

**1. What makes `sendBeacon` different.** Instead of opening a connection and waiting for a response like `fetch` does, `sendBeacon` hands the request off to the browser itself, which guarantees it gets sent asynchronously in the background — even after the page that queued it is gone. It also doesn't block the unload, so it can't make a tab feel slow to close the way a synchronous `XMLHttpRequest` would.

**2. The basic call.** It takes a URL and a small payload, and returns `true` if the browser accepted it for delivery (not whether the server received it):
```javascript
navigator.sendBeacon(
  "/api/track",
  JSON.stringify({ event: "post_read_complete", slug: "your-post-slug" })
);
```
A plain object won't work directly — `sendBeacon` expects a string, `Blob`, `FormData`, or similar, so stringify JSON payloads yourself first.

**3. Trigger it on `visibilitychange`, not `unload`.** `unload` and `beforeunload` are unreliable on mobile browsers and actively disable the back/forward cache in some engines, which hurts performance for every visitor, not just the one leaving. The more reliable signal is the page becoming hidden:
```javascript
document.addEventListener("visibilitychange", () => {
  if (document.visibilityState === "hidden") {
    const scrollPercent = Math.round(
      (window.scrollY / (document.body.scrollHeight - window.innerHeight)) * 100
    );
    navigator.sendBeacon(
      "/api/track",
      JSON.stringify({ event: "post_left", scrollPercent, slug: window.location.pathname })
    );
  }
});
```
This fires on a tab switch, a tab close, or the browser minimizing — not just a full page unload — so you end up with a far more complete picture of how far people actually scrolled before they left.

**4. Keep the payload small.** Beacons are capped at roughly 64KB total per page, shared across every beacon you send. For analytics that's rarely a constraint, but it rules out sending anything like a full DOM snapshot or an entire interaction log in one call.

**5. Fall back gracefully for the rare browser without it.** Support is effectively universal now, but guard the call anyway so a missing API doesn't throw:
```javascript
if (navigator.sendBeacon) {
  navigator.sendBeacon(url, data);
} else {
  fetch(url, { method: "POST", body: data, keepalive: true });
}
```
`fetch` with `keepalive: true` is the modern equivalent fallback — it tells the browser to keep the request alive past page unload the same way `sendBeacon` does natively.

**6. It's a data source, not a dashboard.** `sendBeacon` only gets the event to your endpoint reliably — you still need something on the receiving end to store and aggregate it, whether that's a custom event in a tool like Plausible or your own small logging endpoint. Pair it with whatever analytics setup you already have rather than treating it as a complete tracking solution on its own.
