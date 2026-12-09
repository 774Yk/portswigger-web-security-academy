# SQL injection UNION attack, finding a column containing text

## Lab Information
- Vulnerability section: SQL injection
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text

## 1. Lab Objective
Identify which column in the reflected UNION result accepts text, then place the lab-provided marker string in that column.

## 2. Vulnerability Explanation
After the UNION column count is known, each result position may still have a different data type. Supplying NULL to every position establishes a valid shape; replacing one NULL at a time with a string reveals which position is text-compatible and reflected.

## 3. Solution Walkthrough
1. Read the marker string requested by the lab from the page.
2. Determine the number of columns with NULL probes. The lab uses two columns, so begin with:

   ```text
   ' UNION SELECT NULL, NULL--
   ```

3. Replace one NULL at a time with the marker string while leaving the other positions as NULL. For example:

   ```text
   ' UNION SELECT 'target', NULL--
   ```

   Repeat for the second position.
4. Identify the request that is accepted and reflects the marker. That position is the text-compatible column required by the lab.
5. Keep the successful marker value in the discovered position; do not alter unrelated query parameters.


## 4. Walkthrough images

![Injected content](img/Injected content.png)
![lab description](img/lab_description.png)
![other columns](img/other_columns.png)
![success](img/success.png)

## 5. Python Script
`exploit.py` accepts the lab base URL, reads the required marker from the public lab page response, tests each position in the two-column UNION shape, and reports the text-compatible column.
