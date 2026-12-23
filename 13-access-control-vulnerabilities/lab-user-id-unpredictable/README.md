# User ID controlled by request parameter, with unpredictable user IDs

## 1. Lab overview

The account page uses unpredictable GUIDs as user identifiers, but a blog post discloses Carlos's GUID.

## 2. Objective

Find Carlos's GUID, obtain his API key, and submit it as the solution.

## 3. Walkthrough

The account page and GUID-based user identifier.

![Walkthrough screenshot 1](img/1.png)

The normal account request showing the ID parameter.

![Walkthrough screenshot 2](img/2.png)

A blog post disclosing Carlos's GUID.

![Walkthrough screenshot 3](img/3.png)

The account request using the discovered GUID and exposed API key.

![Walkthrough screenshot 4](img/4.png)

Inspect blog posts until the author link reveals Carlos's GUID. Request `/my-account?id=GUID`, extract the API key, and submit it to the lab.

## 4. Python script

`exploit.py` scans the blog posts for Carlos's GUID, retrieves the corresponding account page, and submits the API key. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
