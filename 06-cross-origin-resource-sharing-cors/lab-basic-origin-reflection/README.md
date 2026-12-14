# CORS vulnerability with basic origin reflection

## Lab Information
- Vulnerability section: Cross-origin resource sharing (CORS)
- Difficulty: Apprentice

## 1. Lab Objective

Use an origin-reflecting CORS policy to read the authenticated `/accountDetails` response and send the administrator's API key to the exploit server.

## 2. Vulnerability Explanation

The application reflects the request's `Origin` value in `Access-Control-Allow-Origin` and permits credentialed requests. A malicious page can therefore read an authenticated cross-origin response instead of being limited by the same-origin policy.

## 3. Solution Walkthrough

1. Sign in and identify the account-details request that returns the API key.

   ![Account page showing the initial authenticated state](img/account_wiener.png)

2. Review the request and response for `/accountDetails`.

   ![Account-details request](img/js_ajax_request.png)

   ![Account-details response](img/js_ajax_response.png)

3. Resend the request with an attacker-controlled `Origin` header. The response reflects that value in `Access-Control-Allow-Origin` while allowing credentials.

   ![Reflected CORS origin](img/reflected_origin.png)

4. Create a browser-side request that reads `/accountDetails` with credentials. A first version can display the returned response while the payload is being shaped.

   ![Initial exploit payload](img/first_exploit.png)

   ![Readable account-details response](img/obtained_accountDetails.png)

5. Parse the JSON response and issue a second request to the exploit server containing the returned username and API key.

   ![Final exploit payload](img/final_exploit.png)

6. Deliver the stored exploit to the victim and inspect the resulting log entry.

   ![Exfiltrated log entry](img/log_entry.png)

7. Submit the API key shown in the log to the lab's answer form.

   ![Successful lab result](img/success.png)

## 4. Python Script

`exploit.py` prints a lab-specific HTML payload. It accepts two positional arguments: `lab_host`, the target lab origin, and `exploit_server`, the origin that receives the extracted values. The generated payload requests `/accountDetails` with credentials, parses the JSON response, and sends the username and API key to the exploit server.

## Supporting Files

- `exploit.py` builds the browser payload for this lab without making network requests.
- `img/` contains the walkthrough screenshots embedded above.
