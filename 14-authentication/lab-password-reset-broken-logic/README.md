# Password reset broken logic

## 1. Lab overview

The password-reset workflow trusts a user-controlled username parameter when the reset token is submitted.

## 2. Objective

Use the reset flow to set Carlos's password, log in, and access his account.

## 3. Walkthrough

The lab description and reset objective.

![Walkthrough screenshot 1](img/1.png)

The login page contains a Forgot password link.

![Walkthrough screenshot 2](img/2.png)

The reset email contains a password-change link.

![Walkthrough screenshot 3](img/3.png)

A new password is submitted through the reset form.

![Walkthrough screenshot 4](img/4.png)

The reset request exposes the username parameter that can be changed to Carlos.

![Walkthrough screenshot 5](img/5.png)

Request a reset for Wiener and retrieve the confirmation link from the email client. Reuse its token while changing `username` to `carlos`, submit a new password, and log in as Carlos.

## 4. Python script

`exploit.py` requests a Wiener reset, reads the reset link from the configured email-server URL, changes the target username to Carlos, and logs in. It accepts `--host`, optional `--mailbox`, and `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net --mailbox https://YOUR-EXPLOIT-SERVER
```
