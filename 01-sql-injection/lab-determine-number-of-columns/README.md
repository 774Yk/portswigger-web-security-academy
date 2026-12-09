# SQL injection UNION attack, determining the number of columns returned by the query

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns

## 1. Lab Objective
Determine how many columns the product-category query returns so that a subsequent UNION SELECT has a compatible shape.

## 2. Vulnerability Explanation
A UNION query is only valid when its SELECT list has the same number of columns as the original query. The error response changes when too many NULL expressions are supplied, allowing the column count to be inferred without needing to know the column data types.

## 3. Solution Walkthrough
1. Target the `category` parameter in the product filter.
2. Inject a UNION SELECT containing one NULL expression and increase the number of NULL expressions one at a time. Terminate the injected statement with a comment marker appropriate to the database syntax.
3. Compare each response with the normal response. The first request that returns without the application’s server-error response uses the original column count.
4. In this lab the successful UNION shape contains two columns. A representative probe is:

   ```text
   ' UNION SELECT NULL, NULL--
   ```

5. Use that two-column shape for later UNION payloads.


## 4. Walkthrough images

![lab description](img/lab_description.png)
![success](img/success.png)

## 5. Python Script
`exploit.py` accepts the lab base URL and sends progressively wider NULL-only UNION probes to the category filter. It reports the first column count whose response does not contain the application error marker.
