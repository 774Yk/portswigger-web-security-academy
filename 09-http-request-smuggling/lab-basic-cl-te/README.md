# HTTP request smuggling, basic CL.TE vulnerability

## 1. Lab Overview

The lab uses a front-end and back-end server with inconsistent handling of request framing. The front-end uses `Content-Length`, while the back-end processes `Transfer-Encoding: chunked`. The objective is to make the back-end interpret the next request as `GPOST`.

## 2. Objective

Use an HTTP/1.1 request containing both framing headers to desynchronize the front-end and back-end parsers, then prepend `G` to the next request method.

## 3. Walkthrough

### Prepare an HTTP/1 request

Send a request to `/` to Repeater, change the method to `POST`, switch the request protocol to HTTP/1.1, and disable automatic `Content-Length` updates.

![Initial CL.TE lab request](img/1.png)

![HTTP/1 request prepared in Repeater](img/2.png)

### Submit the CL.TE payload

Keep the `Content-Length` value at `14` so the front-end leaves the final `G` outside the body it forwards. Include chunked framing for the back-end:

```http
POST / HTTP/1.1
Host: YOUR-LAB-ID.web-security-academy.net
Content-Length: 14
Transfer-Encoding: chunked
Connection: close

3
x=y
0

G
```

![CL.TE payload with the smuggled character](img/3.png)

The back-end consumes the chunked body and leaves `G` attached to the next request received on the connection.

![Smuggled request result](img/4.png)

![CL.TE framing terminator](img/5.png)

## 4. Supporting Files

The exploit is performed as a carefully framed HTTP/1.1 request in Burp Repeater. No standalone script is included because the connection state and lab session headers must be controlled interactively.
