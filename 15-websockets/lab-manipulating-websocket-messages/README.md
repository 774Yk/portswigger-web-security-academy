# Manipulating WebSocket messages to exploit vulnerabilities

## 1. Lab overview

The live chat accepts WebSocket messages that are rendered by a support agent without safe HTML handling.

## 2. Objective

Send a WebSocket message that triggers an `alert()` in the support agent's browser.

## 3. Walkthrough

The WebSocket live-chat lab and objective.

![Walkthrough screenshot 1](img/1.png)

Connect to `/chat`, send the required `READY` message, and then send an XSS payload such as `<img src=x onerror=alert(document.domain)>` inside the chat message.

## 4. Python script

`exploit.py` connects to the WebSocket, sends `READY`, and submits the XSS message. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
