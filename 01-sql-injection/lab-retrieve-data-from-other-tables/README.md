# SQL injection UNION attack, retrieving data from other tables

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables

## 1. Lab Objective
Use a UNION query to retrieve the administrator password from the `users` table and use it to authenticate.

## 2. Vulnerability Explanation
The product-category filter reflects UNION query results. Because the lab exposes a two-column result with compatible text positions, an injected SELECT can read the `username` and `password` columns from the `users` table and return the administrator row.

## 3. Solution Walkthrough
1. Target the `category` parameter and use the known two-column UNION shape.
2. Retrieve the administrator row from the credential table:

   ```text
   ' UNION SELECT username, password FROM users WHERE username = 'administrator'--
   ```

3. Read the administrator password from the reflected response.
4. Request the login page, preserve its session state, and include the returned CSRF token when submitting the normal login form.
5. Submit `administrator` and the extracted password. The walkthrough does not require changing the password or modifying any other account.


## 4. Walkthrough images

![credentials](img/credentials.png)
![lab description](img/lab_description.png)
![success](img/success.png)

## 5. Python Script
`exploit.py` accepts the lab base URL, retrieves the administrator password through the category filter, obtains the login form token in the same session, and submits the administrator login request.
