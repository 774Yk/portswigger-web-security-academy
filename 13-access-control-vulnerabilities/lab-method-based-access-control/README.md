# Method-based access control can be circumvented

## 1. Lab overview

The application applies access control differently according to the HTTP method used for an admin role action.

## 2. Objective

Log in as Wiener and promote the account to administrator.

## 3. Walkthrough

The lab description and authentication objective.

![Walkthrough screenshot 1](img/1.png)

The admin panel provides a user-upgrade function.

![Walkthrough screenshot 2](img/2.png)

The normal upgrade request uses POST.

![Walkthrough screenshot 3](img/3.png)

The same upgrade endpoint also accepts GET.

![Walkthrough screenshot 4](img/4.png)

Sending the GET request as Wiener promotes the account.

![Walkthrough screenshot 5](img/5.png)

Log in with `wiener:peter`, then request `/admin-roles?username=wiener&action=upgrade` with GET instead of the protected POST method.

## 4. Python script

`exploit.py` logs in as Wiener and sends the role-upgrade request with GET. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
