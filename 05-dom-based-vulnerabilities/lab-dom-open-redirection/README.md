# DOM-based open redirection

## Lab Information
- Vulnerability section: DOM-based vulnerabilities
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/dom-based/open-redirection/lab-dom-open-redirection

## 1. Lab Objective

Make the blog’s Back to Blog control redirect the victim to the supplied exploit-server origin.

## 2. Vulnerability Explanation

The link handler extracts an `https://` value from the current URL and assigns it to `location.href`. Because the destination comes from the URL, an attacker can provide a different destination.

## 3. Solution Walkthrough

1. Inspect the Back to Blog handler and note that it searches the full URL for `url=(https?:\/\/.+)`.

   ![DOM-based open redirection walkthrough step 1](img/vulnerable_source.png)

2. Build a blog-post URL with an attacker-controlled destination, for example `?postId=4&url=https://YOUR-EXPLOIT-SERVER-ID.exploit-server.net/`.

   ![DOM-based open redirection walkthrough step 2](img/back_link.png)

3. Visit the crafted post URL and activate Back to Blog. The client-side handler follows the supplied destination instead of the normal home-page path.

   ![DOM-based open redirection walkthrough step 3](img/redirect_result.png)

4. The browser reaches the supplied destination, demonstrating the open redirect.

   ![DOM-based open redirection walkthrough step 4](img/url_source.png)

## 4. Python Script

`exploit.py` prints the lab-specific payload or redirect URL from the supplied arguments. Its inputs, sink, endpoint, and payload are specific to this lab.
