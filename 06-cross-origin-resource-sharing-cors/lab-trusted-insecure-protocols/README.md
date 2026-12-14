# CORS vulnerability with trusted insecure protocols

## Lab Information
- Vulnerability section: Cross-origin resource sharing (CORS)
- Difficulty: Practitioner

## 1. Lab Objective

Use the trust granted to an HTTP subdomain to run JavaScript in an allowed origin, read the authenticated `/accountDetails` response, and send the administrator's API key to the exploit server.

## 2. Vulnerability Explanation

The HTTPS application trusts a subdomain regardless of whether the origin uses HTTP or HTTPS. The trusted subdomain also exposes an injection point, so JavaScript executed there can make a credentialed CORS request to the HTTPS application and read the response.

## 3. Solution Walkthrough

1. Inspect the account page and identify the client-side request that retrieves the API key.

   ![HTML that retrieves the account key](img/HTML_code_to_obtain_key.png)

   ![Request for account details](img/request_to_obtain_key.png)

2. Try a direct request from an untrusted origin. Although the response contains the data, the browser blocks the script from reading it because the CORS permission is absent.

   ![Initial JavaScript request](img/javascript_first_attempt.png)

   ![Initial request response](img/javascript_first_attempt_response.png)

   ![Browser CORS block](img/first_attempt_cors_blocked.png)

3. Find the product parameter that permits script injection on the trusted stock subdomain.

   ![XSS discovery result](img/burp_discovers_xss.png)

   ![Confirmed trusted-origin injection](img/xss_found.png)

4. Combine the trusted-origin injection with a credentialed request to `/accountDetails`. Encode the characters that would otherwise terminate the surrounding script or change the target URL's query parameters.

   ![Combined malicious JavaScript](img/malicious_js.png)

5. Store the exploit and inspect the log to confirm that the browser sent the API key to the exploit server.

   ![Exploit-server log result](img/test_run.png)

6. Deliver the exploit to the victim and submit the returned administrator API key.

   ![Victim API key](img/victim_key.png)

   ![Successful lab result](img/success.png)

## 4. Python Script

`exploit.py` prints a lab-specific HTML payload that navigates to the trusted stock subdomain and injects the CORS request through its product parameter. It accepts three positional arguments: `lab_host`, the HTTPS lab origin; `stock_host`, the trusted stock-subdomain origin; and `exploit_server`, the origin that receives the extracted values. The script only formats the payload and does not make network requests.

## Supporting Files

- `exploit.py` builds the trusted-subdomain XSS and CORS payload for this lab.
- `img/` contains the walkthrough screenshots embedded above.
