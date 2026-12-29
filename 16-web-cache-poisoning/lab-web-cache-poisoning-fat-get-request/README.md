# Web cache poisoning via a fat GET request

## 1. Lab overview

The application accepts a GET request body, but the cache key does not include that body.

## 2. Objective

Use a fat GET request to poison the cache with a response that executes `alert(1)` in the visitor’s browser.

## 3. Walkthrough

The lab description and the initial cache-key investigation.

![Walkthrough screenshot 1](img/1.png)

The Origin header is used to inspect the cache behavior.

![Walkthrough screenshot 2](img/2.png)

The home page reveals the JavaScript endpoint requested by the visitor.

![Walkthrough screenshot 3](img/3.png)

A GET request with a body and method override injects the callback value.

![Walkthrough screenshot 4](img/4.png)

The diagnostic request confirms that the malicious response was cached.

![Walkthrough screenshot 5](img/5.png)

The endpoint is poisoned again without the diagnostic Origin header.

![Walkthrough screenshot 6](img/6.png)

A normal request receives the cached response.

![Walkthrough screenshot 7](img/7.png)

The visitor’s home-page request executes the alert payload.

![Walkthrough screenshot 8](img/8.png)

Key procedure:

- Use the cache-key diagnostic behavior to find the cacheable geolocation JavaScript endpoint requested by the home page.
- Send a GET request with `X-Http-Method-Override: POST` and a body containing `callback=alert(1)`.
- Confirm the cached response with the diagnostic header, then repeat the poisoning request without the diagnostic header.
- Request the home page and verify that the visitor-facing JavaScript response executes the payload.

## 4. Implementation note

No standalone `exploit.py` is included because this lab requires interactive cache inspection, request shaping, and controlled cache-poisoning steps.
