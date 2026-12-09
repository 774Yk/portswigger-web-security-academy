# SQL injection attack, querying the database type and version on Oracle

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle

## 1. Lab Objective

Exploit the SQL injection in the product-category filter and display the Oracle database version string in the application response.

## 2. Vulnerability Explanation

The category filter places attacker-controlled input into a SQL query, and the resulting rows are reflected by the application. A `UNION SELECT` can append a second query whose output is rendered in the existing response. The injected query must return the same number of columns as the original query, and values placed in reflected columns must use compatible data types.

Oracle requires every `SELECT` statement to have a `FROM` clause. The single-row `DUAL` table can satisfy that requirement during column and type checks. Oracle exposes version-banner information through `V$VERSION`, whose `BANNER` column can be selected for display.

## 3. Solution Walkthrough

1. Use the product-category filter request. The vulnerable input is the `category` parameter.
2. Establish the output shape. The documented solution uses two returned columns, with both columns able to carry text.
3. Verify the two-column Oracle `UNION` shape with:

   ```text
   '+UNION+SELECT+'abc','def'+FROM+dual--
   ```

   In this URL-encoded form, plus signs represent spaces. `DUAL` supplies the required Oracle `FROM` source.

4. Query the Oracle version banner with:

   ```text
   '+UNION+SELECT+BANNER,+NULL+FROM+v$version--
   ```

   `BANNER` is placed in the first output column and `NULL` in the second so that the injected query retains two columns.

5. Read the displayed version-banner value in the response. Displaying that Oracle version information satisfies the lab objective.

The exact lab host, request path beyond the category-filter location, headers, cookies, and any CSRF fields are instance-specific and are not inferred here.


## 4. Walkthrough images

![lab description](img/lab_description.png)
![result](img/result.png)
![success](img/success.png)

## 5. Python Script

`exploit.py` accepts the authorized lab base URL, sends the Oracle `V$VERSION` union payload through the locally configured proxy, and extracts an Oracle version string from the response.
