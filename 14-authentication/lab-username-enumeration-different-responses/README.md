# Username enumeration via different responses

## 1. Lab overview

The login endpoint returns distinguishable messages for invalid usernames and valid usernames with incorrect passwords, enabling enumeration and brute force.

## 2. Objective

Enumerate a valid username, discover its password, and access the account page.

## 3. Walkthrough

The lab description and login objective.

![Walkthrough screenshot 1](img/1.png)

The login request prepared for an Intruder-style attack.

![Walkthrough screenshot 2](img/2.png)

Candidate usernames and passwords are placed in the attack positions.

![Walkthrough screenshot 3](img/3.png)

A response-size difference identifies the username `apollo`.

![Walkthrough screenshot 4](img/4.png)

Testing passwords for `apollo` identifies the valid credentials.

![Walkthrough screenshot 5](img/5.png)

Send candidate usernames with an invalid password and identify the response that says the password is incorrect rather than the username being invalid. Then test candidate passwords for that username and use the valid pair to access the account page.

## 4. Python script

`exploit.py` enumerates usernames and passwords from local wordlists and verifies the login. It accepts `--host`, optional `--usernames`, `--passwords`, and `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net --usernames candidate_usernames.txt --passwords candidate_passwords.txt
```
