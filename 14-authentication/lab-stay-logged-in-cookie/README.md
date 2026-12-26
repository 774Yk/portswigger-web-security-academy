# Brute-forcing a stay-logged-in cookie

## 1. Lab overview

The persistent-login cookie is generated as Base64 of `username:MD5(password)`, making Carlos's cookie predictable from a password list.

## 2. Objective

Generate candidate cookies, identify Carlos's valid cookie, and access his account page.

## 3. Walkthrough

The lab description and persistent-login objective.

![Walkthrough screenshot 1](img/1.png)

The login form offers a stay-logged-in option.

![Walkthrough screenshot 2](img/2.png)

The option creates a `stay-logged-in` cookie.

![Walkthrough screenshot 3](img/3.png)

The cookie decodes to `username:MD5(password)`.

![Walkthrough screenshot 4](img/4.png)

A valid cookie alone grants access to `/my-account`.

![Walkthrough screenshot 5](img/5.png)

A script generates candidate Base64 cookie values from passwords.

![Walkthrough screenshot 6](img/6.png)

The generated candidate values are submitted to the application.

![Walkthrough screenshot 7](img/7.png)

The successful cookie provides Carlos's account access.

![Walkthrough screenshot 8](img/8.png)

Hash each candidate password with MD5, build `carlos:<hash>`, Base64-encode it, and send it as the `stay-logged-in` cookie until `/my-account` identifies Carlos.

## 4. Python script

`exploit.py` generates and tests the predictable cookie values from a local password wordlist. It accepts `--host`, `--passwords`, and `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net --passwords candidate_passwords.txt
```
