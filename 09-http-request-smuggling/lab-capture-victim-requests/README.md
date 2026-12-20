# Exploiting HTTP request smuggling to capture other users' requests

## 1. Lab Overview

The front-end does not support chunked encoding, and the application simulates requests from another user. A smuggled request can store the next user's request in a comment, exposing the victim's session cookies.

## 2. Objective

Capture a victim request, extract the session cookies, and use them in a request to the account page.

## 3. Walkthrough

Identify the comment form and its POST request before preparing the CL.TE probe.

Initial application state and request context.

![Walkthrough screenshot 1](img/1.png)

The comment functionality used as the request smuggling entry point.

![Walkthrough screenshot 2](img/2.png)

The comment form.

![Walkthrough screenshot 3](img/3.png)

The generated comment POST request.

![Walkthrough screenshot 4](img/4.png)

The initial smuggled request to the account page.

![Walkthrough screenshot 5](img/5.png)

The smuggled comment request that stores a following request.

![Walkthrough screenshot 6](img/6.png)

The stored victim request as the captured content length is increased.

![Walkthrough screenshot 7](img/7.png)

The account request using the captured victim cookies.

![Walkthrough screenshot 8](img/8.png)


Use a smuggled request to `/post/comment` and increase the inner content length until the victim's request and cookies appear in the stored comment. The final request should use the captured cookie values when requesting `/my-account`.
