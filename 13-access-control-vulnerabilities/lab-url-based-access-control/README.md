# URL-based access control can be circumvented

## 1. Lab overview

The unauthenticated `/admin` panel is blocked by the front end, but the back end honors the `X-Original-URL` header.

## 2. Objective

Access the admin panel and delete Carlos.

## 3. Walkthrough

The lab description and target objective.

![Walkthrough screenshot 1](img/1.png)

A direct request to `/admin` returns HTTP 403.

![Walkthrough screenshot 2](img/2.png)

Using `X-Original-URL: /admin/` exposes the admin panel.

![Walkthrough screenshot 3](img/3.png)

Using `X-Original-URL: /admin/delete` with `username=carlos` deletes the user.

![Walkthrough screenshot 4](img/4.png)

Request `/` with `X-Original-URL: /admin/` to reach the panel. Then send `/` with `X-Original-URL: /admin/delete` and `username=carlos` in the query string.

## 4. Python script

`exploit.py` uses the original URL header to request the delete endpoint. It accepts `--host` and an optional `--proxy`.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net
```
