# Information disclosure in version control history

## 1. Lab overview

A publicly accessible Git repository exposes deleted sensitive files in its version history.

## 2. Objective

Recover the administrator password from the version-control history, log in, and delete Carlos.

## 3. Walkthrough

The lab description and objective.

![Walkthrough screenshot 1](img/1.png)

The exposed `.git` directory allows directory listing.

![Walkthrough screenshot 2](img/2.png)

The repository is downloaded for offline inspection.

![Walkthrough screenshot 3](img/3.png)

The latest commit shows deleted sensitive files.

![Walkthrough screenshot 4](img/4.png)

An earlier commit restores the deleted administrator configuration.

![Walkthrough screenshot 5](img/5.png)

The recovered administrator credentials are used to delete Carlos.

![Walkthrough screenshot 6](img/6.png)

Key procedure:

- Locate the exposed `.git` directory and download the repository for offline inspection.
- Inspect the history and identify the commit containing the deleted administrator configuration.
- Restore or read the earlier version of `admin.conf` and recover the password.
- Log in as the administrator and delete Carlos.

## 4. Exploit

On Linux, install the dependencies and run the script with the lab URL as an argument. The script downloads the `.git` directory, extracts the administrator password from the history, then attempts to log in and delete Carlos:

```bash
python3 exploit.py https://YOUR-LAB-ID.web-security-academy.net
```

You may need WSL on Windows. You can also adjust the proxy settings in the file when using Burp Suite. The script was not executed and no lab requests were sent during documentation.
