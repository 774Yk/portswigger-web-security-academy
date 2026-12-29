# URL normalization

## 1. Lab overview

A reflected XSS in a not-found response becomes exploitable because the cache normalizes encoded and unencoded URL paths to the same key.

## 2. Objective

Exploit URL normalization to poison the cache with a payload that executes `alert(1)` in the victim’s browser.

## 3. Walkthrough

The lab description and the initial cache-key investigation.

![Walkthrough screenshot 1](img/1.png)

The Origin header is used as a cache-key oracle.

![Walkthrough screenshot 2](img/2.png)

A reflected XSS payload is found in a not-found response.

![Walkthrough screenshot 3](img/3.png)

The browser-visible response demonstrates the reflected injection point.

![Walkthrough screenshot 4](img/4.png)

The cache treats encoded and unencoded path forms as equivalent.

![Walkthrough screenshot 5](img/5.png)

The two URL representations produce the same cache key.

![Walkthrough screenshot 6](img/6.png)

The unencoded payload is sent repeatedly before the encoded form is requested.

![Walkthrough screenshot 7](img/7.png)

The normalized cache entry contains the reflected payload.

![Walkthrough screenshot 8](img/8.png)

The same normalization test is performed without the diagnostic header.

![Walkthrough screenshot 9](img/9.png)

The encoded URL is requested as the visitor-facing form.

![Walkthrough screenshot 10](img/10.png)

A random path prefix is added to produce the final cache-poisoning request.

![Walkthrough screenshot 11](img/11.png)

Key procedure:

- Locate the reflected XSS in the not-found response and compare the cache keys for encoded and unencoded payloads.
- Use a path containing the unencoded payload to populate the normalized cache entry.
- Request the fully URL-encoded path so the browser-safe form maps to the poisoned cache entry.
- Add a random prefix to the path when creating the final cache-poisoning request and deliver the encoded URL to the victim.

## 4. Implementation note

No standalone `exploit.py` is included because this lab requires interactive cache inspection, request shaping, and controlled cache-poisoning steps.
