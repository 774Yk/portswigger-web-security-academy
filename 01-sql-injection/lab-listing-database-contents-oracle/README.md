# SQL injection attack, listing the database contents on Oracle

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/examining-the-database/lab-listing-database-contents-oracle

## 1. Lab Objective
Use the product-category filter to enumerate an Oracle schema, identify the table and columns that store credentials, retrieve the administrator credentials, and authenticate through the normal login function.

## 2. Vulnerability Explanation
The category filter is injectable and the query results are reflected in the response. A UNION query can append rows from Oracle metadata views, but it must return the same number of columns as the original query and must include a FROM clause. Oracle’s DUAL table is suitable for type probes; ALL_TABLES and ALL_TAB_COLUMNS expose the schema information needed by this lab.

## 3. Solution Walkthrough
1. Send a request through the product-category filter and determine the original query shape. The UNION probes used in this lab return two columns, and Oracle requires a valid source table for each SELECT.

   ![lab description](img/lab_description.png)

2. Confirm the Oracle syntax with a two-column probe such as:

   ```text
   ' UNION SELECT 'a', 'a' FROM DUAL--
   ```

3. Enumerate table names with `ALL_TABLES`:

   ```text
   ' UNION SELECT table_name, NULL FROM all_tables--
   ```

   Inspect the reflected rows and select the table whose name begins with `USERS_`.

   ![found users table](img/found_users_table.png)


4. Enumerate that table’s columns with `ALL_TAB_COLUMNS`, substituting the discovered table name:

   ```text
   ' UNION SELECT column_name, NULL FROM all_tab_columns WHERE table_name = 'USERS_abcdef'--
   ```

5. Identify the randomized `USERNAME_...` and `PASSWORD_...` columns, then retrieve the credential pairs:

   ```text
   ' UNION SELECT USERNAME_abcdef, PASSWORD_abcdef FROM USERS_abcdef--
   ```

   ![username and password columns](img/username_and_password_columns.png)


6. Use the administrator row and its password with the application’s normal login form.

   ![username and passwords](img/username_and_passwords.png)
   ![success](img/success.png)



## 4. Python Script
`exploit.py` accepts the lab base URL, enumerates Oracle table and column metadata through the reflected category filter, extracts the administrator credentials, and submits them to the login form. The URL is supplied as the first command-line argument; the script keeps the randomized table and column names dynamic.
