# Password brute-force via password change

## 1. Lab overview

The password-change function reveals whether Carlos's current password is correct, allowing password brute force while authenticated as Wiener.

## 2. Objective

Use the candidate passwords to discover Carlos's password and access his account page.

## 3. Walkthrough

The lab description and brute-force objective.

![Walkthrough screenshot 1](img/1.png)

The account page provides a password-change function.

![Walkthrough screenshot 2](img/2.png)

The request contains the username and current password fields.

![Walkthrough screenshot 3](img/3.png)

A correct current password produces a different response when the new passwords differ.

![Walkthrough screenshot 4](img/4.png)

A wrong current password produces the ordinary mismatch response.

![Walkthrough screenshot 5](img/5.png)

The username is changed to Carlos for password testing.

![Walkthrough screenshot 6](img/6.png)

The response identifies Carlos's password as `12345`.

![Walkthrough screenshot 7](img/7.png)

Log in as `wiener:peter`, submit each candidate as Carlos's `current-password`, and distinguish the response that indicates the current password was accepted. Wait for the login protection to expire, then log in as Carlos.

## 4. Python script

`exploit.py` authenticates as Wiener, tests the candidate passwords through the change-password endpoint, waits when a candidate is found, and verifies Carlos's login. It accepts `--host`, `--passwords`, and `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net --passwords candidate_passwords.txt
```
