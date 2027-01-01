# Inconsistent security controls

## 1. Lab overview

The application applies employee-domain restrictions inconsistently across registration, email changes, and administration.

## 2. Objective

Use the inconsistent controls to access the admin panel and delete Carlos.

## 3. Walkthrough

The lab description and objective.

![Walkthrough screenshot 1](img/1.png)

A normal user account can be registered even though the username is restricted.

![Walkthrough screenshot 2](img/2.png)

The new account cannot initially access `/admin`.

![Walkthrough screenshot 3](img/3.png)

Changing the email to the employee domain bypasses the restriction.

![Walkthrough screenshot 4](img/4.png)

The admin panel becomes available and Carlos can be deleted.

![Walkthrough screenshot 5](img/5.png)

Key procedure:

- Register a normal account such as `test`.
- Change the account email to an address ending in `@dontwannacry.com`.
- Access `/admin` after the email change.
- Delete Carlos from the admin panel.

## 4. Implementation note

A standalone `exploit.py` is included because an approved reference implementation is available. It was syntax-checked only and was not executed.
