# CL.0 request smuggling

## 1. Lab Overview

The back-end ignores `Content-Length` on a vulnerable static-resource endpoint. This CL.0 behavior allows a second request to be smuggled over a persistent connection.

## 2. Objective

Identify the vulnerable endpoint, smuggle a request to `/admin`, and then request `/admin/delete?username=carlos`.

## 3. Walkthrough

Inspect the application and the group-creation flow before testing static resource requests.

Initial application context.

![Walkthrough screenshot 1](img/1.png)

The second initial request view.

![Walkthrough screenshot 2](img/2.png)

The group-creation flow.

![Walkthrough screenshot 3](img/3.png)

The group request details.

![Walkthrough screenshot 4](img/4.png)

The CL.0 probe against the static resource.

![Walkthrough screenshot 5](img/5.png)

The smuggled request to `/admin`.

![Walkthrough screenshot 6](img/6.png)

The smuggled deletion request.

![Walkthrough screenshot 7](img/7.png)


Use a persistent HTTP/1.1 request to `/resources/images/blog.svg` with a body containing a second request:

```http
POST /resources/images/blog.svg HTTP/1.1
Connection: keep-alive
Content-Length: 34

GET /admin HTTP/1.1
Foo: x
```

After confirming the endpoint ignores the declared length, change the inner path to `/admin/delete?username=carlos`.
