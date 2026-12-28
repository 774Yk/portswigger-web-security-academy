# Web cache poisoning via an unkeyed query parameter

## 1. Lab overview

The application excludes a query parameter from the cache key, allowing a reflected payload in that parameter to poison the home page.

## 2. Objective

Poison the cache with a response that executes `alert(1)` in the visitor's browser.

## 3. Walkthrough

The lab description and unkeyed-parameter objective.

![Walkthrough screenshot 1](img/1.png)

The cache key is inspected with `Pragma: x-get-cache-key`.

![Walkthrough screenshot 2](img/2.png)

A test query parameter is sent for comparison.

![Walkthrough screenshot 3](img/3.png)

Cache-busting headers reveal the reflected query behavior.

![Walkthrough screenshot 4](img/4.png)

A direct reflected payload produces an alert but is still keyed.

![Walkthrough screenshot 5](img/5.png)

Several candidate parameters are compared.

![Walkthrough screenshot 6](img/6.png)

The parameter behavior is inspected in another response.

![Walkthrough screenshot 7](img/7.png)

The cache-key differences are compared again.

![Walkthrough screenshot 8](img/8.png)

An analytics-style parameter is absent from `X-Cache-Key`.

![Walkthrough screenshot 9](img/9.png)

The unkeyed parameter is used with the XSS payload.

![Walkthrough screenshot 10](img/10.png)

The cached response persists without the test parameter.

![Walkthrough screenshot 11](img/11.png)

The payload is requested without `Origin`.

![Walkthrough screenshot 12](img/12.png)

The clean home-page request receives the poisoned response.

![Walkthrough screenshot 13](img/13.png)

Inspect `X-Cache-Key`, identify the excluded analytics-style parameter, use `Origin` as a cache buster, and place the reflected XSS payload in the unkeyed parameter. Remove the cache-busting headers after poisoning.

## 4. Implementation note

No standalone `exploit.py` is included because the lab requires interactive discovery of the excluded parameter and repeated cache-key comparisons.
