# Username enumeration via subtly different responses

## 1. Lab overview

The login endpoint returns subtly different invalid-credential messages, allowing valid usernames to be enumerated before brute-forcing a password.

## 2. Objective

Enumerate a valid username, discover its password, and access the account page.

## 3. Walkthrough

The lab description and brute-force objective.

![Walkthrough screenshot 1](img/1.png)

A Sniper-style request is prepared for username enumeration.

![Walkthrough screenshot 2](img/2.png)

Some responses contain an extra HTML comment and are larger.

![Walkthrough screenshot 3](img/3.png)

The response difference is visible in the response body.

![Walkthrough screenshot 4](img/4.png)

A second comparison identifies the response without the trailing period.

![Walkthrough screenshot 5](img/5.png)

A redirect identifies the valid password attempt.

![Walkthrough screenshot 6](img/6.png)

The resulting credentials are `akamai:monitoring`.

![Walkthrough screenshot 7](img/7.png)

Send each candidate username with an invalid password and compare the subtle response difference. Then test passwords for the identified username until the login redirects, and open the account page.

## 4. Python script

`exploit.py` compares the two invalid-response variants, brute-forces the password, and verifies the account page. It accepts `--host`, local wordlist paths, and `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net --usernames candidate_usernames.txt --passwords candidate_passwords.txt
```
