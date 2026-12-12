# CSRF where token validation depends on request method

## Lab Information
- Vulnerability section: Cross-site request forgery (CSRF)
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-request-method

## 1. Lab Objective

Change the victim user's email address by delivering a cross-site request that the application incorrectly accepts.

## 2. Vulnerability Explanation

Cross-site request forgery (CSRF) occurs when a state-changing endpoint relies on the victim's ambient session cookie but does not adequately establish that the request originated from the application. A malicious page can cause the victim's browser to send a request while the browser supplies the victim's authenticated cookie automatically.

## 3. Solution Walkthrough

1. Send a normal email-change request to Repeater and observe that changing the CSRF token causes the POST request to be rejected.

   ![Normal GET email change request](img/get_change_normal.png)
2. Change the request method to `GET` and keep the email parameter in the query string. The vulnerable implementation no longer applies token validation to this method.

   ![GET request without token](img/get_no_token.png)
3. Build an auto-submitting GET form for `/my-account/change-email` with the new email address as a hidden field.

   ![CSRF PoC generator](img/poc_generator.png)
4. Store the page in the exploit server and deliver it to the victim. The browser sends the GET request with the victim's session cookie.

   ![Test and deliver exploit](img/test_and_deliver_exploit.png)

   ![Lab success](img/success.png)
The expected result is that the victim's email address is changed and the lab reports the successful outcome. The exact lab host, cookies, response details, and instance-specific values are intentionally left as placeholders.

## 4. Python Script

`exploit.py` accepts the authorized lab URL, uses the exploit server workflow required by this lab, and submits only lab-specific requests. It is provided as a reference implementation; replace the placeholder account values or payload data only with values supplied by the authorized lab instance.
