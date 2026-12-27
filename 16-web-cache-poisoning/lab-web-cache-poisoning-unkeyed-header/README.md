# Web cache poisoning with an unkeyed header

## 1. Lab overview

The cache ignores a header that influences the response, allowing an attacker to store a poisoned response for other users.

## 2. Objective

Identify the unkeyed header, poison the cached response, and trigger the lab condition.

## 3. Walkthrough

The lab description and cache-poisoning objective.

![Walkthrough screenshot 1](img/1.png)

The normal cached response is inspected.

![Walkthrough screenshot 2](img/2.png)

A header that changes the response is tested.

![Walkthrough screenshot 3](img/3.png)

The response shows the header is not part of the cache key.

![Walkthrough screenshot 4](img/4.png)

The poisoned response is sent through the cache.

![Walkthrough screenshot 5](img/5.png)

The victim-facing response confirms the cache was poisoned.

![Walkthrough screenshot 6](img/6.png)

Compare responses while changing candidate headers, identify the header that influences the response without changing the cache key, and send the malicious value in a cacheable request.

## 4. Implementation note

No standalone `exploit.py` is included because the lab requires interactive cache inspection and iterative header testing in an HTTP client.
