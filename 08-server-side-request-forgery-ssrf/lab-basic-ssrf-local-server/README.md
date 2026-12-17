# Basic SSRF against the local server

## Lab Information
- Vulnerability section: Server-side request forgery (SSRF)
- Difficulty: Apprentice

## 1. Lab Objective

Use the stock-check request to access the local administration interface and delete the user `carlos`.

## 2. Vulnerability Explanation

The server fetches the URL supplied in the `stockApi` parameter. Because the request is made server-side, changing that value to a localhost administration URL bypasses the browser's access restrictions.

## 3. Solution Walkthrough

1. Open the stock-check feature and identify the request containing `stockApi`.

   ![Stock-check feature](img/1.png)

The next screenshot shows the stock-check control that sends the identified request.

   ![Stock-check control](img/2.png)

2. Intercept the generated request and replace the stock API URL with `http://localhost/admin`.

   ![Original stock request](img/3.png)

The following image shows the same request after the local-server target is applied.

   ![Local administration request](img/4.png)

3. Read the returned administration HTML to identify the delete endpoint.

   ![Administration response](img/5.png)

4. Request `http://localhost/admin/delete?username=carlos` through `stockApi`.

   ![Delete request](img/6.png)

5. The server-side fetch reaches the internal delete endpoint.

   ![Delete response](img/7.png)

## 4. Python Script

`exploit.py` prints the lab-specific `stockApi` values. It accepts `--host`, defaulting to `http://localhost`, and `--username`, defaulting to `carlos`. The script only formats URLs and does not send requests.

## Supporting Files

- `exploit.py` builds the local-admin SSRF URLs.
- `img/` contains the walkthrough screenshots embedded above.
