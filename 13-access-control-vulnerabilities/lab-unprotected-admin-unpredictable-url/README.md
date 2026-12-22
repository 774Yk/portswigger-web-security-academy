# Unprotected admin functionality with unpredictable URL

## 1. Lab overview

The administrator panel uses an unpredictable path, but the application discloses that path in its HTML. The panel itself does not enforce authorization.

## 2. Objective

Extract the disclosed administrator-panel path and delete `carlos`.

## 3. Walkthrough

The lab description and application context.

![Walkthrough screenshot 1](img/1.png)

The page source revealing the session-specific administrator-panel path.

![Walkthrough screenshot 2](img/2.png)

The administrator panel and delete action.

![Walkthrough screenshot 3](img/3.png)

Inspect the home-page source for the administrator-panel path, then request that path and its delete action for `carlos`.

## 4. Python script

`exploit.py` parses the disclosed panel path from the page response and requests the lab-specific delete endpoint. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
