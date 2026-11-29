---
title: "HTTP Status Codes Explained for Data Analysts: What 200, 404, and 429 Actually Mean"
date: "2026-11-29"
tags: ["web-development", "apis", "beginner"]
excerpt: "A short guide to the HTTP status codes you'll actually run into while pulling data from an API, and what each one tells you to fix."
---

If you've ever pulled data from an API in Python or Power Query and gotten nothing back, the status code sitting in the response is usually telling you exactly what went wrong — if you know what it means. You don't need all 60+ codes, just the handful that show up constantly.

**1. `200 OK` means the request worked, full stop.** The server received your request, understood it, and sent back the data. If you're getting a `200` but the response body looks empty or wrong, the problem isn't the connection — it's the URL, parameters, or how you're parsing the response.

**2. `201 Created` shows up when you're writing data, not reading it.** You'll mostly see `200` when pulling data, but if you ever use an API to submit something (a form, a new record), `201` confirms it was created rather than just acknowledged.

**3. `400 Bad Request` means the server didn't understand what you sent.** This is almost always something in your request — a missing required parameter, a malformed date format, or invalid JSON in the body. Check your request's structure before assuming the API itself is broken.

```text
GET /api/sales?start_date=2026-13-01   → 400 Bad Request (month 13 doesn't exist)
```

**4. `401 Unauthorized` and `403 Forbidden` are both permission problems, but different ones.** `401` means you haven't authenticated at all — a missing or invalid API key or token. `403` means you *are* authenticated, but your account isn't allowed to access that specific resource. If you just got a key and you're seeing `401`, check the key itself and how you're sending it (often an `Authorization: Bearer` header). If you're seeing `403`, the key works but your account's permissions don't cover that endpoint.

**5. `404 Not Found` usually means a typo, not a dead API.** This is the most common one people over-interpret as "the whole service is down." Nine times out of ten it's a wrong URL path, a resource ID that doesn't exist, or an endpoint that changed in a newer API version. Double-check the exact path against the documentation before concluding anything's broken on the server side.

**6. `429 Too Many Requests` means you're being rate-limited.** APIs cap how many calls you can make in a given window to protect their servers. If you're looping through hundreds of lookups and start seeing `429`s partway through, the fix is to slow down — add a short delay between calls — not to retry immediately, which usually just extends the lockout.

```python
import time
import requests

response = requests.get(url)
if response.status_code == 429:
    time.sleep(5)
    response = requests.get(url)
```

**7. `500 Internal Server Error` and `503 Service Unavailable` are on them, not you.** A `500` means something broke on the server while handling a request that was otherwise fine — there's nothing wrong with how you asked. A `503` means the service is temporarily down or overloaded. Both are worth a short retry after a pause, but repeated failures mean it's time to check the provider's status page rather than rewriting your request.

Once you get used to glancing at the status code first, debugging a failed data pull stops being guesswork — it tells you immediately whether to fix your request, fix your credentials, or just wait it out.
