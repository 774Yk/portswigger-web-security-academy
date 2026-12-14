# Exploiting XXE using external entities to retrieve files

## Lab Information
- Vulnerability section: XML external entity (XXE) injection
- Difficulty: Apprentice

## 1. Lab Objective

Use an external XML entity in the stock-check request to retrieve `/etc/passwd` from the application server.

## 2. Vulnerability Explanation

The stock-check endpoint parses attacker-controlled XML with external entities enabled. A `DOCTYPE` declaration can define an entity backed by a local file, and placing that entity in a returned XML value causes the file contents to appear in the response.

## 3. Solution Walkthrough

1. Submit a normal stock-check request and identify the XML body and the value that is reflected in the response.

   ![Normal stock-check request](img/1.png)

2. Add an external entity declaration between the XML declaration and the root element:

   ```xml
   <!DOCTYPE test [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>
   ```

3. Replace the product identifier with `&xxe;` so the parser resolves the file-backed entity in a returned value.

   ![XXE entity payload](img/2.png)

4. Send the modified request. The response includes the contents of `/etc/passwd` after the invalid product message.

   ![Retrieved file contents](img/3.png)

## 4. Python Script

`exploit.py` prints the lab-specific XML request body. It accepts an optional `--file` argument, which defaults to `/etc/passwd`, and an optional `--product-id` argument for the surrounding stock-check value. The script only formats the XML payload.

## Supporting Files

- `exploit.py` builds the external-entity XML body for this lab.
- `img/` contains the walkthrough screenshots embedded above.
