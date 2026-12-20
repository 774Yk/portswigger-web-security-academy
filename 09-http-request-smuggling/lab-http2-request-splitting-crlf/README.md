# HTTP/2 request splitting via CRLF injection

## 1. Lab Overview

The front-end downgrades HTTP/2 requests and accepts newline characters inside a header value. A split request can poison the response queue while an administrator periodically accesses the admin panel.

## 2. Objective

Inject a second request with the correct host header, capture an administrator response, and use the resulting cookie to delete `carlos`.

## 3. Walkthrough

Start from a normal GET request and prepare a CRLF-injected header in the HTTP/2 Inspector.

Initial request context.

![Walkthrough screenshot 1](img/1.png)

The split-request header construction.

![Walkthrough screenshot 2](img/2.png)

The response showing the admin request without access.

![Walkthrough screenshot 3](img/3.png)

The poisoned response containing the administrator cookie.

![Walkthrough screenshot 4](img/4.png)

The admin panel accessed with that cookie.

![Walkthrough screenshot 5](img/5.png)

The final deletion request.

![Walkthrough screenshot 6](img/6.png)


Place the host header in both the outer and injected requests. Then send normal requests while the response queue is poisoned until the administrator response exposes a session cookie. Use the cookie to request `/admin/delete?username=carlos`.
