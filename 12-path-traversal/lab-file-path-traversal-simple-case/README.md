# File path traversal, simple case

## 1. Lab overview

The lab exposes a path traversal issue in an image-loading endpoint. The objective is to retrieve the contents of /etc/passwd from the product image loader.

## 2. Objective

Retrieve the contents of /etc/passwd from the product image loader.

## 3. Walkthrough

### Step 1: Identify the file parameter

Open a product page and inspect the image request. The image loader accepts a filename parameter.

![Identify the file parameter](img/1.png)

### Step 2: Use traversal sequences

Replace the image filename with ../../../etc/passwd. The three parent-directory steps escape the image directory.

![Use traversal sequences](img/2.png)

### Step 3: Confirm the file contents

The response contains the Unix password-file format, which confirms arbitrary file read.

![Confirm the file contents](img/3.png)

## 4. Payload

Use the following lab-specific value in the `filename` parameter:

```text
../../../etc/passwd
```

## 5. Python script

`exploit.py` prints the lab-specific request shape but was not executed during repository maintenance.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
