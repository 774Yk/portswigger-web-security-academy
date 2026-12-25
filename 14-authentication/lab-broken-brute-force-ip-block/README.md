# Broken brute-force protection, IP block

## 1. Lab overview

The brute-force protection can be bypassed by interleaving valid Wiener logins with password attempts for Carlos.

## 2. Objective

Find Carlos's password, log in, and access his account page.

## 3. Walkthrough

The lab description and brute-force objective.

![Walkthrough screenshot 1](img/1.png)

A normal brute-force attempt triggers an IP-block response.

![Walkthrough screenshot 2](img/2.png)

One attempt returns an incorrect-password response before blocking.

![Walkthrough screenshot 3](img/3.png)

A payload list is built with a valid Wiener login after each Carlos attempt.

![Walkthrough screenshot 4](img/4.png)

A matching username list interleaves Wiener and Carlos.

![Walkthrough screenshot 5](img/5.png)

The Pitchfork attack pairs the username and password lists.

![Walkthrough screenshot 6](img/6.png)

The first attack does not yet solve the lab.

![Walkthrough screenshot 7](img/7.png)

The attack becomes blocked again after several passwords.

![Walkthrough screenshot 8](img/8.png)

The valid-login entries are inserted at a wider interval.

![Walkthrough screenshot 9](img/9.png)

A delay is added between requests to avoid the block.

![Walkthrough screenshot 10](img/10.png)

The attack reveals Carlos's password as `moon`.

![Walkthrough screenshot 11](img/11.png)

For each candidate Carlos password, interleave the valid `wiener:peter` login so the IP-based counter is reset. Use matching username and password lists with a small delay, then log in as Carlos.

## 4. Python script

`exploit.py` interleaves valid Wiener logins with Carlos password attempts and verifies the first successful Carlos login. It accepts `--host`, a password wordlist, delay, and `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net --passwords candidate_passwords.txt
```
