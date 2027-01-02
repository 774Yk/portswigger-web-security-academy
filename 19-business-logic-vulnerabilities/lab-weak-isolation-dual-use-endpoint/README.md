# Weak isolation on dual-use endpoint

## 1. Lab overview

The password-change endpoint trusts a user-supplied username instead of enforcing that it matches the authenticated account.

## 2. Objective

Use the password-change endpoint to take over the administrator account and delete Carlos.

## 3. Walkthrough

The lab provides normal user credentials and an administrator deletion objective.

![Walkthrough screenshot 1](img/1.png)

The password-change request accepts a user-controlled `username` parameter.

![Walkthrough screenshot 2](img/2.png)

Changing the username to `administrator` changes the administrator password.

![Walkthrough screenshot 3](img/3.png)

The administrator account can then be accessed with the new password.

![Walkthrough screenshot 4](img/4.png)

Key procedure:

- Log in with `wiener:peter`.
- Submit the password-change request with `username=administrator` and matching new passwords.
- Log out and log in as `administrator` with the new password.
- Access `/admin` and delete Carlos.

## 4. Exploit

Install the dependencies, then run the script with the lab URL as an argument. The script automates the core requests for this lab:

```bash
python3 exploit.py https://YOUR-LAB-ID.web-security-academy.net
```

If you use Burp Suite, adjust the proxy settings in the file when needed. The script was not executed and no lab requests were sent during documentation.
