# CORS vulnerability with trusted null origin

## Lab Information
- Vulnerability section: Cross-origin resource sharing (CORS)
- Difficulty: Apprentice

## 1. Lab Objective

Use a CORS policy that trusts the `null` origin to read the authenticated `/accountDetails` response and send the administrator's API key to the exploit server.

## 2. Vulnerability Explanation

The application allows `Origin: null` and also permits credentials. A sandboxed iframe can create a request with a null origin, allowing attacker-controlled JavaScript to read the authenticated response.

## 3. Solution Walkthrough

1. Inspect the normal account-details request and response to identify the authenticated endpoint.

   ![Normal account-details request](img/accountDetails_normal_request.png)

2. Test a regular attacker origin. It is not accepted, so the basic origin-reflection technique is not sufficient for this lab.

   ![Untrusted origin rejected](img/own_origin.png)

3. Resend the request with `Origin: null`. The response allows the null origin and credentials.

   ![Null origin accepted](img/null_origin_allowed.png)

4. Use a sandboxed iframe to create a null-origin execution context.

   ![Sandboxed iframe origin behavior](img/iframes.png)

   ![Null-origin browser check](img/webdbg.png)

5. Place the credentialed request inside the sandboxed context and confirm that the response can be read.

   ![Initial null-origin payload](img/poc_payload.png)

   ![Null-origin response](img/poc_payload_response.png)

6. Extend the payload to parse the JSON response and send the username and API key to the exploit server.

   ![Final null-origin payload](img/final_payload.png)

7. Store and preview the exploit, then inspect the exploit-server log for the returned values.

   ![Exploit-server test result](img/test_run.png)

8. Deliver the exploit to the victim and submit the API key shown in the resulting log.

   ![Victim API key](img/victim_key.png)

   ![Successful lab result](img/success.png)

## 4. Python Script

`exploit.py` prints a lab-specific sandboxed-iframe payload. It accepts two positional arguments: `lab_host`, the target lab origin, and `exploit_server`, the origin that receives the extracted values. The generated HTML creates a null-origin sandbox, requests `/accountDetails` with credentials, parses the JSON response, and sends the values to the exploit server.

## Supporting Files

- `exploit.py` builds the null-origin browser payload without making network requests.
- `img/` contains the walkthrough screenshots embedded above.
