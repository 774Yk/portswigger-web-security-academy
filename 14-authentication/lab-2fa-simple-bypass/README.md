# 2FA simple bypass

## 1. Lab overview

The second-factor step is not enforced on every authenticated route.

## 2. Objective

Access Carlos's account page using the supplied credentials `carlos:montoya` without completing the 2FA code.

## 3. Walkthrough

The lab description and supplied credentials.

![Walkthrough screenshot 1](img/1.png)

The normal authenticated pages for the current user.

![Walkthrough screenshot 2](img/2.png)

Carlos's login reaches a security-code prompt.

![Walkthrough screenshot 3](img/3.png)

Opening the Home route bypasses the second step and exposes the account page.

![Walkthrough screenshot 4](img/4.png)

Submit Carlos's username and password to `/login`, then request `/my-account` directly. The session is accepted on the account route even though the 2FA step was not completed.

## 4. Python script

`exploit.py` performs the first login step and requests Carlos's account page. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
