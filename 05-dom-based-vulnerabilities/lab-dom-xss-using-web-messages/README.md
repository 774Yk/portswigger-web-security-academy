# DOM XSS using web messages

## Lab Information
- Vulnerability section: DOM-based vulnerabilities
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages

## 1. Lab Objective

Cause the vulnerable page to call `print()` by sending attacker-controlled HTML through an unvalidated web message.

## 2. Vulnerability Explanation

The page accepts a message from any origin and assigns its contents to an `innerHTML` sink. The message is therefore interpreted as markup instead of inert text.

## 3. Solution Walkthrough

1. Inspect the client-side code and identify the `message` event handler. It writes `event.data` into the advertising container with `innerHTML`.

   ![DOM XSS using web messages walkthrough step 1](img/vulnerable_source.png)

2. Create the exploit-server response with an iframe pointing to the lab. When the iframe loads, send `<img src=1 onerror=print()>` with `postMessage()` and a wildcard target origin.

   ![DOM XSS using web messages walkthrough step 2](img/message_sink.png)

3. Store the response and deliver it to the victim. The broken image triggers the handler, causing the required print action.

   ![DOM XSS using web messages walkthrough step 3](img/exploit_result.png)

## 4. Python Script

`exploit.py` prints the lab-specific payload or redirect URL from the supplied arguments. Its inputs, sink, endpoint, and payload are specific to this lab.
