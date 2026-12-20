# Exploiting HTTP request smuggling to deliver reflected XSS

## 1. Lab Overview

The application reflects the `User-Agent` value in a page response, while the front-end and back-end disagree about request framing. The victim periodically makes a request that can be made to receive the reflected payload.

## 2. Objective

Smuggle a request containing a `User-Agent` XSS payload so the victim's response contains `alert(1)`.

## 3. Walkthrough

First identify the comment flow, the stored user-agent value, and the reflected context.

Initial application context.

![Walkthrough screenshot 1](img/1.png)

The comment functionality.

![Walkthrough screenshot 2](img/2.png)

The comment POST request.

![Walkthrough screenshot 3](img/3.png)

The modified User-Agent request.

![Walkthrough screenshot 4](img/4.png)

The User-Agent value in the comment request.

![Walkthrough screenshot 5](img/5.png)

The stored hidden HTML value.

![Walkthrough screenshot 6](img/6.png)

The reflected test value.

![Walkthrough screenshot 7](img/7.png)

The initial XSS payload response.

![Walkthrough screenshot 8](img/8.png)

The reflected alert result.

![Walkthrough screenshot 9](img/9.png)

The request-smuggling detection step.

![Walkthrough screenshot 10](img/10.png)

Lab behavior relevant to the smuggling payload.

![Walkthrough screenshot 11](img/11.png)

The framing reference for the request.

![Walkthrough screenshot 12](img/12.png)

The three framing interpretations being compared.

![Walkthrough screenshot 13](img/13.png)

The detected CL.TE behavior.

![Walkthrough screenshot 14](img/14.png)

The first smuggling attempt.

![Walkthrough screenshot 15](img/15.png)

The invalid-request response.

![Walkthrough screenshot 16](img/16.png)

The corrected request with content length and body character.

![Walkthrough screenshot 17](img/17.png)

The final reflected-XSS request result.

![Walkthrough screenshot 18](img/18.png)


Use a payload such as `useragent"><script>alert(1)</script><a href="/test` in the smuggled request's `User-Agent` header, then queue a request for the victim's post page with the CL.TE framing identified in Repeater.
