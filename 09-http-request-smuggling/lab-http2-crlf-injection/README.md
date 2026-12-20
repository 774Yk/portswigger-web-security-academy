# HTTP/2 request smuggling via CRLF injection

## 1. Lab Overview

The front-end downgrades HTTP/2 requests and fails to sanitize newline characters injected into a header value. The victim periodically accesses the home page, allowing a smuggled request to capture the victim's cookies.

## 2. Objective

Inject a second request through an HTTP/2 header, store a victim request in a comment, and use the captured cookies to access the victim account.

## 3. Walkthrough

Identify the comment request and prepare the HTTP/2 Inspector for CRLF insertion.

Initial application state.

![Walkthrough screenshot 1](img/1.png)

The comment function.

![Walkthrough screenshot 2](img/2.png)

The generated comment POST request.

![Walkthrough screenshot 3](img/3.png)

The HTTP/2 header containing the injected transfer-encoding line.

![Walkthrough screenshot 4](img/4.png)

The differential response from the first probe.

![Walkthrough screenshot 5](img/5.png)

The smuggled comment request.

![Walkthrough screenshot 6](img/6.png)

The comment containing the captured request data.

![Walkthrough screenshot 7](img/7.png)

The captured cookie values in the comment.

![Walkthrough screenshot 8](img/8.png)

The account page accessed with the captured cookie.

![Walkthrough screenshot 9](img/9.png)


Use the HTTP/2 Inspector to insert `CRLF` and a `Transfer-Encoding: chunked` line into the header value. The inner request can target `/post/comment`; repeat the request as needed until the victim's cookie appears in the stored comment.
