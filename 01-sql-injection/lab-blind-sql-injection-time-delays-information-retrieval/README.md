# Blind SQL injection with time delays and information retrieval

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/blind/lab-time-delays-info-retrieval

## 1. Lab Objective

Use conditional time delays at the tracking cookie injection point to infer the password of the `administrator` user, then log in to that account.

## 2. Vulnerability Explanation

The application executes the SQL query synchronously but does not expose its results or errors. PostgreSQL's `pg_sleep` function can therefore act as a timing oracle. A `CASE` expression sleeps for ten seconds when a tested condition is true and returns immediately when it is false.

The `users` table can be queried for the administrator account. Testing password length and then one character at a time with `SUBSTRING` turns the timing difference into an information-retrieval channel.

## 3. Solution Walkthrough

1. Identify a request containing `TrackingId` and inject a conditional PostgreSQL expression. First compare true and false conditions, using a ten-second sleep for true and `pg_sleep(0)` for false.

   ![lab description](img/lab_description.png)
   ![confirm injectable delay](img/confirm_injectable_delay.png)

2. Test `username='administrator'` in a query against `users` to confirm the account through the delayed response.

   ![table check](img/table_check.png)
   ![columns check](img/columns_check.png)
   ![username check](img/username_check.png)

3. Test increasing values of `LENGTH(password)>n` until the delay stops, determining the password length.

   ![length of password cookie](img/length_of_password_cookie.png)
   ![password length pool issue](img/password_length_pool_issue.png)
   ![password length new pool](img/password_length_new_pool.png)
   ![password length](img/password_length.png)

4. Test each position with `SUBSTRING(password,position,1)='a` inside the same `CASE` expression. Iterate through lowercase alphanumeric candidates and identify the one that produces the longer response.

   ![cookie enumerate password](img/cookie_enumerate_password.png)
   ![password result](img/password_result.png)

5. Send the requests sequentially so concurrent traffic does not make timing comparisons unreliable. Repeat for every password position.
6. Use the recovered password to log in as `administrator`.

   ![success](img/success.png)



## 4. Python Script

`exploit.py` iterates through password positions and lowercase alphanumeric candidates. It submits a conditional `pg_sleep` expression through the tracking cookie and treats a response longer than the delay threshold as a matching character. The lab URL, tracking-cookie prefix, and session cookie are command-line values.
