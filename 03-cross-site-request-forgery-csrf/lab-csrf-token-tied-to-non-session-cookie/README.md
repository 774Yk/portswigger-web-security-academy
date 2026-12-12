# CSRF where token is tied to non-session cookie

## Lab Information
- Vulnerability section: Cross-site request forgery (CSRF)
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-tied-to-non-session-cookie

## 1. Lab Objective

Change the victim user's email address by delivering a cross-site request that the application incorrectly accepts.

## 2. Vulnerability Explanation

Cross-site request forgery (CSRF) occurs when a state-changing endpoint relies on the victim's ambient session cookie but does not adequately establish that the request originated from the application. A malicious page can cause the victim's browser to send a request while the browser supplies the victim's authenticated cookie automatically.

## 3. Solution Walkthrough

1. In a permitted session, record the CSRF token and the separate `csrfKey` cookie used by the email-change request.

   ![First email change request](img/change_mail_request_session_1.png)

   ![Second email change request](img/change_mail_request_session_2.png)
2. Verify that the token is associated with the `csrfKey` value rather than the authenticated session.

   ![Search cookie reflection](img/search_cookie.png)
3. Use the search reflection to inject a `Set-Cookie` response header that sets the victim's `csrfKey` to the recorded value. URL-encode the line break and cookie syntax.

   ![Manipulated email request](img/change_email_request_manipulated.png)
4. Host a page that first loads the cookie-injection URL and then submits the email-change form with the matching CSRF token.

   ![Attack HTML](img/attack_html.png)
5. Store the exploit and deliver it to the victim. The victim's browser receives the attacker-controlled `csrfKey`, so the token and cookie pair passes validation.

   ![Lab success](img/success.png)
The expected result is that the victim's email address is changed and the lab reports the successful outcome. The exact lab host, cookies, response details, and instance-specific values are intentionally left as placeholders.

## 4. Python Script

`exploit.py` accepts the authorized lab URL, uses the exploit server workflow required by this lab, and submits only lab-specific requests. It is provided as a reference implementation; replace the placeholder account values or payload data only with values supplied by the authorized lab instance.
