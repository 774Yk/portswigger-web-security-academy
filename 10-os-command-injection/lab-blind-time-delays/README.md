# Blind OS command injection with time delays

## 1. Lab Overview

The feedback feature places user-controlled values into a shell command, but command output is not returned. A measurable delay can confirm command execution.

## 2. Objective

Inject a ping command that causes approximately ten seconds of delay in the feedback response.

## 3. Walkthrough

Inspect the feedback form and the request fields that reach the shell command.

The feedback form.

![Walkthrough screenshot 1](img/1.png)

The feedback POST request.

![Walkthrough screenshot 2](img/2.png)

The injected ping payload and delayed request.

![Walkthrough screenshot 3](img/3.png)

The resulting lab response.

![Walkthrough screenshot 4](img/4.png)


Use the email field with a command separator and a comment marker:

```text
invalid@xample.com;ping 127.0.0.1 -c 11;#
```

The command output remains blind, so the response delay is the signal that the injected command was processed.

## 4. Python Script

`exploit.py` obtains the feedback form token, submits the lab-specific ping payload, and compares the response duration with the configured delay threshold. It accepts `--host`, optional `--proxy`, and `--timeout`.

Usage:

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
