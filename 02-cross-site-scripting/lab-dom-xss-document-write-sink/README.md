# DOM XSS in document.write sink using source location.search

## Lab Information
- Vulnerability section: Cross-site scripting
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink

## 1. Lab Objective

Use the client-side data flow described in the lab to trigger the required JavaScript behavior.

![Lab description](img/lab_description.png)

## 2. Vulnerability Explanation

The search value is read from `location.search` and written into an HTML image element with `document.write`. The write operation creates an HTML context from attacker-controlled input, so the value can change the generated markup.

## 3. Solution Walkthrough

1. Submit a normal search and inspect the page source. The search value is used by client-side code that builds an image element.
2. Confirm that the script writes the value into the page with `document.write` rather than safely assigning it as text.

   ![Vulnerable JavaScript](img/vulnerable_javascript.png)
3. Close the generated `src` attribute and image element, then add a script element. A representative payload is `"><script>alert(1)</script>`.

   ![Generated image markup](img/result_img.png)
4. Request the crafted search URL in a browser and observe the JavaScript execution.

   ![Alert result](img/alert_box.png)

   ![Success state](img/success.png)

## 4. Prevention

Keep untrusted data out of executable HTML and JavaScript contexts. Prefer text APIs for text, validate URL schemes before assigning links, and use context-aware output encoding where markup is required.

## 5. Python Script

`exploit.py` sends a lab-specific search value that closes the generated attribute and inserts a script element. It accepts the lab URL as its only command-line argument.
