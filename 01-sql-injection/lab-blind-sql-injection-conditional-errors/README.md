# Blind SQL injection with conditional errors

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/blind/lab-conditional-errors

## 1. Lab Objective

Use conditional database errors at the tracking cookie injection point to infer the `administrator` password, then log in to that account.

## 2. Vulnerability Explanation

The application evaluates the `TrackingId` cookie in a SQL query. Query results are hidden, but a database error produces a distinguishable error response. The lab uses Oracle, so valid subqueries require a table such as `dual`, and `SUBSTR` is used for character extraction.

A `CASE WHEN` expression can deliberately evaluate `TO_CHAR(1/0)` only when a tested condition is true. The resulting HTTP 500 response represents true, while the normal response represents false. This error-based oracle reveals table existence, the administrator account, password length, and each password character.

## 3. Solution Walkthrough

1. Send the request containing `TrackingId` with an unmatched quote and observe the error. Balance the syntax with two quotes, then use an Oracle expression such as `'||(SELECT '' FROM dual)||'` to confirm the database behavior.

![Lab description](img/lab_description.png)

2. Confirm that `users` exists with a single-row query such as `(SELECT '' FROM users WHERE ROWNUM = 1)`.
3. Trigger a conditional error with `CASE WHEN (1=1) THEN TO_CHAR(1/0) ELSE '' END`. A false condition should return normally.
4. Apply the condition to `username='administrator'`, then test increasing values of `LENGTH(password)>n` to determine the password length.

   ![Password length](img/length_of_password.png)

5. Test each position with `SUBSTR(password,position,1)='a` inside the `CASE` expression. Iterate through lowercase alphanumeric candidates and identify the candidate that produces the error response.

   ![Password query](img/brute_force_password_query.png)

   ![Password extraction result](img/brute_force_of_password_result.png)

   An alternative placement puts the character comparison directly in the `CASE WHEN` condition:

   ![Alternative condition placement](img/condition_different_location.png)

6. Use the recovered password to log in as `administrator`.

   ![Expected lab completion state](img/Win.png)

## 4. Python Script

`exploit.py` enumerates the administrator password by placing one candidate at a time in an Oracle `CASE` expression. It treats HTTP 500 as the true condition and accepts the lab URL, tracking-cookie prefix, and session cookie as command-line values.
