# Web cache poisoning with multiple headers

## 1. Lab overview

The cache-poisoning attack requires combining multiple headers to redirect a cached resource through an attacker-controlled host.

## 2. Objective

Poison the cache with a response that executes `alert(document.cookie)` in the visitor's browser.

## 3. Walkthrough

The lab description and cache target.

![Walkthrough screenshot 1](img/1.png)

The initial site and response behavior.

![Walkthrough screenshot 2](img/2.png)

An unlinked parameter is identified with parameter discovery.

![Walkthrough screenshot 3](img/3.png)

The application exposes an issue involving the image extension.

![Walkthrough screenshot 4](img/4.png)

`X-Forwarded-Scheme: http` produces a redirect.

![Walkthrough screenshot 5](img/5.png)

Combining `X-Forwarded-Host` and `X-Forwarded-Scheme` controls the redirect location.

![Walkthrough screenshot 6](img/6.png)

The redirect is changed to the exploit-server host.

![Walkthrough screenshot 7](img/7.png)

Repeated requests eventually produce the redirect response.

![Walkthrough screenshot 8](img/8.png)

The redirected response contains the exploit-server content.

![Walkthrough screenshot 9](img/9.png)

The page imports JavaScript resources.

![Walkthrough screenshot 10](img/10.png)

A matching resource is created on the exploit server.

![Walkthrough screenshot 11](img/11.png)

The first request still returns the normal response.

![Walkthrough screenshot 12](img/12.png)

The default resource content is inspected.

![Walkthrough screenshot 13](img/13.png)

After the cache limit, the redirect appears.

![Walkthrough screenshot 14](img/14.png)

The redirect reaches the exploit-server resource.

![Walkthrough screenshot 15](img/15.png)

The injected JavaScript produces the alert.

![Walkthrough screenshot 16](img/16.png)

Identify the unkeyed header and use `X-Forwarded-Host` together with `X-Forwarded-Scheme: http` to redirect the cached JavaScript resource to the exploit server. Host the payload at the expected path and repeat the request until the cache is poisoned.

## 4. Implementation note

No standalone `exploit.py` is included because the solution requires exploit-server content, multiple header variations, and repeated interactive cache testing.
