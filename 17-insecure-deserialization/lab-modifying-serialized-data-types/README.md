# Modifying serialized data types

## 1. Lab overview

The application compares serialized values unsafely, allowing a PHP type-juggling authentication bypass.

## 2. Objective

Modify the serialized session object to access the administrator account and delete Carlos.

## 3. Walkthrough

The lab description and the provided login credentials.

![Walkthrough screenshot 1](img/1.png)

The session cookie is captured after logging in.

![Walkthrough screenshot 2](img/2.png)

The cookie is decoded into its serialized PHP object.

![Walkthrough screenshot 3](img/3.png)

The access token is changed to the integer `0`.

![Walkthrough screenshot 4](img/4.png)

The username is changed to `administrator` and the string length is updated.

![Walkthrough screenshot 5](img/5.png)

The modified session grants administrator access and permits deleting Carlos.

![Walkthrough screenshot 6](img/6.png)

Key procedure:

- Log in with `wiener:peter` and decode the Base64 session cookie.
- Change `access_token` from a string to the integer `0`, exploiting PHP’s comparison behavior.
- Change the username to `administrator` and update its serialized length to `13` characters.
- Encode the object, replace the session cookie, open the admin panel, and delete Carlos.

## 4. Implementation note

A standalone `exploit.py` is included because an approved reference implementation is available for this lab. It was syntax-checked only and was not executed.
