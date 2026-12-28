# Web cache poisoning via an unkeyed query string

## 1. Lab overview

The query string is not included in the cache key, allowing a reflected query payload to be stored for the home page.

## 2. Objective

Poison the home page with a response that executes `alert(1)` in the visitor's browser.

## 3. Walkthrough

The lab description and unkeyed-query objective.

![Walkthrough screenshot 1](img/1.png)

The cache key is displayed with `Pragma: x-get-cache-key`.

![Walkthrough screenshot 2](img/2.png)

Headers are added to create a cache-busting request.

![Walkthrough screenshot 3](img/3.png)

The `Origin` header acts as a cache buster.

![Walkthrough screenshot 4](img/4.png)

The query string is reflected in the response.

![Walkthrough screenshot 5](img/5.png)

A reflected query payload produces an alert.

![Walkthrough screenshot 6](img/6.png)

The poisoned response remains after the cache is hit.

![Walkthrough screenshot 7](img/7.png)

The payload is requested without the cache-buster header.

![Walkthrough screenshot 8](img/8.png)

The victim page displays the final alert.

![Walkthrough screenshot 9](img/9.png)

The final cached response is confirmed.

![Walkthrough screenshot 10](img/10.png)

Use `Pragma: x-get-cache-key` to inspect the key, choose a keyed `Origin` cache buster, and place an XSS payload in the unkeyed query string. Once cached, request the home page without the cache-busting header.

## 4. Implementation note

No standalone `exploit.py` is included because the solution requires iterative cache-key inspection and interactive header/query manipulation.
