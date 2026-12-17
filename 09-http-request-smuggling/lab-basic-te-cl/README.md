# HTTP request smuggling, basic TE.CL vulnerability

## 1. Lab Overview

The lab uses a front-end and back-end server with inconsistent request framing. The front-end honors `Transfer-Encoding: chunked`, while the back-end uses `Content-Length`. The objective is to make the back-end interpret the next request as `GPOST`.

## 2. Objective

Craft a request whose chunked body ends at a different position from the back-end's declared content length, leaving a second request queued for the back-end parser.

## 3. Walkthrough

### Prepare an HTTP/1 request

Send a request to `/` to Repeater, change the method to `POST`, use HTTP/1.1, and disable automatic content-length updates.

![Initial TE.CL lab request](img/1.png)

The next screenshot shows the request after it is prepared for manual TE.CL framing.

![TE.CL request prepared in Repeater](img/2.png)

A short body demonstrates that the terminating `0` can become part of the next request when the two servers disagree about the framing.

![Framing mismatch demonstration](img/3.png)

### Submit the TE.CL payload

Use `Transfer-Encoding: chunked` for the front-end and `Content-Length: 4` for the back-end. The `26` chunk contains the second request, whose method begins with `GPOST`:

```http
POST / HTTP/1.1
Host: YOUR-LAB-ID.web-security-academy.net
Content-Length: 4
Transfer-Encoding: chunked
Connection: close

26
GPOST / HTTP/1.1
Content-Length: 10

0
```

![TE.CL smuggling payload](img/4.png)

The back-end interprets the queued request as a method beginning with `GPOST`, satisfying the lab condition.
