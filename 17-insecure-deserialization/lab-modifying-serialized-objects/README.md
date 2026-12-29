# Modifying serialized objects

## 1. Lab overview

The session cookie contains a client-controlled serialized PHP object with an administrative property.

## 2. Objective

Modify the serialized session object to obtain administrator privileges and delete Carlos’s account.

## 3. Walkthrough

The lab description and the provided login credentials.

![Walkthrough screenshot 1](img/1.png)

The serialized session cookie is captured after logging in.

![Walkthrough screenshot 2](img/2.png)

The cookie is decoded to reveal the serialized PHP object.

![Walkthrough screenshot 3](img/3.png)

The `admin` property is changed to `1` and the value is re-encoded.

![Walkthrough screenshot 4](img/4.png)

The manipulated cookie grants access to the administrator panel.

![Walkthrough screenshot 5](img/5.png)

The administrative user list is available for deleting Carlos.

![Walkthrough screenshot 6](img/6.png)

Key procedure:

- Log in with `wiener:peter` and capture the session cookie.
- URL-decode and Base64-decode the cookie to inspect the serialized `User` object.
- Change the serialized `admin` property from `b:0` to `b:1`, then Base64-encode and URL-encode the modified object.
- Replace the session cookie, open the admin panel, and delete Carlos to complete the lab.

## 4. Implementation note

A standalone `exploit.py` is included because an approved reference implementation is available for this lab. It was syntax-checked only and was not executed.
