# Stored XSS into HTML context with nothing encoded

![Application logo](img/logo.png)

## Lab Information
- Vulnerability section: Cross-site scripting
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded

## 1. Lab Objective

Store a script in a blog comment so that it executes when the comment is rendered.

![Lab description](img/lab_description.png)

## 2. Vulnerability Explanation

The comment form stores user input and later inserts it into an HTML page without encoding. Every visitor who loads the affected post receives the stored markup, so the payload persists beyond the original request.

## 3. Solution Walkthrough

1. Open a post and identify the comment form. Submit a test comment containing markup in the available fields.

   ![Inserted tags](img/insert_tags.png)

2. Inspect the rendered comment and confirm that the comment field is inserted into the page without HTML encoding, while the other fields are encoded.

   ![Bold comment](img/bold_comment.png)

3. Submit a comment containing a script element in the comment field, keeping the required post identifier and form token unchanged.

   ![Alert payload](img/alert.png)

4. Reload the post and observe that the stored markup executes when the comments are rendered.

   ![Alert box](img/alert_box.png)

   ![Success state](img/success.png)

## 4. Prevention

HTML-encode comment text at the output context, sanitize any intentionally permitted markup with a strict allowlist, and use a restrictive Content Security Policy.

## 5. Python Script

`exploit.py` retrieves the post form, extracts the CSRF token, and submits a comment containing the lab payload. It accepts the lab URL as a command-line argument.
