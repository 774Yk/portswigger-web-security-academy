# OS command injection, simple case

## 1. Lab Overview

The product stock checker places user-controlled product and store identifiers into a shell command and returns the command output in the response.

## 2. Objective

Inject `whoami` into the stock request and read the command output.

## 3. Walkthrough

Inspect the stock checker and identify the request parameters that reach the shell command.

Lab context and description.

![Walkthrough screenshot 1](img/1.png)

The product stock checker.

![Walkthrough screenshot 2](img/2.png)

The normal stock-check request.

![Walkthrough screenshot 3](img/3.png)

The modified request containing the command separator.

![Walkthrough screenshot 4](img/4.png)

The `whoami` payload and response.

![Walkthrough screenshot 5](img/5.png)

The stock-check command context.

![Walkthrough screenshot 6](img/6.png)

The command output used for the objective.

![Walkthrough screenshot 7](img/7.png)

The resulting lab response.

![Walkthrough screenshot 8](img/8.png)


Use the lab-specific payload in the product identifier:

```text
productId=1;whoami;#&storeId=1
```

## 4. Python Script

`exploit.py` submits the stock-check request with the `whoami` payload. It accepts `--host` for the lab base URL and an optional `--proxy` for request inspection.

Usage:

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
