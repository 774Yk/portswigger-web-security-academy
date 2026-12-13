# DOM XSS using web messages and a JavaScript URL

## Lab Information
- Vulnerability section: DOM-based vulnerabilities
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-a-javascript-url

## 1. Lab Objective

Use the web-message handler to reach its JavaScript URL sink and call `print()`.

## 2. Vulnerability Explanation

The handler checks only whether the message contains `http:` or `https:` and then assigns the entire value to `location.href`. A JavaScript URL can satisfy the weak substring check while still executing script.

## 3. Solution Walkthrough

1. Inspect the handler. It accepts messages from any origin, looks for an HTTP substring, and sends the untrusted value to `location.href`.

   ![DOM XSS using web messages and a JavaScript URL walkthrough step 1](img/vulnerable_source.png)

2. Use a JavaScript URL followed by a comment containing `http:`: `javascript:print()//http:`. The comment satisfies the check without changing the JavaScript payload.

   ![DOM XSS using web messages and a JavaScript URL walkthrough step 2](img/redirect_behavior.png)

3. Place the iframe and `postMessage()` call in the exploit-server response, then store and deliver it. The navigation reaches the JavaScript URL and calls `print()`.

   ![DOM XSS using web messages and a JavaScript URL walkthrough step 3](img/javascript_payload.png)

## 4. Python Script

`exploit.py` prints the lab-specific payload or redirect URL from the supplied arguments. Its inputs, sink, endpoint, and payload are specific to this lab.
