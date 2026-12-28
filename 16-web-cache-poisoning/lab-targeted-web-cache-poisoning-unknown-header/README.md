# Targeted web cache poisoning using an unknown header

## 1. Lab overview

The cache varies on an unknown request property, so the poisoned response must target the specific victim subset while using an unkeyed header.

## 2. Objective

Poison the cache with a response that executes `alert(document.cookie)` for the intended victim.

## 3. Walkthrough

The lab description and targeted-cache objective.

![Walkthrough screenshot 1](img/1.png)

The `Vary` header is observed on a comment request.

![Walkthrough screenshot 2](img/2.png)

The imported scripts are inspected to find the full resource URL.

![Walkthrough screenshot 3](img/3.png)

The tracking script contains the relevant host reference.

![Walkthrough screenshot 4](img/4.png)

Parameter discovery is used because the common forwarded headers do not work.

![Walkthrough screenshot 5](img/5.png)

The hidden `Origin` and `X-Host` headers are identified.

![Walkthrough screenshot 6](img/6.png)

The `X-Host` value is reflected in the response.

![Walkthrough screenshot 7](img/7.png)

A JavaScript payload is prepared on the exploit server.

![Walkthrough screenshot 8](img/8.png)

The payload is ready for the targeted request.

![Walkthrough screenshot 9](img/9.png)

User-Agent values are tested to identify the victim group.

![Walkthrough screenshot 10](img/10.png)

The victim User-Agent is isolated.

![Walkthrough screenshot 11](img/11.png)

The first approach causes the server to become unavailable.

![Walkthrough screenshot 12](img/12.png)

A comment beacon reveals the victim's User-Agent.

![Walkthrough screenshot 13](img/13.png)

The final request uses the victim User-Agent and poisoned `X-Host` header.

![Walkthrough screenshot 14](img/14.png)

Inspect `Vary`, discover the secret header, identify the victim's User-Agent through a comment beacon, and poison the response with `X-Host` set to the exploit-server host and the victim User-Agent.

## 4. Implementation note

No standalone `exploit.py` is included because the lab requires interactive parameter discovery, exploit-server hosting, victim targeting, and cache observation.
