# H2.CL request smuggling

## 1. Lab Overview

The front-end downgrades HTTP/2 requests with an ambiguous `Content-Length`. The victim periodically loads a JavaScript resource, which can be redirected to content hosted on the exploit server.

## 2. Objective

Use H2.CL request smuggling and an exploit-server resource to make the victim load JavaScript that calls `alert(document.cookie)`.

## 3. Walkthrough

Identify the search request, analytics resource, and JavaScript resource referenced by the home page.

Initial application and request context.

![Walkthrough screenshot 1](img/1.png)

The second initial request view.

![Walkthrough screenshot 2](img/2.png)

The reflected search function.

![Walkthrough screenshot 3](img/3.png)

The generated search POST request.

![Walkthrough screenshot 4](img/4.png)

The analytics request observed from the home page.

![Walkthrough screenshot 5](img/5.png)

The JavaScript resource reference.

![Walkthrough screenshot 6](img/6.png)

The analytics JavaScript content.

![Walkthrough screenshot 7](img/7.png)

The exploit-server JavaScript resource.

![Walkthrough screenshot 8](img/8.png)

The ambiguous-length request behavior.

![Walkthrough screenshot 9](img/9.png)

The resource redirect behavior.

![Walkthrough screenshot 10](img/10.png)

The second resource-path view.

![Walkthrough screenshot 11](img/11.png)

The smuggled redirect request.

![Walkthrough screenshot 12](img/12.png)

The exploit-server resource path configuration.

![Walkthrough screenshot 13](img/13.png)

The final exploit-server JavaScript resource.

![Walkthrough screenshot 14](img/14.png)


Use an H2.CL payload that smuggles a request for `/resources` to the exploit server, then configure the exploit-server resource to return JavaScript containing `alert(document.cookie)`. Timing is important because the victim must load the poisoned resource immediately after the connection is desynchronized.
