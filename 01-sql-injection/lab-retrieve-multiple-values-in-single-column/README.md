# SQL injection UNION attack, retrieving multiple values in a single column

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-multiple-values-in-single-column

## 1. Lab Objective
Combine the administrator username and password into one reflected column, extract the password, and authenticate as the administrator.

## 2. Vulnerability Explanation
The UNION result reflects only one text-compatible position, so separate username and password columns cannot both be displayed. A database string-concatenation expression combines the two values with a delimiter in the single reflected column.

## 3. Solution Walkthrough
1. Target the `category` parameter and use the lab’s two-column UNION shape.
2. Concatenate each user’s username and password into the reflected column. For the database used by this lab, a representative expression is:

   ```text
   ' UNION SELECT NULL, username || ':' || password FROM users--
   ```

3. Locate the `administrator:<password>` value in the response and separate the password at the delimiter.
4. Request the login page in the same session, extract its CSRF token, and submit the administrator username and recovered password through the normal login form.


## 4. Walkthrough images

![credentials](img/credentials.png)
![db query](img/db_query.png)
![db used](img/db_used.png)
![lab description](img/lab_description.png)
![postgres concat cheatsheet](img/postgres_concat_cheatsheet.png)
![success](img/success.png)

## 5. Python Script
`exploit.py` accepts the lab base URL, retrieves the concatenated administrator credential from the reflected UNION result, obtains the login CSRF token, and submits the normal administrator login request.
