---
title: "Server-Sent Events Explained: Pushing Live Data to a Dashboard Without Polling or WebSockets"
date: "2026-12-04"
tags: ["web-development", "javascript", "beginner"]
excerpt: "When a dashboard only needs the server to push updates one way, Server-Sent Events give you a live-updating connection with far less setup than WebSockets."
---

A lot of "live dashboard" requirements are really just "tell the browser when something changed, without the browser having to ask." That's a one-way problem, but the default reach-for tools — polling on an interval, or a full WebSocket connection — either waste requests or bring in two-way infrastructure you don't need. Server-Sent Events (SSE) sit in between: a single, long-lived HTTP connection the server pushes text events down, with a browser API that's a few lines long.

**1. The server just keeps an HTTP response open and writes event-formatted text to it.** No special protocol or handshake — SSE is plain HTTP with a specific content type and a particular text format:
```
Content-Type: text/event-stream

data: {"metric": "active_users", "value": 482}

data: {"metric": "active_users", "value": 491}

```
Each `data:` line (blank line between events) is one message. A minimal Node/Express endpoint looks like this:
```javascript
app.get('/events', (req, res) => {
  res.set({
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache',
    Connection: 'keep-alive',
  });
  const interval = setInterval(() => {
    res.write(`data: ${JSON.stringify({ value: Math.random() })}\n\n`);
  }, 2000);
  req.on('close', () => clearInterval(interval));
});
```

**2. On the browser side, `EventSource` handles the connection and reconnection for you.** No manual fetch loop, no retry logic to write — the browser keeps the connection open and automatically reconnects if it drops:
```javascript
const stream = new EventSource('/events');
stream.onmessage = (event) => {
  const { value } = JSON.parse(event.data);
  updateChart(value);
};
```
That automatic reconnect is the single biggest practical advantage over rolling your own polling — a flaky network or a server restart doesn't need any extra code to recover from.

**3. Use named events when a dashboard needs more than one kind of update.** A plain `data:` line triggers `onmessage`, but adding an `event:` line lets the client listen for specific types instead of parsing a type field out of every payload:
```
event: metric-update
data: {"metric": "active_users", "value": 491}

event: alert
data: {"message": "Error rate above threshold"}
```
```javascript
stream.addEventListener('alert', (e) => showAlertBanner(JSON.parse(e.data)));
```

**4. Know the real limitation: it's one-way, server-to-client only.** If the dashboard also needs to send filter changes or commands back to the server, that still goes over a normal `fetch` call — SSE doesn't replace it, it just handles the push side. That's usually fine for a dashboard, since the filter change itself is a one-off request, not something that needs a persistent connection.

**5. Watch the per-browser connection limit on HTTP/1.1.** Browsers cap concurrent connections to the same origin at six over HTTP/1.1, and each open `EventSource` counts as one — so five open tabs on the same dashboard can exhaust the limit and silently stall. Serving over HTTP/2, which doesn't share this per-origin cap, avoids the problem entirely and is worth confirming if you deploy on a platform like Vercel that supports it by default.

**6. Always send a comment line periodically to keep intermediate proxies from timing out the connection.** A line starting with `:` is ignored by `EventSource` but counts as traffic, which stops load balancers and some corporate proxies from closing an idle-looking connection:
```javascript
setInterval(() => res.write(': keep-alive\n\n'), 25000);
```

For a dashboard that just needs to reflect server-side changes as they happen — a metric ticking up, a new row landing, a status flipping — SSE gets you there with a fraction of the moving parts a WebSocket setup requires.
