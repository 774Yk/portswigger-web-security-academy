# Cross-site WebSocket hijacking

## 1. Lab overview

The chat WebSocket lacks CSRF protection, allowing an attacker-controlled page to connect using the victim's session and exfiltrate chat history.

## 2. Objective

Host a payload on the exploit server, retrieve the victim's chat history, and use it to access the account.

## 3. Walkthrough

The WebSocket handshake does not contain a CSRF token.

![Walkthrough screenshot 1](img/1.png)

The client sends `READY` before receiving chat data.

![Walkthrough screenshot 2](img/2.png)

The server responds to the initial WebSocket message.

![Walkthrough screenshot 3](img/3.png)

The client can send messages after the connection is open.

![Walkthrough screenshot 4](img/4.png)

The chat traffic is visible in the WebSocket interaction.

![Walkthrough screenshot 5](img/5.png)

A cross-site page opens a WebSocket and sends `READY`.

![Walkthrough screenshot 6](img/6.png)

The page forwards received messages to the exploit server.

![Walkthrough screenshot 7](img/7.png)

Host JavaScript on the exploit server that opens a WebSocket to `/chat`, sends `READY`, and forwards each received message to an attacker-controlled endpoint. Review the exfiltrated history to obtain the account information.

## 4. Implementation note

No standalone `exploit.py` is included because the exploit requires an HTML page on the provided exploit server and a browser-origin WebSocket connection.
