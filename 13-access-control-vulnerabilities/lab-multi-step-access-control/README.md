# Multi-step process with no access control on one step

## 1. Lab overview

A multi-step administrator role-change flow fails to enforce authorization on its confirmation step.

## 2. Objective

Log in as Wiener and promote the account to administrator.

## 3. Walkthrough

The initial role-change request for Wiener.

![Walkthrough screenshot 1](img/1.png)

The first step returns an unauthorized response.

![Walkthrough screenshot 2](img/2.png)

Adding the `confirmed=true` parameter reaches the vulnerable step.

![Walkthrough screenshot 3](img/3.png)

The response redirects and later shows an unauthorized result.

![Walkthrough screenshot 4](img/4.png)

Despite the response, Wiener has been promoted and can access the admin panel.

![Walkthrough screenshot 5](img/5.png)

Log in with `wiener:peter` and submit `/admin-roles` with `action=upgrade`, `confirmed=true`, and `username=wiener`. The confirmation step changes the role even though the response is unauthorized.

## 4. Python script

`exploit.py` logs in as Wiener and submits the vulnerable confirmed role-change request. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
