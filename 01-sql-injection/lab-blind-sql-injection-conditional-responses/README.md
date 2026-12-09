# Blind SQL injection with conditional responses

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/blind/lab-conditional-responses

## 1. Lab Objective

Use the tracking cookie injection point to infer the password of the `administrator` user from conditional responses, then use the recovered password on the account login.

## 2. Vulnerability Explanation

The application places the `TrackingId` cookie inside a SQL query. It does not return the query result or database errors, but it displays a `Welcome back` message when the query returns at least one row. That message becomes a boolean oracle: a true injected condition produces the message, while a false condition does not.

The `users` table contains `username` and `password` columns. A scalar subquery can test whether the table and administrator account exist, compare the password length, and extract one character at a time with `SUBSTRING`.

## 3. Solution Walkthrough

1. Identify a request containing the `TrackingId` cookie and preserve the rest of the request.

   ![lab description](img/lab_description.png)

2. Append a true condition such as `' AND '1'='1` to the cookie value. Confirm that the response includes `Welcome back`.
3. Change the condition to `' AND '1'='2`. The message should disappear, establishing the true and false response states.
4. Use a subquery such as `(SELECT 'a' FROM users LIMIT 1)='a` to confirm the `users` table, then test for `username='administrator'`.
5. Test increasing values in `LENGTH(password)>n` until the response changes. This establishes the password length.

   ![length of password](img/length_of_password.png)
   ![length of password result](img/length_of_password_result.png)

6. Test each character position with a condition shaped like `(SELECT SUBSTRING(password,1,1) FROM users WHERE username='administrator')='a`. Repeat for each position and each lowercase alphanumeric candidate, using the presence of `Welcome back` to identify the matching character.

   ![enumerate password first](img/enumerate_password_first.png)
   ![enumerate password cluster bomb](img/enumerate_password_cluster_bomb.png)
   ![enumerate password result](img/enumerate_password_result.png)

7. Use the resulting password to log in as `administrator`.

   ![Win](img/Win.png)



## 4. Python Script

`exploit.py` accepts the lab base URL and iterates through password positions and lowercase alphanumeric candidates. It places each candidate in a `TrackingId` condition and treats the `Welcome back` marker as the true response. The URL, session cookie, and tracking-cookie prefix are command-line values so they can be set for the assigned lab instance.
