# Insecure direct object references

## 1. Lab overview

The live-chat transcript is stored under predictable static filenames, allowing direct access to another user's transcript.

## 2. Objective

Find Carlos's password in a transcript and use it to log in to his account.

## 3. Walkthrough

The lab description and account objective.

![Walkthrough screenshot 1](img/1.png)

The live-chat feature.

![Walkthrough screenshot 2](img/2.png)

The transcript download request.

![Walkthrough screenshot 3](img/3.png)

The predictable `1.txt` transcript containing Carlos's password.

![Walkthrough screenshot 4](img/4.png)

Download the transcript at `/download-transcript/1.txt`, extract the password from its contents, and log in as Carlos.

## 4. Python script

`exploit.py` downloads the predictable transcript, extracts the password, and submits a login request for Carlos. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
