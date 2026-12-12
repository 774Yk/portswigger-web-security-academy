# CSRF where token is not tied to user session

## Lab Information
- Vulnerability section: Cross-site request forgery (CSRF)
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-not-tied-to-user-session

## 1. Lab Objective

Change the victim user's email address by delivering a cross-site request that the application incorrectly accepts.

## 2. Vulnerability Explanation

Cross-site request forgery (CSRF) occurs when a state-changing endpoint relies on the victim's ambient session cookie but does not adequately establish that the request originated from the application. A malicious page can cause the victim's browser to send a request while the browser supplies the victim's authenticated cookie automatically.

## 3. Solution Walkthrough

1. Authenticate to the permitted ordinary-user account and obtain a valid CSRF token from the email-change form.

   ![Email change form](img/change_email.png)
2. Confirm the token can be accepted in a different session, demonstrating that its validity is not bound to the session that issued it.

   ![Token reuse attempt](img/attempt_to_reuse_token.png)

   ![Manipulated request](img/manipulate_request.png)
3. Create an auto-submitting POST form containing the victim-targeted email value and the valid token obtained from the separate session.

   ![CSRF PoC generator](img/poc_generator.png)
4. Store the page in the exploit server and deliver it to the victim. The victim's session accepts the token because the token is not session-bound.

   ![Test and deliver exploit](img/test_and_deliver.png)

   ![Lab success](img/success.png)
The expected result is that the victim's email address is changed and the lab reports the successful outcome. The exact lab host, cookies, response details, and instance-specific values are intentionally left as placeholders.

## 4. Python Script

`exploit.py` accepts the authorized lab URL, uses the exploit server workflow required by this lab, and submits only lab-specific requests. It is provided as a reference implementation; replace the placeholder account values or payload data only with values supplied by the authorized lab instance.
