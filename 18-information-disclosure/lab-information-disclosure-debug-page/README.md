# Information disclosure on debug page

## 1. Lab overview

A publicly accessible debug page exposes sensitive environment variables.

## 2. Objective

Find and submit the `SECRET_KEY` environment variable.

## 3. Walkthrough

The lab description and objective.

![Walkthrough screenshot 1](img/1.png)

The debug page is found at `/cgi-bin/phpinfo.php`.

![Walkthrough screenshot 2](img/2.png)

The `SECRET_KEY` value is visible in the Environment section.

![Walkthrough screenshot 3](img/3.png)

Key procedure:

- Navigate to `/cgi-bin/phpinfo.php`.
- Inspect the Environment section and extract `SECRET_KEY`.
- Submit the value to the lab solution endpoint.

## 4. Implementation note

A standalone `exploit.py` is included because an approved reference implementation is available. It was syntax-checked only and was not executed.
