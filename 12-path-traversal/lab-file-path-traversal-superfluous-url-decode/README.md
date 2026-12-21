# File path traversal, traversal sequences stripped with superfluous URL-decode

## 1. Lab overview

The lab exposes a path traversal issue in an image-loading endpoint. The objective is to use double URL encoding to bypass traversal stripping that occurs before a second decode.

## 2. Objective

Use double URL encoding to bypass traversal stripping that occurs before a second decode.

## 3. Walkthrough

### Step 1: Understand the decode order

The server strips traversal sequences after one decode, then URL-decodes the value again before opening the file.

![Understand the decode order](img/1.png)

### Step 2: Double-encode the separators

Encode each slash twice so the first pass sees harmless text and the second pass reconstructs ../.

![Double-encode the separators](img/2.png)

### Step 3: Confirm arbitrary read

The decoded path resolves to /etc/passwd and the response contains passwd entries.

![Confirm arbitrary read](img/3.png)

## 4. Payload

Use the following lab-specific value in the `filename` parameter:

```text
..%252f..%252f..%252fetc/passwd
```

## 5. Python script

`exploit.py` prints the lab-specific request shape but was not executed during repository maintenance.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
