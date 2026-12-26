# Offline password cracking

## 1. Lab overview

A stored XSS in comments can exfiltrate Carlos's persistent-login cookie. The cookie contains an offline-crackable password hash.

## 2. Objective

Obtain Carlos's cookie, crack the password, log in, and delete his account.

## 3. Walkthrough

The lab description and combined XSS and cookie objective.

![Walkthrough screenshot 1](img/1.png)

A comment payload sends the browser cookie to an exploit server.

![Walkthrough screenshot 2](img/2.png)

The exploit server log reveals Carlos's cookie.

![Walkthrough screenshot 3](img/3.png)

The corresponding Wiener cookie shows the persistent-login format.

![Walkthrough screenshot 4](img/4.png)

The cookie uses Base64 of `username:MD5(password)`.

![Walkthrough screenshot 5](img/5.png)

The recovered MD5 hash matches the password `onceuponatime`.

![Walkthrough screenshot 6](img/6.png)

The recovered credentials allow Carlos's account to be opened and deleted.

![Walkthrough screenshot 7](img/7.png)

Post a stored-XSS payload that exfiltrates `document.cookie` to an exploit server. Decode Carlos's cookie, crack the MD5 hash against the candidate passwords, and use the resulting credentials to log in and delete the account.

## 4. Implementation note

No standalone `exploit.py` is included because the solution requires an interactive stored-XSS payload, an exploit-server listener, and manual handling of the exfiltrated cookie before offline cracking.
