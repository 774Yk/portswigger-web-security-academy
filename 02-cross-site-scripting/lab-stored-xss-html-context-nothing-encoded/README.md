# Stored XSS into HTML context with nothing encoded

## Lab Information
- Vulnerability section: Cross-site scripting
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded

## 1. Lab Objective

Store a script in a blog comment so that it executes when the comment is rendered.

## 2. Vulnerability Explanation

The comment form stores user input and later inserts it into an HTML page without encoding. Every visitor who loads the affected post receives the stored markup, so the payload persists beyond the original request.

## 3. Solution Walkthrough

1. Open a post and identify the comment form and its anti-CSRF token.
2. Submit a comment containing a script element in the comment field.
3. Keep the required post identifier and form token unchanged so the application stores the comment.
4. Reload the post and observe that the stored markup executes when the comments are rendered.

## 4. Prevention

HTML-encode comment text at the output context, sanitize any intentionally permitted markup with a strict allowlist, and use a restrictive Content Security Policy.

## 5. Supporting Images

The `img/` directory contains lab-specific screenshots showing the lab description, comment submission, stored markup, alert result, and success state.

- [Lab description](img/lab_description.png)
- [Inserted tags](img/insert_tags.png)
- [Bold comment](img/bold_comment.png)
- [Alert result](img/alert.png)
- [Alert box](img/alert_box.png)
- [Success state](img/success.png)
- [Application logo](img/logo.png)

## 6. Python Script

`exploit.py` retrieves the post form, extracts the CSRF token, and submits a comment containing the lab payload. It accepts the lab URL as a command-line argument.
