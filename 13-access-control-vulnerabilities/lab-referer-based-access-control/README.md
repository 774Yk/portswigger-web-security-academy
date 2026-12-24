# Referer-based access control

## 1. Lab overview

The application authorizes the admin role action based on the `Referer` header.

## 2. Objective

Log in as Wiener and promote the account to administrator.

## 3. Walkthrough

The lab description and admin-role objective.

![Walkthrough screenshot 1](img/1.png)

The role upgrade is issued as a GET request.

![Walkthrough screenshot 2](img/2.png)

The request from Wiener without the expected Referer is unauthorized.

![Walkthrough screenshot 3](img/3.png)

Setting `Referer: /admin` allows the role upgrade.

![Walkthrough screenshot 4](img/4.png)

Log in with `wiener:peter`, then request `/admin-roles?username=wiener&action=upgrade` with a `Referer` header ending in `/admin`.

## 4. Python script

`exploit.py` logs in as Wiener and supplies the trusted-looking Referer header. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
