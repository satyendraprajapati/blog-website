---
title: "Understanding JWTs: What's Inside the Token Your Dashboard API Sends"
date: "2026-12-22"
tags: ["web-development", "apis", "beginner"]
excerpt: "A JSON Web Token looks like gibberish but is actually three readable, unencrypted chunks of JSON -- here's how to decode one and why that changes where you should (and shouldn't) store it."
---

If you've ever logged into an internal dashboard or API and gotten back a long string starting with `eyJ`, you've been handed a JSON Web Token, or JWT. It looks encrypted, which leads a lot of analysts to treat it like an opaque password and move on. It isn't encrypted — and knowing that changes how carefully you should handle it.

**1. A JWT is three Base64-encoded chunks, not one blob.** Split on the two dots and you get a header, a payload, and a signature: `header.payload.signature`. The header and payload are just Base64-encoded JSON — anyone can decode them in two lines of JavaScript or paste the token into a site like jwt.io to read it instantly. Only the signature actually requires a secret key to verify.

```javascript
function decodeJwtPayload(token) {
  const payload = token.split(".")[1];
  const json = atob(payload.replace(/-/g, "+").replace(/_/g, "/"));
  return JSON.parse(json);
}

decodeJwtPayload(myToken);
// { sub: "user_123", role: "analyst", exp: 1798473600, iat: 1798470000 }
```

**2. The payload usually tells you who the token is for and when it expires.** Common fields: `sub` (the subject, usually a user ID), `exp` (expiration, as a Unix timestamp), `iat` (issued-at time), and often custom claims like `role` or `tenant_id` that an API uses to decide what you're allowed to see. If your script is getting mysterious 401 errors partway through a long data pull, decoding the token and checking `exp` against the current time is the first thing to check — tokens are often only valid for 15–60 minutes.

**3. The signature is what you can't fake — and don't need to verify yourself.** The server that issued the token signed it with a secret key, and that same server checks the signature on every request. As a consumer calling an API, you never need to verify the signature yourself; you just attach the token to your requests (almost always as `Authorization: Bearer <token>`) and let the server do the checking. If a request fails with "invalid signature," it usually means the token was altered, truncated when you copied it, or issued by a different environment (test vs. production) than the one you're calling.

**4. Because the payload is readable, never put secrets in it.** Don't expect a JWT to hide anything from the person holding it — if a token includes an internal email address, a customer ID, or an entitlement flag, anyone with the token string can read that field even if they can't change it undetected. Treat the payload like a name tag, not a locked box.

**5. Where you store a JWT in a browser matters more than people assume.** `localStorage` is the most common place analysts reach for when building a quick internal dashboard, but it's readable by any JavaScript running on the page — including a malicious script pulled in through a compromised dependency (an XSS attack). An `httpOnly` cookie set by the server is far safer for a long-lived session token because client-side JavaScript can't read it at all. For a short-lived token used only for API calls from your own script, keeping it in memory (a variable, not storage) for the life of the script is usually safer still, since it disappears when the process ends.

**6. An expired token isn't a crisis — most APIs support a refresh flow.** Rather than re-logging in by hand every time a token expires mid-script, check whether the API gives you a separate, longer-lived "refresh token." Exchanging that for a new access token is typically one extra API call, and automating it is far less fragile than hardcoding a token that goes stale in an hour.

The next time an API handshake fails and all you have is a wall of Base64, remember it's not a secret you need a key to crack — just decode it and read what it actually says.
