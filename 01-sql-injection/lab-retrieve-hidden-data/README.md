# SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Apprentice
- Lab page: https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data

## 1. Lab Objective

Cause the application to display one or more unreleased products by manipulating the product-category filter.

## 2. Vulnerability Explanation

The category value is incorporated into a SQL `WHERE` clause without being kept separate from SQL syntax. The documented query shape is:

```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```

The `released = 1` condition limits the normal response to products that have been released. By injecting SQL into the category value, the `WHERE` logic can be changed so that it is always true, while a comment marker removes the remaining part of the original query. This removes the restriction that hides unreleased products.

## 3. Solution Walkthrough

1. Use the request that applies the product-category filter. The vulnerable input is the `category` parameter.
2. Replace the category value with `'+OR+1=1--` in its URL-encoded query-string form. The plus signs represent spaces in the request.
3. The injected `OR 1=1` expression is always true. The trailing `--` comments out the remainder of the original SQL statement, including the `released = 1` predicate.
4. Submit the modified request without changing unrelated request data.
5. The response should include one or more unreleased products, which is the objective of the lab.

The exact lab-instance host, full request path, headers, cookies, and response markup are instance-specific and are not required to describe the injection logic.


## 4. Walkthrough images

![lab description](img/lab_description.png)
![result](img/result.png)
![url encode](img/url_encode.png)

## 5. Python Script

`exploit.py` accepts the authorized lab base URL and the category payload as command-line arguments. It sends the category-filter request through the locally configured proxy and checks the response for an unreleased-product marker.
