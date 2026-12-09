# Blind SQL injection with out-of-band interaction

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band

## 1. Lab Objective

Use a blind SQL injection in the tracking cookie to trigger an out-of-band interaction from the database server.

## 2. Vulnerability Explanation

The tracking cookie is inserted into a SQL query, but the application does not return query results or database errors. The backend can still be induced to resolve an attacker-controlled host through an Oracle XML external entity. That network interaction becomes the observable result of the injection.

## 3. Solution Walkthrough

1. Capture a request that contains the `TrackingId` cookie and keep the session cookie available for the request.
2. Create a fresh Burp Collaborator payload and place its hostname in an XML external entity declaration.
3. Build an Oracle expression that calls `EXTRACTVALUE` on an XML document containing the external entity. Use the expression as the injected value in `TrackingId`.
4. Send the request and monitor the Collaborator client for a DNS or HTTP interaction from the database server.

## 4. Prevention

Use parameterized queries for the tracking lookup, disable XML external entity processing where it is not required, and restrict outbound connections from database infrastructure.
