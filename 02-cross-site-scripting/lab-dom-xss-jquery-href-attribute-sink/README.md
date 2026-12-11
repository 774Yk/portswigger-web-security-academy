# DOM XSS in jQuery anchor href attribute sink using location.search source

## Lab Information
- Vulnerability section: Cross-site scripting
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink

## 1. Lab Objective

Use the client-side data flow described in the lab to trigger the required JavaScript behavior.

## 2. Vulnerability Explanation

The feedback page uses a value from `location.search` to set the `href` of the back link through jQuery. A `javascript:` URL turns that link into a script-bearing navigation target.

## 3. Solution Walkthrough

1. Open the feedback function and inspect the back link while changing the `returnPath` value.
2. Confirm that the client-side code copies `returnPath` into the link's `href` attribute.

   ![Client-side href assignment](img/html_source.png)
3. Set `returnPath` to `javascript:alert(document.cookie)` so the generated link contains a JavaScript URL.

   ![JavaScript URL in the link](img/malicious_html.png)
4. Follow the back link in a browser and observe the alert containing the document cookie.

   ![Success state](img/success.png)

## 4. Prevention

Keep untrusted data out of executable HTML and JavaScript contexts. Prefer text APIs for text, validate URL schemes before assigning links, and use context-aware output encoding where markup is required.

## 5. Python Script

`exploit.py` requests the feedback endpoint with a lab-specific `javascript:` URL in `returnPath`. It accepts the lab URL as its only command-line argument.
