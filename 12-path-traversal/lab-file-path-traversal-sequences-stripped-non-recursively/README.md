# File path traversal, traversal sequences stripped non-recursively

## 1. Lab overview

The lab exposes a path traversal issue in an image-loading endpoint. The objective is to bypass a non-recursive traversal-sequence filter and read /etc/passwd.

## 2. Objective

Bypass a non-recursive traversal-sequence filter and read /etc/passwd.

## 3. Walkthrough

### Step 1: Test the blocked form

A normal ../../../etc/passwd payload is rewritten because the application removes traversal sequences.

![Test the blocked form](img/1.png)

### Step 2: Nest the sequences

Use ....//, which becomes ../ after one non-recursive removal pass.

![Nest the sequences](img/2.png)

### Step 3: Read the target file

Repeat the nested sequence enough times to leave the application image directory and request /etc/passwd.

![Read the target file](img/3.png)

## 4. Payload

Use the following lab-specific value in the `filename` parameter:

```text
....//....//....//etc/passwd
```

## 5. Python script

`exploit.py` prints the lab-specific request shape but was not executed during repository maintenance.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
