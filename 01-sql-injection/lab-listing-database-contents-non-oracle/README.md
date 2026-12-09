# SQL injection attack, listing the database contents on non-Oracle databases

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/examining-the-database/lab-listing-database-contents-non-oracle

## 1. Lab Objective

Use SQL injection in the product-category filter to enumerate the database schema, find the table and columns containing user credentials, retrieve the credentials, and log in as the administrator.

## 2. Vulnerability Explanation

The category filter is vulnerable to SQL injection and reflects the resulting query output. A `UNION SELECT` can therefore append a query that reads from other tables. The injected query must have the same number of columns as the original query and use compatible data types in the reflected positions.

For non-Oracle databases, the `information_schema.tables` and `information_schema.columns` metadata views can reveal table and column names. The lab uses randomized identifiers, so the credential table and its username and password columns must be discovered from the metadata output rather than guessed.

## 3. Solution Walkthrough

1. Modify the product-category filter request and target the `category` parameter.
2. Confirm the union shape with the documented two-column, text-compatible probe:

   ```text
   '+UNION+SELECT+'abc','def'--
   ```

3. Enumerate table names with:

   ```text
   '+UNION+SELECT+table_name,+NULL+FROM+information_schema.tables--
   ```

   Inspect the reflected output and identify the table containing user credentials.

4. Enumerate the selected table's columns with the following template, replacing `users_abcdef` with the table name discovered in the previous step:

   ```text
   '+UNION+SELECT+column_name,+NULL+FROM+information_schema.columns+WHERE+table_name='users_abcdef'--
   ```

5. Identify the columns containing usernames and passwords. The identifiers are randomized and must come from the metadata response.
6. Retrieve the credentials with this template, replacing all placeholders with the discovered names:

   ```text
   '+UNION+SELECT+username_abcdef,+password_abcdef+FROM+users_abcdef--
   ```

7. Locate the administrator row, take its password, and use the application's normal login function to authenticate as the administrator.

The exact host, HTTP method, complete request path, response markup, table suffixes, and column suffixes are instance-specific. The placeholder names above must not be treated as literal identifiers.


## 4. Walkthrough images

![found users table](img/found_users_table.png)
![lab description](img/lab_description.png)
![success](img/success.png)
![username and password columns](img/username_and_password_columns.png)
![username and passwords](img/username_and_passwords.png)

## 5. Python Script

`exploit.py` accepts the authorized lab base URL, enumerates the non-Oracle metadata tables and columns through the reflected category filter, and retrieves the administrator password after discovering the randomized identifiers.
