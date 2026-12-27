# Manipulating the WebSocket handshake to exploit vulnerabilities

## 1. Lab overview

The WebSocket chat has an aggressive but flawed XSS filter and an IP-based restriction that can be bypassed during the handshake.

## 2. Objective

Use a WebSocket message to trigger an `alert()` in the support agent's browser.

## 3. Walkthrough

The lab description and target objective.

![Walkthrough screenshot 1](img/1.png)

The initial chat and WebSocket handshake.

![Walkthrough screenshot 2](img/2.png)

The first payload is blocked because JavaScript is detected.

![Walkthrough screenshot 3](img/3.png)

The IP address becomes blocked after the attack.

![Walkthrough screenshot 4](img/4.png)

Adding `X-Forwarded-For: 127.0.0.1` restores access to `/chat`.

![Walkthrough screenshot 5](img/5.png)

The header is configured for subsequent requests.

![Walkthrough screenshot 6](img/6.png)

The original payload still causes the connection to close.

![Walkthrough screenshot 7](img/7.png)

The filter can be bypassed with mixed-case tags and event syntax.

![Walkthrough screenshot 8](img/8.png)

Mixed-case `img` and `onerror` attributes evade the filter.

![Walkthrough screenshot 9](img/9.png)

Mixed-case alert syntax is used in the payload.

![Walkthrough screenshot 10](img/10.png)

The final payload triggers the alert successfully.

![Walkthrough screenshot 11](img/11.png)

Add `X-Forwarded-For: 127.0.0.1` to the handshake, rotate the value when blocked, and bypass the filter with mixed-case markup such as `ScRIpT><iMg sRc=x OnErRoR=alert\`1\`>`.

## 4. Implementation note

No standalone `exploit.py` is included because the solution depends on an interactive WebSocket handshake, changing headers, and iterative filter bypass in a WebSocket client.
