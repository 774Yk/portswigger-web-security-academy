# File path traversal, validation of start of path

## 1. Lab overview

The lab exposes a path traversal issue in an image-loading endpoint. The objective is to satisfy a required base-directory prefix while traversing to /etc/passwd.

## 2. Objective

Satisfy a required base-directory prefix while traversing to /etc/passwd.

## 3. Walkthrough

### Step 1: Identify the prefix check

The application requires the filename to begin with /var/www/images.

![Identify the prefix check](img/1.png)

### Step 2: Keep the trusted prefix

Prepend the required directory and then add three parent-directory segments.

![Keep the trusted prefix](img/2.png)

### Step 3: Reach the filesystem root

After canonicalization, the path resolves outside the image directory to /etc/passwd.

![Reach the filesystem root](img/3.png)

## 4. Payload

Use the following lab-specific value in the `filename` parameter:

```text
/var/www/images/../../../etc/passwd
```

## 5. Python script

`exploit.py` prints the lab-specific request shape but was not executed during repository maintenance.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
