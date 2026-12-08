---
title: "Cancelling Stale API Requests in a React Data Dashboard with AbortController and a Custom Hook"
date: "2026-12-08"
tags: ["web-development", "react", "performance", "beginner"]
excerpt: "Switching filters fast can let an old, slow API response arrive after a newer one and silently overwrite it with stale data — AbortController stops that race before it happens."
---

A dashboard with a region or date-range dropdown usually fetches new data every time the selection changes. Click through three regions quickly and three requests go out, but they don't necessarily come back in order — if the first one is slow and the third one is fast, the first response can land last and overwrite the correct, current data with stale numbers from a selection nobody's looking at anymore. `AbortController` cancels the in-flight requests that are no longer needed, so only the response for the current selection ever gets used.

**1. The race condition is easy to miss in testing.** On a fast connection, requests usually resolve in the order they were sent, so the bug hides. It shows up in production on slower networks or flaky mobile connections, as a dashboard that occasionally displays data that doesn't match the selected filter — and it's hard to reproduce on demand, which makes it worth preventing rather than debugging later.

**2. `AbortController` gives you a signal you can pass straight to `fetch`.** Creating one and passing its `signal` into the request options lets you cancel that specific request later by calling `.abort()`, which makes `fetch` reject with an `AbortError` instead of completing normally.

```javascript
const controller = new AbortController();

fetch(`/api/sales?region=${region}`, { signal: controller.signal })
  .then((res) => res.json())
  .then(setData);

// later, if a newer request supersedes this one:
controller.abort();
```

**3. Wrap the pattern in a custom hook so every dashboard widget gets it for free.** Writing the abort-and-cleanup logic inline in every component that fetches data is repetitive and easy to get wrong. A small `useFetch` hook centralizes it once:

```javascript
import { useState, useEffect } from "react";

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const controller = new AbortController();
    setLoading(true);

    fetch(url, { signal: controller.signal })
      .then((res) => res.json())
      .then((json) => {
        setData(json);
        setLoading(false);
      })
      .catch((err) => {
        if (err.name !== "AbortError") console.error(err);
      });

    return () => controller.abort();
  }, [url]);

  return { data, loading };
}
```

**4. The cleanup function is what actually prevents the race.** Every time `url` changes, React runs the previous effect's cleanup before the new one — which calls `.abort()` on the old controller before the new request even starts. That old request's `.then()` chain never gets a chance to call `setData` with the stale response, because it rejects into the `.catch()` block instead.

**5. Always check for `AbortError` before logging or showing an error.** Aborting a request deliberately still rejects the promise, so an unconditional `.catch(err => showErrorToast(err))` will flash a false error every single time the user changes a filter — which is exactly the kind of bug that looks like a backend problem until someone reads the stack trace. Checking `err.name !== "AbortError"` filters out the cancellations you caused on purpose.

**6. This complements debouncing — it doesn't replace it.** Debouncing delays firing a request until typing or clicking pauses, which cuts down how many requests go out in the first place. `AbortController` handles the requests that do go out, making sure an old one can't clobber a new one. A filter dropdown that switches instantly (no debounce needed) still benefits from aborting; a text search benefits from both together.

**7. It works the same way with `axios` and other libraries, just with different wiring.** `axios` accepts the same native `AbortController` signal as of recent versions, so the hook above ports over by swapping the `fetch` call for an `axios.get(url, { signal: controller.signal })` — the cleanup-triggers-abort mechanism in `useEffect` doesn't change at all.

It's a small addition to a data-fetching hook, but without it, a dashboard that feels responsive during a demo can quietly show the wrong numbers in front of a slower network — exactly the kind of bug that erodes trust in a report once someone notices.
