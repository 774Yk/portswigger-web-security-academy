# Reflected XSS into HTML context with nothing encoded

## Lab Information
- Vulnerability section: Cross-site scripting
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded

## 1. Lab Objective

Inject a script through the search parameter so that the reflected value executes in the HTML response.

## 2. Vulnerability Explanation

The search parameter is copied into the response without HTML encoding. Because the value is placed in an HTML context, an attacker can close the surrounding markup or add a script element and cause JavaScript to execute in the victim's browser.

## 3. Solution Walkthrough

1. Locate the search request and observe where the supplied value appears in the returned HTML.
2. Submit a harmless marker to confirm that the value is reflected without encoding.
3. Replace the marker with a script element that calls `alert` and request the resulting search URL.
4. Confirm that the reflected markup executes when the response is rendered by a browser.

## 4. Prevention

Apply context-appropriate HTML encoding to reflected values and use a restrictive Content Security Policy as a secondary control.

## 5. Supporting Images

The `img/` directory contains lab-specific screenshots showing the lab description, reflected search value, HTML response, script payload, alert result, and success state.

- [Lab description](img/lab_description.png)
- [Search term in result](img/search_term_in_result.png)
- [HTML in response](img/HTML_in_response.png)
- [Script alert payload](img/script_alert.png)
- [Alert box](img/alert_box.png)
- [Success state](img/success.png)
- [Application logo](img/logo.png)

## 6. Python Script

`exploit.py` submits the reflected search payload. It accepts the lab URL as a command-line argument and keeps the payload and request construction specific to this lab.
