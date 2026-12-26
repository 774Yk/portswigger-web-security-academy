# 2FA broken logic

## 1. Lab overview

The 2FA flow trusts a client-controlled `verify` cookie, allowing the verification identity to be changed to Carlos.

## 2. Objective

Brute-force Carlos's four-digit MFA code and access his account.

## 3. Walkthrough

The lab description and MFA objective.

![Walkthrough screenshot 1](img/1.png)

A valid login requires a security code delivered by email.

![Walkthrough screenshot 2](img/2.png)

The initial redirect sets `verify=wiener`.

![Walkthrough screenshot 3](img/3.png)

Changing the cookie to `verify=carlos` changes the verification identity.

![Walkthrough screenshot 4](img/4.png)

The `/login2` page no longer sends a code for Carlos.

![Walkthrough screenshot 5](img/5.png)

The MFA request is suitable for an Intruder attack.

![Walkthrough screenshot 6](img/6.png)

A four-digit payload is used to test the possible codes.

![Walkthrough screenshot 7](img/7.png)

Code `1985` produces a different response.

![Walkthrough screenshot 8](img/8.png)

The successful response logs in as Carlos.

![Walkthrough screenshot 9](img/9.png)

Start a session, set the `verify` cookie to `carlos`, request `/login2`, then submit four-digit codes until the response contains Carlos's authenticated account marker.

## 4. Python script

`exploit.py` sets the verification cookie and iterates over the four-digit MFA space. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
