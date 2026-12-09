# SQL injection vulnerability allowing login bypass

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/sql-injection/lab-login-bypass

## 1. Lab Objective

Use SQL injection in the login function to authenticate as the `administrator` user without knowing the administrator's password.

## 2. Vulnerability Explanation

The login function places the submitted username and password into an authentication query. A representative form is:

```sql
SELECT * FROM users WHERE username = '<username>' AND password = '<password>'
```

If the username value closes the quoted string and adds a SQL comment, the remainder of the query can be ignored. The password predicate is then no longer part of the effective query, so the row for the administrator username is sufficient for the application to treat the login as successful.

## 3. Solution Walkthrough

1. Use the login function and capture the normal login request for modification.

   ![lab description](img/lab_description.png)
   ![query string](img/query_string.png)

2. Change the value of the `username` parameter to `administrator'--`.

   ![inject in username browser](img/inject_in_username_browser.png)
   ![request data username](img/request_data_username.png)

3. Keep the password parameter present as required by the login form. The attack does not require discovering or supplying the administrator's real password because the comment truncates the password condition.

   ![inject in password](img/inject_in_password.png)

4. Submit the modified login request.
5. The expected result is authentication as the administrator user.

The exact login route, HTTP method, content type, CSRF fields, cookies, and response marker are instance-specific and are intentionally not inferred here.

   ![success](img/success.png)
   ![success banner](img/success_banner.png)



## 4. Python Script

`exploit.py` accepts the authorized lab URL and username payload, obtains the form token, submits the login request with a placeholder password, and checks whether the response indicates an authenticated session.
