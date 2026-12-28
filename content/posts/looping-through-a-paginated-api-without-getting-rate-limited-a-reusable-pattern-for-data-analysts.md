---
title: "Looping Through a Paginated API Without Getting Rate-Limited: A Reusable Pattern for Data Analysts"
date: "2026-12-28"
tags: ["web-development", "apis", "automation", "beginner"]
excerpt: "A small, reusable Python loop that pulls every page of a paginated API's results while backing off automatically when it gets a 429."
---

Pulling "all the records" from an API almost never means one request — it means looping through pages until the API tells you there are no more, while not hammering it so fast that it starts rejecting you. Most tutorials cover one half of that problem or the other. Here's a pattern that handles both at once.

**1. Start from the shape most APIs actually return.** A paginated response typically bundles your rows with a cursor or page token for the next request, rather than making you guess an offset:

```python
{
  "data": [ {"id": 1, "amount": 42.0}, {"id": 2, "amount": 17.5} ],
  "next_cursor": "eyJpZCI6Mn0=",
  "has_more": true
}
```

**2. Loop on the cursor the API gives you, not a counter you invented.** Incrementing your own `page = page + 1` works until the API changes its page size or starts returning results in a different order. Following the `next_cursor` field it hands back is more reliable because it's the API's own bookmark, not your guess at one.

```python
import requests
import time

def fetch_all_records(base_url, headers):
    records = []
    cursor = None

    while True:
        params = {"cursor": cursor} if cursor else {}
        response = requests.get(base_url, headers=headers, params=params)

        if response.status_code == 429:
            wait = int(response.headers.get("Retry-After", 5))
            time.sleep(wait)
            continue

        response.raise_for_status()
        payload = response.json()

        records.extend(payload["data"])

        if not payload.get("has_more"):
            break
        cursor = payload["next_cursor"]

    return records
```

**3. Honor `Retry-After` before you invent your own delay.** Many APIs send a `Retry-After` header on a `429` response telling you exactly how long to wait before trying again. Using that value instead of a fixed `time.sleep(1)` means you wait exactly as long as needed — no more, no less — and the `continue` statement above re-runs the same request rather than skipping that page's data.

**4. Add a small delay between successful requests too, not just after a 429.** A short pause (even 0.2–0.5 seconds) between calls keeps you comfortably under most APIs' rate limits in the first place, so you rarely hit the `429` branch at all:

```python
    time.sleep(0.3)  # placed right after a successful response, inside the loop
```

**5. Cap it with a safety limit while you're building the loop.** An off-by-one bug in your cursor logic can turn "pull all the records" into an infinite loop against someone else's server. Add a `max_pages` counter during development and remove it only once you've confirmed the loop terminates correctly on its own.

Once this pattern works against one paginated API, it's close to a drop-in fit for the next one — swap the field names for `data`/`next_cursor`/`has_more`, and the retry-and-backoff logic underneath barely changes.
