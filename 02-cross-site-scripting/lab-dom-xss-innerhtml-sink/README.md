# DOM XSS in innerHTML sink using source location.search

## Lab Information
- Vulnerability section: Cross-site scripting
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink

## 1. Lab Objective

Use the client-side data flow described in the lab to trigger the required JavaScript behavior.

![Lab description](img/lab_description.png)

## 2. Vulnerability Explanation

The search value is read from `location.search` and assigned to an element with `innerHTML`. The assignment parses the value as markup, so an event handler on an element can execute when the browser processes the resulting DOM.

## 3. Solution Walkthrough

1. Submit a normal search and inspect the client-side code that handles the `search` parameter.
2. Identify the assignment that places the parameter into the search message with `innerHTML`.

   ![Client-side HTML sink](img/html_source.png)
3. Supply markup containing an image with an invalid source and an error handler, such as `<img src=x onerror=alert(1)>`.

   ![Injected HTML](img/malicious_html.png)
4. Load the crafted search URL in a browser and observe the handler executing when the image fails to load.

   ![Success state](img/success.png)

## 4. Prevention

Keep untrusted data out of executable HTML and JavaScript contexts. Prefer text APIs for text, validate URL schemes before assigning links, and use context-aware output encoding where markup is required.

## 5. Python Script

`exploit.py` sends a lab-specific `innerHTML` payload through the `search` parameter. It accepts the lab URL as its only command-line argument.
