# Using application functionality to exploit insecure deserialization

## 1. Lab overview

The serialized session mechanism invokes a dangerous method on data supplied in a serialized object.

## 2. Objective

Edit the session object and use the account-deletion feature to delete `/home/carlos/morale.txt`.

## 3. Walkthrough

The lab description and the available accounts.

![Walkthrough screenshot 1](img/1.png)

The serialized session object is captured after login.

![Walkthrough screenshot 2](img/2.png)

The cookie is decoded to reveal the serialized `User` object.

![Walkthrough screenshot 3](img/3.png)

The object fields are identified as username, access token, and avatar link.

![Walkthrough screenshot 4](img/4.png)

Burp shows the serialized object structure.

![Walkthrough screenshot 5](img/5.png)

An avatar upload is tested as the application functionality that processes the object.

![Walkthrough screenshot 6](img/6.png)

The session object is changed to use the backup account and its avatar path.

![Walkthrough screenshot 7](img/7.png)

The avatar path is replaced with `/home/carlos/morale.txt`.

![Walkthrough screenshot 8](img/8.png)

The modified object is sent in the account-deletion requests.

![Walkthrough screenshot 9](img/9.png)

The deletion action triggers the dangerous method and solves the lab.

![Walkthrough screenshot 10](img/10.png)

Key procedure:

- Log in with `wiener:peter` and decode the URL- and Base64-encoded session cookie.
- Identify the `avatar_link` property and the account-deletion feature that invokes object behavior.
- Change the serialized object to use the backup account’s valid token and set `avatar_link` to `/home/carlos/morale.txt`.
- Replace the cookie in both deletion requests so the application deletes the target file.

## 4. Implementation note

A standalone `exploit.py` is included because an approved reference implementation is available for this lab. It was syntax-checked only and was not executed.
