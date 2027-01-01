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

## 4. Implementation note

A standalone `exploit.py` is included because an approved reference implementation is available. It was syntax-checked only and was not executed.
