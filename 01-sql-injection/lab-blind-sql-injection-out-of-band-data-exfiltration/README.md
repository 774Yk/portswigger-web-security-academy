# Blind SQL injection with out-of-band data exfiltration

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band-data-exfiltration

## 1. Lab Objective

Use an out-of-band SQL injection to exfiltrate the administrator password and use it to access the administrator account.

## 2. Vulnerability Explanation

The tracking cookie is concatenated into an Oracle query whose results are not reflected in the response. An XML external entity can make the database contact a Collaborator host. Concatenating the administrator password into the hostname turns that network request into a data-exfiltration channel.

## 3. Solution Walkthrough

1. Capture a request containing `TrackingId` and create a fresh Burp Collaborator payload.
2. Use an Oracle `SELECT` expression that reads the password for the `administrator` row in the `users` table.
3. Concatenate that value with the Collaborator hostname inside the external entity URL and inject the resulting expression into `TrackingId`.
4. Read the returned subdomain in Collaborator, separate the password from the fixed hostname, and use the value to authenticate as `administrator`.

## 4. Prevention

Use parameterized queries, disable external entity resolution, and apply egress controls that prevent database servers from making arbitrary outbound requests.
