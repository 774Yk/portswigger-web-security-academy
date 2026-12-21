# File path traversal, traversal sequences blocked with absolute path bypass

## 1. Lab overview

The lab exposes a path traversal issue in an image-loading endpoint. The objective is to bypass blocked traversal sequences by supplying an absolute filesystem path.

## 2. Objective

Bypass blocked traversal sequences by supplying an absolute filesystem path.

## 3. Walkthrough

### Step 1: Observe the filter

A relative traversal payload is rejected because traversal sequences are blocked.

![Observe the filter](img/1.png)

### Step 2: Switch to an absolute path

Use /etc/passwd directly. The application accepts the absolute path before applying its normal image handling.

![Switch to an absolute path](img/2.png)

### Step 3: Verify the response

The returned body contains passwd entries, proving the filter can be bypassed without ../.

![Verify the response](img/3.png)

## 4. Payload

Use the following lab-specific value in the `filename` parameter:

```text
/etc/passwd
```

## 5. Python script

`exploit.py` prints the lab-specific request shape but was not executed during repository maintenance.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
