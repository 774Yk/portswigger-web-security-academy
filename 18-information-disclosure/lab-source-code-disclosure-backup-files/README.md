# Source code disclosure via backup files

## 1. Lab overview

Backup files in a hidden directory expose application source code containing a hard-coded database password.

## 2. Objective

Locate the leaked source code and submit the database password.

## 3. Walkthrough

The lab description and objective.

![Walkthrough screenshot 1](img/1.png)

`robots.txt` reveals the hidden backup location.

![Walkthrough screenshot 2](img/2.png)

The `/backup` endpoint exposes the backup file.

![Walkthrough screenshot 3](img/3.png)

The source code contains the database password.

![Walkthrough screenshot 4](img/4.png)

Key procedure:

- Request `/robots.txt` and identify the hidden `/backup` directory.
- Open the backup file exposed under that directory.
- Extract the hard-coded database password from the source and submit it.

## 4. Implementation note

A standalone `exploit.py` is included because an approved reference implementation is available. It was syntax-checked only and was not executed.
