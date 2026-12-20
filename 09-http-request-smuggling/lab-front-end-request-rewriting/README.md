# Exploiting HTTP request smuggling to reveal front-end request rewriting

## 1. Lab Overview

The front-end does not support chunked encoding and adds a request header containing the client IP address. The admin panel trusts that header and is intended to be reachable only from `127.0.0.1`.

## 2. Objective

Reveal the front-end-added header, then smuggle requests that set its value to `127.0.0.1` and delete `carlos` from the admin panel.

## 3. Walkthrough

Begin by identifying the search request and the reflected search value.

Initial application and request context.

![Walkthrough screenshot 1](img/1.png)

The search function used as the smuggling entry point.

![Walkthrough screenshot 2](img/2.png)

The search value in the generated request.

![Walkthrough screenshot 3](img/3.png)

The value reflected in the response.

![Walkthrough screenshot 4](img/4.png)

The first CL.TE probe that reads a short response.

![Walkthrough screenshot 5](img/5.png)

The response containing the front-end-added headers.

![Walkthrough screenshot 6](img/6.png)

The headers visible after requesting a larger response body.

![Walkthrough screenshot 7](img/7.png)

The expanded request showing the added IP header.

![Walkthrough screenshot 8](img/8.png)

The admin request using the discovered header name and value.

![Walkthrough screenshot 9](img/9.png)

The corrected admin request using `127.0.0.1`.

![Walkthrough screenshot 10](img/10.png)

The final smuggled deletion request.

![Walkthrough screenshot 11](img/11.png)


Use a CL.TE payload with the discovered header name. The essential internal request pattern is:

```http
GET /admin/delete?username=carlos HTTP/1.1
Content-Length: 10
X-REWRITTEN-IP: 127.0.0.1

 a
```

Replace `X-REWRITTEN-IP` with the header name revealed by the preceding response and remove the formatting space before `a` when entering the request.
