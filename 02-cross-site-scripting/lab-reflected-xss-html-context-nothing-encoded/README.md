# Reflected XSS into HTML context with nothing encoded

![Application logo](img/logo.png)

## Lab Information
- Vulnerability section: Cross-site scripting
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded

## 1. Lab Objective

Inject a script through the search parameter so that the reflected value executes in the HTML response.

![Lab description](img/lab_description.png)

## 2. Vulnerability Explanation

The search parameter is copied into the response without HTML encoding. Because the value is placed in an HTML context, an attacker can close the surrounding markup or add a script element and cause JavaScript to execute in the victim's browser.

## 3. Solution Walkthrough

1. Locate the search function and submit a harmless search term.

   ![Search term in result](img/search_term_in_result.png)

2. Inspect where the supplied value appears in the returned HTML and confirm that it is reflected without encoding.

   ![HTML in response](img/HTML_in_response.png)

3. Replace the search term with a script element that calls `alert` and request the resulting search URL.

   ![Script alert payload](img/script_alert.png)

4. Confirm that the reflected markup executes when the response is rendered by a browser.

   ![Alert box](img/alert_box.png)

   ![Success state](img/success.png)

## 4. Prevention

Apply context-appropriate HTML encoding to reflected values and use a restrictive Content Security Policy as a secondary control.

## 5. Python Script

`exploit.py` submits the reflected search payload. It accepts the lab URL as a command-line argument and keeps the payload and request construction specific to this lab.
