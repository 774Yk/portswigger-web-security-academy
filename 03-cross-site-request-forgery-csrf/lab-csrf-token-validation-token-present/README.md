# CSRF where token validation depends on token being present

## Lab Information
- Vulnerability section: Cross-site request forgery (CSRF)
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-token-being-present

## 1. Lab Objective

Change the victim user's email address by delivering a cross-site request that the application incorrectly accepts.

## 2. Vulnerability Explanation

Cross-site request forgery (CSRF) occurs when a state-changing endpoint relies on the victim's ambient session cookie but does not adequately establish that the request originated from the application. A malicious page can cause the victim's browser to send a request while the browser supplies the victim's authenticated cookie automatically.

## 3. Solution Walkthrough

1. Compare a POST request containing an invalid `csrf` parameter with a POST request in which the parameter is omitted entirely.

   ![Request without CSRF token](img/request_without_token.png)
2. The invalid-token request is rejected, but the request without the parameter is accepted because validation is conditional on the parameter being present.

   ![CSRF PoC generator](img/poc_generator.png)
3. Create an auto-submitting POST form containing only the email field. Do not add a `csrf` input.

   ![Test and deliver exploit](img/test_and_deliver.png)
4. Store the page in the exploit server and deliver it to the victim.

   ![Lab success](img/success.png)
The expected result is that the victim's email address is changed and the lab reports the successful outcome. The exact lab host, cookies, response details, and instance-specific values are intentionally left as placeholders.

## 4. Python Script

`exploit.py` accepts the authorized lab URL, uses the exploit server workflow required by this lab, and submits only lab-specific requests. It is provided as a reference implementation; replace the placeholder account values or payload data only with values supplied by the authorized lab instance.
