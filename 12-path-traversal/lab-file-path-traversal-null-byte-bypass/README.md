# File path traversal, validation of file extension with null byte bypass

## 1. Lab overview

The image endpoint validates that the requested filename ends with an allowed image extension, but the validation can be bypassed with a null byte. The file path is still vulnerable to traversal.

## 2. Objective

Retrieve the contents of `/etc/passwd` while satisfying the image-extension check.

## 3. Walkthrough

The lab description and objective.

![Walkthrough screenshot 1](img/1.png)

The image request and `filename` parameter.

![Walkthrough screenshot 2](img/2.png)

The null-byte traversal request and returned file content.

![Walkthrough screenshot 3](img/3.png)

Use the following value in the `filename` parameter:

```text
../../../etc/passwd%00.png
```

The suffix satisfies the extension check, while the null byte terminates the filename before the `.png` portion is used to open the target file.

## 4. Python script

`exploit.py` sends the lab-specific null-byte traversal request and accepts `--host` plus an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
