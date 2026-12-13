# DOM XSS using web messages and JSON.parse

## Lab Information
- Vulnerability section: DOM-based vulnerabilities
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-json-parse

## 1. Lab Objective

Send a JSON web message that makes the page assign a JavaScript URL to its dynamically created iframe.

## 2. Vulnerability Explanation

The event handler parses attacker-controlled JSON and trusts the `url` property in the `load-channel` branch. It assigns that value to an iframe `src` without validating the scheme or checking the message origin.

## 3. Solution Walkthrough

1. Review the event listener. It parses the message with `JSON.parse()` and routes a `load-channel` object to an iframe `src` assignment.

   ![DOM XSS using web messages and JSON.parse walkthrough step 1](img/vulnerable_source.png)

2. Construct the JSON object `{"type":"load-channel","url":"javascript:print()"}` and send it from an iframe with `postMessage()`. Escape the JSON quotes for the surrounding HTML attribute.

   ![DOM XSS using web messages and JSON.parse walkthrough step 2](img/message_structure.png)

3. Store the exploit-server response and deliver it. The newly assigned JavaScript URL calls `print()` when the victim loads the iframe.

   ![DOM XSS using web messages and JSON.parse walkthrough step 3](img/exploit_result.png)

## 4. Python Script

`exploit.py` prints the lab-specific payload or redirect URL from the supplied arguments. Its inputs, sink, endpoint, and payload are specific to this lab.
