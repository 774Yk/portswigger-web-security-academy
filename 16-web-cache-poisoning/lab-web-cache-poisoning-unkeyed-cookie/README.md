# Web cache poisoning with an unkeyed cookie

## 1. Lab overview

The cache ignores cookies in its key, while the `fehost` cookie is reflected into the home-page HTML.

## 2. Objective

Poison the cache with a response that executes `alert(1)` in the visitor's browser.

## 3. Walkthrough

The lab description and cache-poisoning objective.

![Walkthrough screenshot 1](img/1.png)

The `fehost` cookie is reflected into the HTML.

![Walkthrough screenshot 2](img/2.png)

A cookie value closes the existing markup and injects an alert script.

![Walkthrough screenshot 3](img/3.png)

The poisoned response is served when the page is accessed again.

![Walkthrough screenshot 4](img/4.png)

Set `fehost` to a value that breaks out of the reflected context and injects an alert. Send the request without a cache-busting cookie so the malicious response is stored and later served to the visitor.

## 4. Implementation note

No standalone `exploit.py` is included because the lab requires interactive cache inspection and controlled request repetition in an HTTP client.
