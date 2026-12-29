# Parameter cloaking

## 1. Lab overview

The cache excludes an analytics parameter from its key while the backend parses repeated parameters differently.

## 2. Objective

Use parameter cloaking to poison the cache with a response that executes `alert(1)` in the visitor’s browser.

## 3. Walkthrough

The lab description and the initial cache-key investigation.

![Walkthrough screenshot 1](img/1.png)

The Origin header is used as a cache-key oracle.

![Walkthrough screenshot 2](img/2.png)

A reflected parameter is identified in the response.

![Walkthrough screenshot 3](img/3.png)

Param Miner discovers the excluded `utm_content` parameter.

![Walkthrough screenshot 4](img/4.png)

The reflected value is not present in the cache key.

![Walkthrough screenshot 5](img/5.png)

The response shows the parameter-cloaking behavior.

![Walkthrough screenshot 6](img/6.png)

The geolocation callback is identified as a cacheable endpoint.

![Walkthrough screenshot 7](img/7.png)

The callback parameter can be used as an injection point.

![Walkthrough screenshot 8](img/8.png)

A cloaked request combines the keyed callback with a second callback value.

![Walkthrough screenshot 9](img/9.png)

The cache key contains the benign callback while the backend uses the final value.

![Walkthrough screenshot 10](img/10.png)

The poisoned response is observed through the home page.

![Walkthrough screenshot 11](img/11.png)

The poisoning request is repeated without the diagnostic Origin header.

![Walkthrough screenshot 12](img/12.png)

The home page loads the poisoned callback and triggers the payload.

![Walkthrough screenshot 13](img/13.png)

The final lab state confirms the cache-poisoning result.

![Walkthrough screenshot 14](img/14.png)

The poisoned response is served to the visitor.

![Walkthrough screenshot 15](img/15.png)

The victim-facing result is visible after the cached callback is requested.

![Walkthrough screenshot 16](img/16.png)

The lab is solved after the targeted cache entry is poisoned.

![Walkthrough screenshot 17](img/17.png)

Key procedure:

- Use the `Origin` header and the cache-key diagnostic behavior to identify which parts of the request are keyed.
- Use Param Miner to discover the excluded `utm_content` parameter and confirm that its value is reflected.
- Identify the `callback` parameter on `/js/geolocate.js` and use a semicolon to provide a second callback value.
- Poison the cache while retaining the benign keyed value, then repeat the request without the diagnostic header so the visitor receives the poisoned response.

## 4. Implementation note

No standalone `exploit.py` is included because this lab requires interactive cache inspection, request shaping, and controlled cache-poisoning steps.
