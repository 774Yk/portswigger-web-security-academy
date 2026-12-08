# Visible error-based SQL injection

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/blind/lab-sql-injection-visible-error-based

## 1. Lab Objective

Use a verbose database error at the tracking cookie injection point to disclose the `administrator` password, then log in as that user.

## 2. Vulnerability Explanation

The application inserts the `TrackingId` cookie into a SQL query and exposes database error details. The error output can reveal the value produced by an expression when that value is cast to an integer. Because the `users` query can be constrained to one row, the database error becomes a direct data-leak channel.

The cookie has a length limit, so the original tracking value is removed to leave space for the injection and comment marker. A PostgreSQL-style `CAST` expression causes the selected username or password to appear in the invalid-integer error.

## 3. Solution Walkthrough

1. Locate a request containing `TrackingId` and append a quote to observe the verbose error. Add `--` after the injected expression to comment out the remainder of the original query.
2. Establish a valid boolean expression with a cast, such as `1=CAST((SELECT 1) AS int)`.
3. Remove the original cookie value if needed to stay within the cookie length limit. Use `1=CAST((SELECT username FROM users LIMIT 1) AS int)--` so the selected value is converted to an integer.
4. Read the database error to obtain the first username. Replace `username` with `password` in the same single-row query to disclose the administrator password.
5. Use the disclosed password to log in as `administrator`.

## 4. Python Script

`exploit.py` sends a configurable tracking-cookie expression that casts a single selected value to an integer and prints the response. The script accepts the lab URL and optional tracking-cookie prefix as command-line values; the response body contains the database error used for manual extraction.
