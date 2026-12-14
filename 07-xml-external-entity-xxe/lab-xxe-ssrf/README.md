# Exploiting XXE to perform SSRF attacks

## Lab Information
- Vulnerability section: XML external entity (XXE) injection
- Difficulty: Apprentice

## 1. Lab Objective

Use an external XML entity to make the application request the simulated EC2 metadata service and retrieve the administrator IAM secret access key.

## 2. Vulnerability Explanation

The stock-check endpoint resolves external entities and returns their values. Defining an entity with an internal HTTP URL turns the XML parser into a server-side request forgery primitive, allowing the attacker to explore an internal metadata endpoint.

## 3. Solution Walkthrough

1. Submit a normal stock-check request and identify the XML body and reflected product value.

   ![Normal stock-check request](img/1.png)

2. Define an external entity that targets the metadata service:

   ```xml
   <!DOCTYPE test [ <!ENTITY xxe SYSTEM "http://169.254.169.254/"> ]>
   ```

   Replace the product identifier with `&xxe;` and send the request.

3. Follow the metadata paths returned by the application until reaching `/latest/meta-data/iam/security-credentials/admin`.

   ![Metadata endpoint response](img/2.png)

4. Submit the final entity URL for the credentials path. The response contains JSON with the administrator's `SecretAccessKey`.

   ![Retrieved IAM credentials](img/3.png)

## 4. Python Script

`exploit.py` prints the lab-specific XML request body for a metadata URL. It accepts an optional `--metadata-url` argument, defaulting to `http://169.254.169.254/latest/meta-data/iam/security-credentials/admin`, and an optional `--product-id` argument for the surrounding stock-check value. The script only formats the XML payload.

## Supporting Files

- `exploit.py` builds the XXE-to-SSRF XML body for this lab.
- `img/` contains the walkthrough screenshots embedded above.
