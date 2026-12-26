# Username enumeration via account lock

## 1. Lab overview

The login endpoint locks accounts after repeated failures, but the lockout behavior reveals whether a username exists.

## 2. Objective

Enumerate a valid username, brute-force its password, and access the account page.

## 3. Walkthrough

The lab description and enumeration objective.

![Walkthrough screenshot 1](img/1.png)

The login POST request is prepared for an Intruder attack.

![Walkthrough screenshot 2](img/2.png)

Repeated attempts lock the account for username `pi`.

![Walkthrough screenshot 3](img/3.png)

After identifying a valid username, candidate passwords are tested.

![Walkthrough screenshot 4](img/4.png)

A response without the normal error message identifies the valid password.

![Walkthrough screenshot 5](img/5.png)

Send repeated invalid logins for each candidate username until the account-lock response identifies an existing account. Then test candidate passwords for that username and use the valid credentials to open the account page.

## 4. Python script

`exploit.py` detects the lockout response while enumerating usernames, tests passwords, waits for the lockout to expire, and verifies the login. It accepts `--host`, wordlist paths, and `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net --usernames candidate_usernames.txt --passwords candidate_passwords.txt
```
