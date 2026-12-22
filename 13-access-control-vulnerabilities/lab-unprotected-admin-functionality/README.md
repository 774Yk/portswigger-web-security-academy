# Unprotected admin functionality

## 1. Lab overview

The application exposes an administrator panel without enforcing access control on the panel or its delete action.

## 2. Objective

Locate the administrator panel and delete the user `carlos`.

## 3. Walkthrough

The lab description and initial application.

![Walkthrough screenshot 1](img/1.png)

The `robots.txt` response disclosing the administrator-panel path.

![Walkthrough screenshot 2](img/2.png)

The administrator panel and delete action for `carlos`.

![Walkthrough screenshot 3](img/3.png)

Request `/robots.txt` and follow the administrator-panel path disclosed there. Then request the panel's delete endpoint for `carlos`.

## 4. Python script

`exploit.py` requests the known administrator delete endpoint. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
