# Username enumeration via response timing

## 1. Lab overview

The application takes measurably longer to reject a password when the username exists. IP-based protection can be bypassed with a changing `X-Forwarded-For` header.

## 2. Objective

Enumerate a valid username by timing, brute-force its password, and access the account page.

## 3. Walkthrough

The lab description and timing-based enumeration objective.

![Walkthrough screenshot 1](img/1.png)

An attack is prepared with an `X-Forwarded-For` header.

![Walkthrough screenshot 2](img/2.png)

The forwarded IP value is varied for each request.

![Walkthrough screenshot 3](img/3.png)

The Intruder Columns view is used to compare responses.

![Walkthrough screenshot 4](img/4.png)

A long password makes the timing difference clearer.

![Walkthrough screenshot 5](img/5.png)

A redirect identifies the valid credentials `accounts:jessica`.

![Walkthrough screenshot 6](img/6.png)

Send a long invalid password with changing `X-Forwarded-For` values. Identify the username with the longer response time, then test the candidate passwords until the login redirects.

## 4. Python script

`exploit.py` measures the response delay with a changing forwarded IP, brute-forces the password, and verifies the account page. It accepts `--host`, local wordlist paths, and `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net --usernames candidate_usernames.txt --passwords candidate_passwords.txt
```
