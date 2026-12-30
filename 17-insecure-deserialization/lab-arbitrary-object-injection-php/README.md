# Arbitrary object injection in PHP

## 1. Lab overview

A client-controlled serialized session allows an attacker to inject an arbitrary PHP object whose destructor deletes a file.

## 2. Objective

Obtain the PHP source, construct a malicious serialized object, and delete `/home/carlos/morale.txt`.

## 3. Walkthrough

The lab description and login credentials.

![Walkthrough screenshot 1](img/1.png)

A session request is intercepted after login.

![Walkthrough screenshot 2](img/2.png)

The serialized session cookie is decoded.

![Walkthrough screenshot 3](img/3.png)

A PHP library file is identified from the application.

![Walkthrough screenshot 4](img/4.png)

The backup source file reveals the `CustomTemplate` class.

![Walkthrough screenshot 5](img/5.png)

The destructor behavior and file path properties are inspected.

![Walkthrough screenshot 6](img/6.png)

A serialized `CustomTemplate` object is constructed for the target file.

![Walkthrough screenshot 7](img/7.png)

The malicious object is Base64-encoded and placed in the session cookie.

![Walkthrough screenshot 8](img/8.png)

The request causes an error while deleting the target file and solving the lab.

![Walkthrough screenshot 9](img/9.png)

Key procedure:

- Log in with `wiener:peter` and decode the session cookie.
- Retrieve the editor backup file `/libs/CustomTemplate.php~` to inspect the destructor and private property names.
- Construct a serialized `CustomTemplate` object whose `lock_file_path` points to `/home/carlos/morale.txt`.
- Encode the object, place it in the session cookie, and send a request to trigger deserialization.

## 4. Implementation note

A standalone `exploit.py` is included because an approved reference implementation is available for this lab. It was syntax-checked only and was not executed.
