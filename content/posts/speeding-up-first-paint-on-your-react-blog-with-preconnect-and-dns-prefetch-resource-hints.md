---
title: "Speeding Up First Paint on Your React Blog with preconnect and dns-prefetch Resource Hints"
date: "2026-12-21"
tags: ["web-development", "performance", "react", "beginner"]
excerpt: "A blog post embedding Google Fonts, Plausible analytics, and a Giscus comment iframe makes three separate cross-origin connections the browser doesn't know about until it parses far enough to find them -- resource hints tell it to start early."
---

A typical post on a data-analysis blog isn't just your own HTML, CSS, and JS — it's also a font from Google Fonts, an analytics script from Plausible, maybe a Giscus comment widget loaded as an iframe. Each of those lives on a different domain, and each one costs a DNS lookup, a TLS handshake, and a connection setup before the browser can even request the actual file. Normally the browser only discovers it needs that connection once it parses far enough down the HTML to find the `<script>` or `<link>` tag referencing it. Resource hints let you tell the browser about that connection before it gets there.

**1. `dns-prefetch` resolves the domain name early, and that's all it does.** It's the cheapest hint — just a DNS lookup, run in the background as soon as the browser sees the tag, regardless of whether that domain ends up being used on this particular page:

```html
<link rel="dns-prefetch" href="https://plausible.io" />
```

**2. `preconnect` does the full handshake — DNS, TCP, and TLS — not just the name lookup.** It's more expensive for the browser to do speculatively, so it's worth reserving for domains you're confident are actually used on every page, like a font host or your analytics script, rather than something conditional like a comment widget that only loads once a reader scrolls to it:

```html
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
```

The `crossorigin` attribute matters for font files specifically — fonts are fetched in anonymous mode, and omitting it means the browser opens a second, separate connection anyway, defeating the hint.

**3. Put these in `index.html`, not inside a React component.** Resource hints only help if the browser sees them while still parsing the initial document — by the time a React component mounts and tries to inject one into `<head>` with a side effect, the connection it's hinting at may already be mid-flight from the actual resource request. Add them directly to `index.html`, right after the `<meta charset>` tag:

```html
<head>
  <meta charset="UTF-8" />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link rel="dns-prefetch" href="https://plausible.io" />
  <link rel="dns-prefetch" href="https://giscus.app" />
  ...
</head>
```

**4. Don't hint every third-party domain you can think of.** Each `preconnect` the browser actually honors ties up a socket and a bit of CPU doing a handshake that goes to waste if nothing ends up using it. Four or five is already pushing it — hint the handful of domains that load on effectively every page view, and leave anything conditional (an embed that only appears on some posts) unhinted.

**5. Confirm it's working in the Network tab, not just by eyeballing the HTML.** Open DevTools, reload a post, and check the **Timing** tab for a request to one of your hinted domains — a successful preconnect shows the connection setup (DNS, TLS) finishing well before the actual resource request starts, rather than all of it happening back-to-back at request time.

**6. Re-check this list whenever a third-party embed changes.** Swap analytics providers or drop a widget later, and a stale `preconnect` to a domain nothing loads from anymore isn't just dead weight — it's the exact waste described in step 4, just self-inflicted instead of over-hinted from the start.

It's a handful of `<link>` tags, not a rewrite, but on a content site where every post pulls in a small stack of third-party origins, shaving the connection setup off those requests is one of the cheaper wins available before reaching for bigger changes like code-splitting or self-hosting assets.
