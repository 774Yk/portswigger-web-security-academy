# User role controlled by request parameter

## 1. Lab overview

The application uses a forgeable `Admin` cookie to decide whether the logged-in user can access `/admin`.

## 2. Objective

Log in as `wiener`, change the role cookie to an administrator value, and delete `carlos`.

## 3. Walkthrough

The login form and lab context.

![Walkthrough screenshot 1](img/1.png)

The authenticated response setting the `Admin` cookie to `false`.

![Walkthrough screenshot 2](img/2.png)

The modified role cookie and administrator-panel request.

![Walkthrough screenshot 3](img/3.png)

The administrator delete action and result.

![Walkthrough screenshot 4](img/4.png)

Log in with `wiener:peter`. Change the `Admin` cookie from `false` to `true`, request `/admin`, and use the delete action for `carlos`.

## 4. Python script

`exploit.py` logs in with the lab credentials, sets the lab-specific `Admin` cookie to `true`, and requests the delete endpoint. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
