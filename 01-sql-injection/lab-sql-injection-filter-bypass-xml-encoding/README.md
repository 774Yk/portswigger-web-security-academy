# SQL injection with filter bypass via XML encoding

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/lab-sql-injection-with-filter-bypass-via-xml-encoding

## 1. Lab Objective

Bypass a SQL injection filter in the stock check request, retrieve the administrator credentials, and authenticate as that user.

## 2. Vulnerability Explanation

The stock check feature accepts XML and uses a value from that XML in a SQL query. A filter blocks obvious SQL injection text before the XML parser decodes character references. Encoding selected characters as XML entities changes what the filter sees while the database receives the decoded SQL syntax.

## 3. Solution Walkthrough

1. Submit a normal stock check request and identify the XML element whose value is used by the database query.
2. Confirm the query context and the number of returned columns with harmless variations of the stock-check value.
3. Construct a `UNION SELECT` expression that returns the `username` and `password` values from `users`. Encode blocked characters as XML character references inside the request body.
4. Send the encoded XML request, read the administrator credentials from the stock response, and use them to authenticate.

## 4. Prevention

Use parameterized database queries, parse and validate XML before applying security filters, and reject unexpected values by schema and type instead of filtering SQL keywords.

## 5. Python Script

`exploit.py` builds the XML stock-check body with an entity-encoded SQL expression. It accepts the lab URL as a command-line argument and sends the request only when explicitly run.
