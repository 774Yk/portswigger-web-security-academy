# Blind SQL injection with time delays

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/blind/lab-time-delays

## 1. Lab Objective

Use the tracking cookie to cause a ten-second database delay and demonstrate blind SQL injection through response timing.

## 2. Vulnerability Explanation

The application evaluates the `TrackingId` cookie in a SQL query and returns the response synchronously. It hides both query results and errors, but a database sleep function delays the response. The delay is observable even when the application gives no other indication of the query outcome.

The lab uses PostgreSQL syntax. The `pg_sleep` function pauses query execution for the requested number of seconds, and a comment marker prevents the original query from interfering with the injected expression.

## 3. Solution Walkthrough

1. Identify a request containing the `TrackingId` cookie.
2. Append a PostgreSQL sleep expression such as `'||pg_sleep(10)--` to the cookie value.
3. Submit the request and compare its elapsed time with a normal request. A response taking about ten seconds demonstrates that the injected function executed.


## 4. Walkthrough images

![lab description](img/lab_description.png)
![request](img/request.png)
![success](img/success.png)

## 5. Python Script

`exploit.py` sends the time-delay expression through the tracking cookie and reports whether the observed response time exceeds the ten-second threshold. It accepts the lab URL and tracking-cookie prefix as command-line values.
