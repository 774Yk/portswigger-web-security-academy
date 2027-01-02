# Inconsistent handling of exceptional input

## 1. Lab overview

Registration and authorization validate an unusually long email address differently, allowing a normal user to satisfy an employee-domain check.

## 2. Objective

Exploit the inconsistent email validation to access the admin panel and delete Carlos.

## 3. Walkthrough

The lab provides a private mail server and an administrative deletion objective.

![Walkthrough screenshot 1](img/1.png)

Registering as Carlos is not possible, so a different username is used.

![Walkthrough screenshot 2](img/2.png)

The newly registered account cannot initially access `/admin`.

![Walkthrough screenshot 3](img/3.png)

A very long subdomain is supplied in the registration email address.

![Walkthrough screenshot 4](img/4.png)

The email local part and domain reach the application length boundary.

![Walkthrough screenshot 5](img/5.png)

The crafted registration request places the employee domain before the long subdomain.

![Walkthrough screenshot 6](img/6.png)

The application interprets the effective domain as `dontwannacry.com`.

![Walkthrough screenshot 7](img/7.png)

The admin panel becomes accessible and Carlos can be deleted.

![Walkthrough screenshot 8](img/8.png)

Key procedure:

- Open the lab mail client and note the unique mail-server URL.
- Register a user with a very long email address containing `@dontwannacry.com` before the exploit-server subdomain.
- Confirm the account through the private mail server.
- Log in, access `/admin`, and delete Carlos.

## 4. Exploit

Install the dependencies, then run the script with the lab URL as an argument. The script automates the core requests for this lab:

```bash
python3 exploit.py https://YOUR-LAB-ID.web-security-academy.net
```

If you use Burp Suite, adjust the proxy settings in the file when needed. The script was not executed and no lab requests were sent during documentation.
