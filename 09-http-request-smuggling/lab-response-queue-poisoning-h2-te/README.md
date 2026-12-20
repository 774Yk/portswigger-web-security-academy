# Response queue poisoning via H2.TE request smuggling

## 1. Lab Overview

The front-end downgrades HTTP/2 requests and accepts an ambiguous length. The resulting response queue can be poisoned so later requests receive responses belonging to different requests.

## 2. Objective

Poison the response queue, obtain the administrator session cookie, and use it to access the admin panel and delete `carlos`.

## 3. Walkthrough

Use the search function to identify a request that can carry the HTTP/2 smuggling payload.

Initial application request.

![Walkthrough screenshot 1](img/1.png)

The search function.

![Walkthrough screenshot 2](img/2.png)

The generated search POST request.

![Walkthrough screenshot 3](img/3.png)

The initial H2.TE request-smuggling probe.

![Walkthrough screenshot 4](img/4.png)

The pair of smuggled requests used to shift responses.

![Walkthrough screenshot 5](img/5.png)

The first shifted response.

![Walkthrough screenshot 6](img/6.png)

The next shifted response showing queue poisoning.

![Walkthrough screenshot 7](img/7.png)

The response containing the administrator session cookie.

![Walkthrough screenshot 8](img/8.png)

The admin access and deletion result.

![Walkthrough screenshot 9](img/9.png)


A representative inner request pair is:

```http
POST /404 HTTP/1.1
Content-Length: 1

a
```

Repeat the queue-poisoning sequence while sending normal requests until a response exposes the administrator cookie. Use that cookie to access `/admin` and request `/admin/delete?username=carlos`.
