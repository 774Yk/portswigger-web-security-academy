# SQL injection attack, querying the database type and version on MySQL and Microsoft

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-mysql-microsoft

## 1. Lab Objective

Exploit the SQL injection in the product-category filter and display the database version string.

## 2. Vulnerability Explanation

The category filter incorporates attacker-controlled input into a SQL query, and query results are reflected in the product response. A `UNION SELECT` can append a query that returns a database-generated version value. For the union to work, the injected query must have the same column count as the original query and compatible data types in the returned positions.

The documented database-independent version expression for the lab's MySQL and Microsoft SQL Server cases is `@@version`. MySQL also supports `VERSION()`, but the lab's cross-database form uses `@@version`.

## 3. Solution Walkthrough

1. Identify the product-category filter request and target its `category` parameter.
2. Determine the number of columns returned by the original query. The documented solution uses two columns. This can be checked with incrementing `ORDER BY` indexes or `UNION SELECT` probes containing `NULL` values.
3. Check which union positions accept text. The documented result is that both columns can carry string values.
4. Use a two-column union that places a harmless string in one column and `@@version` in the other, then comments out the original query remainder:

   ```text
   '+UNION+SELECT+'a',@@version#
   ```

   The plus signs represent spaces in the URL-encoded request. The `#` comment marker is the documented form for the MySQL-backed case. When testing Microsoft SQL Server syntax, the `--` comment marker requires the appropriate trailing whitespace.

5. Inspect the returned product-list response for the database version string. Displaying the version information satisfies the lab objective.

The exact backend for a generated instance, request path, category value, host, session state, and response markup are not assumed here. The payload is recorded in its documented URL-encoded form rather than expanded into an instance-specific request.


## 4. Walkthrough images

![lab description](img/lab_description.png)
![success](img/success.png)
![version information](img/version_information.png)

## 5. Python Script

`exploit.py` accepts the authorized lab base URL, sends the `@@version` union payload through the locally configured proxy, and reports a version-like value found in the response.
