# PortSwigger Web Security Academy

My personal collection of PortSwigger Web Security Academy labs write-ups and payloads.

## Vulnerability sections

1. SQL injection
2. Cross-site scripting
3. Cross-site request forgery (CSRF)
4. Clickjacking
5. DOM-based vulnerabilities
6. Cross-origin resource sharing (CORS)
7. XML external entity (XXE) injection
8. Server-side request forgery (SSRF)
9. HTTP request smuggling
10. OS command injection
11. Server-side template injection
12. Path traversal
13. Access control vulnerabilities
14. Authentication
15. WebSockets
16. Web cache poisoning
17. Insecure deserialization
18. Information disclosure
19. Business logic vulnerabilities
20. HTTP Host header attacks
21. OAuth authentication
22. File upload vulnerabilities
23. JWT
24. Essential skills
25. Prototype pollution
26. GraphQL API vulnerabilities
27. Race conditions
28. NoSQL injection
29. API testing
30. Web LLM attacks
31. Web cache deception
32. MCP server vulnerabilities

## Solved Labs

### SQL injection

- [SQL injection vulnerability in WHERE clause allowing retrieval of hidden data](01-sql-injection/lab-retrieve-hidden-data/)
- [SQL injection vulnerability allowing login bypass](01-sql-injection/lab-login-bypass/)
- [SQL injection attack, querying the database type and version on Oracle](01-sql-injection/lab-querying-database-version-oracle/)
- [SQL injection attack, querying the database type and version on MySQL and Microsoft](01-sql-injection/lab-querying-database-version-mysql-microsoft/)
- [SQL injection attack, listing the database contents on non-Oracle databases](01-sql-injection/lab-listing-database-contents-non-oracle/)

- [SQL injection attack, listing the database contents on Oracle](01-sql-injection/lab-listing-database-contents-oracle/)
- [SQL injection UNION attack, determining the number of columns returned by the query](01-sql-injection/lab-determine-number-of-columns/)
- [SQL injection UNION attack, finding a column containing text](01-sql-injection/lab-find-column-containing-text/)
- [SQL injection UNION attack, retrieving data from other tables](01-sql-injection/lab-retrieve-data-from-other-tables/)
- [SQL injection UNION attack, retrieving multiple values in a single column](01-sql-injection/lab-retrieve-multiple-values-in-single-column/)
- [Blind SQL injection with conditional responses](01-sql-injection/lab-blind-sql-injection-conditional-responses/)
- [Blind SQL injection with conditional errors](01-sql-injection/lab-blind-sql-injection-conditional-errors/)
- [Visible error-based SQL injection](01-sql-injection/lab-visible-error-based-sql-injection/)
- [Blind SQL injection with time delays](01-sql-injection/lab-blind-sql-injection-time-delays/)
- [Blind SQL injection with time delays and information retrieval](01-sql-injection/lab-blind-sql-injection-time-delays-information-retrieval/)
- [Blind SQL injection with out-of-band interaction](01-sql-injection/lab-blind-sql-injection-out-of-band-interaction/)
- [Blind SQL injection with out-of-band data exfiltration](01-sql-injection/lab-blind-sql-injection-out-of-band-data-exfiltration/)
- [SQL injection with filter bypass via XML encoding](01-sql-injection/lab-sql-injection-filter-bypass-xml-encoding/)

### Cross-site scripting

- [Reflected XSS into HTML context with nothing encoded](02-cross-site-scripting/lab-reflected-xss-html-context-nothing-encoded/)
- [Stored XSS into HTML context with nothing encoded](02-cross-site-scripting/lab-stored-xss-html-context-nothing-encoded/)

- [DOM XSS in document.write sink using source location.search](02-cross-site-scripting/lab-dom-xss-document-write-sink/)
- [DOM XSS in innerHTML sink using source location.search](02-cross-site-scripting/lab-dom-xss-innerhtml-sink/)
- [DOM XSS in jQuery anchor href attribute sink using location.search source](02-cross-site-scripting/lab-dom-xss-jquery-href-attribute-sink/)
- [DOM XSS in jQuery selector sink using a hashchange event](02-cross-site-scripting/lab-dom-xss-jquery-selector-hashchange/)


### Cross-site request forgery (CSRF)

- [CSRF vulnerability with no defenses](03-cross-site-request-forgery-csrf/lab-csrf-vulnerability-with-no-defenses/)
- [CSRF where token validation depends on request method](03-cross-site-request-forgery-csrf/lab-csrf-token-validation-request-method/)
- [CSRF where token validation depends on token being present](03-cross-site-request-forgery-csrf/lab-csrf-token-validation-token-present/)
- [CSRF where token is not tied to user session](03-cross-site-request-forgery-csrf/lab-csrf-token-not-tied-to-user-session/)
- [CSRF where token is tied to non-session cookie](03-cross-site-request-forgery-csrf/lab-csrf-token-tied-to-non-session-cookie/)

### Clickjacking

- [Basic clickjacking with CSRF token protection](04-clickjacking/lab-basic-clickjacking-with-csrf-token-protection/)
- [Clickjacking with form input data prefilled from a URL parameter](04-clickjacking/lab-clickjacking-with-form-input-data-prefilled-from-a-url-parameter/)
- [Clickjacking with a frame buster script](04-clickjacking/lab-clickjacking-with-a-frame-buster-script/)
- [Exploiting clickjacking vulnerability to trigger DOM-based XSS](04-clickjacking/lab-exploiting-clickjacking-vulnerability-to-trigger-dom-based-xss/)
- [Multistep clickjacking](04-clickjacking/lab-multistep-clickjacking/)

### DOM-based vulnerabilities

- [DOM XSS using web messages](05-dom-based-vulnerabilities/lab-dom-xss-using-web-messages/)
- [DOM XSS using web messages and a JavaScript URL](05-dom-based-vulnerabilities/lab-dom-xss-web-messages-javascript-url/)
- [DOM XSS using web messages and JSON.parse](05-dom-based-vulnerabilities/lab-dom-xss-web-messages-json-parse/)
- [DOM-based open redirection](05-dom-based-vulnerabilities/lab-dom-open-redirection/)
- [DOM-based cookie manipulation](05-dom-based-vulnerabilities/lab-dom-cookie-manipulation/)

### Cross-origin resource sharing (CORS)

- [CORS vulnerability with basic origin reflection](06-cross-origin-resource-sharing-cors/lab-basic-origin-reflection/)
- [CORS vulnerability with trusted null origin](06-cross-origin-resource-sharing-cors/lab-trusted-null-origin/)
- [CORS vulnerability with trusted insecure protocols](06-cross-origin-resource-sharing-cors/lab-trusted-insecure-protocols/)

### XML external entity (XXE) injection

- [Exploiting XXE using external entities to retrieve files](07-xml-external-entity-xxe/lab-external-entities-retrieve-files/)
- [Exploiting XXE to perform SSRF attacks](07-xml-external-entity-xxe/lab-xxe-ssrf/)
- [Blind XXE with out-of-band interaction](07-xml-external-entity-xxe/lab-blind-xxe-oob/)
- [Blind XXE with out-of-band interaction via XML parameter entities](07-xml-external-entity-xxe/lab-blind-xxe-parameter-entities/)
- [Exploiting blind XXE to exfiltrate data using a malicious external DTD](07-xml-external-entity-xxe/lab-blind-xxe-external-dtd/)
- [Exploiting blind XXE to retrieve data via error messages](07-xml-external-entity-xxe/lab-blind-xxe-error-messages/)
- [Exploiting XInclude to retrieve files](07-xml-external-entity-xxe/lab-xinclude-retrieve-files/)
- [Exploiting XXE via image file upload](07-xml-external-entity-xxe/lab-xxe-image-file-upload/)

### Server-side request forgery (SSRF)

- [Basic SSRF against the local server](08-server-side-request-forgery-ssrf/lab-basic-ssrf-local-server/)
- [Basic SSRF against another back-end system](08-server-side-request-forgery-ssrf/lab-basic-ssrf-backend-system/)
- [SSRF with blacklist-based input filter](08-server-side-request-forgery-ssrf/lab-ssrf-blacklist-filter/)
- [SSRF with filter bypass via open redirection vulnerability](08-server-side-request-forgery-ssrf/lab-ssrf-open-redirection-bypass/)
- [SSRF with whitelist-based input filter](08-server-side-request-forgery-ssrf/lab-ssrf-whitelist-filter/)
- [Blind SSRF with out-of-band detection](08-server-side-request-forgery-ssrf/lab-blind-ssrf-oob/)
- [Blind SSRF with Shellshock exploitation](08-server-side-request-forgery-ssrf/lab-blind-ssrf-shellshock/)

### HTTP request smuggling

- [HTTP request smuggling, basic CL.TE vulnerability](09-http-request-smuggling/lab-basic-cl-te/)
- [Exploiting HTTP request smuggling to reveal front-end request rewriting](09-http-request-smuggling/lab-front-end-request-rewriting/)
- [Exploiting HTTP request smuggling to capture other users' requests](09-http-request-smuggling/lab-capture-victim-requests/)
- [Exploiting HTTP request smuggling to deliver reflected XSS](09-http-request-smuggling/lab-deliver-reflected-xss/)
- [Response queue poisoning via H2.TE request smuggling](09-http-request-smuggling/lab-response-queue-poisoning-h2-te/)
- [H2.CL request smuggling](09-http-request-smuggling/lab-h2-cl/)
- [HTTP/2 request smuggling via CRLF injection](09-http-request-smuggling/lab-http2-crlf-injection/)
- [HTTP/2 request splitting via CRLF injection](09-http-request-smuggling/lab-http2-request-splitting-crlf/)
- [CL.0 request smuggling](09-http-request-smuggling/lab-cl-0/)
- [HTTP request smuggling, basic TE.CL vulnerability](09-http-request-smuggling/lab-basic-te-cl/)
- [HTTP request smuggling, obfuscating the TE header](09-http-request-smuggling/lab-obfuscating-te-header/)
- [HTTP request smuggling, confirming a CL.TE vulnerability via differential responses](09-http-request-smuggling/lab-confirming-cl-te-differential/)
- [HTTP request smuggling, confirming a TE.CL vulnerability via differential responses](09-http-request-smuggling/lab-confirming-te-cl-differential/)
- [Exploiting HTTP request smuggling to bypass front-end security controls, CL.TE vulnerability](09-http-request-smuggling/lab-bypass-front-end-cl-te/)
- [Exploiting HTTP request smuggling to bypass front-end security controls, TE.CL vulnerability](09-http-request-smuggling/lab-bypass-front-end-te-cl/)

### OS command injection

- [OS command injection, simple case](10-os-command-injection/lab-simple-case/)
- [Blind OS command injection with time delays](10-os-command-injection/lab-blind-time-delays/)

### Server-side template injection

- [Basic server-side template injection](11-server-side-template-injection/lab-server-side-template-injection-basic/)
- [Basic server-side template injection (code context)](11-server-side-template-injection/lab-server-side-template-injection-basic-code-context/)
- [Server-side template injection using documentation](11-server-side-template-injection/lab-server-side-template-injection-using-documentation/)
- [Server-side template injection in an unknown language with a documented exploit](11-server-side-template-injection/lab-server-side-template-injection-in-an-unknown-language-with-a-documented-exploit/)
- [Server-side template injection with information disclosure via user-supplied objects](11-server-side-template-injection/lab-server-side-template-injection-with-information-disclosure-via-user-supplied-objects/)

### Path traversal

- [File path traversal, simple case](12-path-traversal/lab-file-path-traversal-simple-case/)
- [File path traversal, traversal sequences blocked with absolute path bypass](12-path-traversal/lab-file-path-traversal-absolute-path-bypass/)
- [File path traversal, traversal sequences stripped non-recursively](12-path-traversal/lab-file-path-traversal-sequences-stripped-non-recursively/)
- [File path traversal, traversal sequences stripped with superfluous URL-decode](12-path-traversal/lab-file-path-traversal-superfluous-url-decode/)
- [File path traversal, validation of start of path](12-path-traversal/lab-file-path-traversal-validate-start-of-path/)
- [File path traversal, validation of file extension with null byte bypass](12-path-traversal/lab-file-path-traversal-null-byte-bypass/)

### Access control vulnerabilities

- [Unprotected admin functionality](13-access-control-vulnerabilities/lab-unprotected-admin-functionality/)
- [Unprotected admin functionality with unpredictable URL](13-access-control-vulnerabilities/lab-unprotected-admin-unpredictable-url/)
- [User role controlled by request parameter](13-access-control-vulnerabilities/lab-user-role-request-parameter/)
- [User role can be modified in user profile](13-access-control-vulnerabilities/lab-user-role-profile/)

- [User ID controlled by request parameter](13-access-control-vulnerabilities/lab-user-id-request-parameter/)
- [User ID controlled by request parameter, with unpredictable user IDs](13-access-control-vulnerabilities/lab-user-id-unpredictable/)
- [User ID controlled by request parameter with data leakage in redirect](13-access-control-vulnerabilities/lab-user-id-redirect-leakage/)
- [User ID controlled by request parameter with password disclosure](13-access-control-vulnerabilities/lab-user-id-password-disclosure/)
- [Insecure direct object references](13-access-control-vulnerabilities/lab-insecure-direct-object-references/)
- [URL-based access control can be circumvented](13-access-control-vulnerabilities/lab-url-based-access-control/)
- [Method-based access control can be circumvented](13-access-control-vulnerabilities/lab-method-based-access-control/)
- [Multi-step process with no access control on one step](13-access-control-vulnerabilities/lab-multi-step-access-control/)
- [Referer-based access control](13-access-control-vulnerabilities/lab-referer-based-access-control/)

### Authentication

- [Username enumeration via different responses](14-authentication/lab-username-enumeration-different-responses/)
- [2FA simple bypass](14-authentication/lab-2fa-simple-bypass/)
- [Password reset broken logic](14-authentication/lab-password-reset-broken-logic/)
- [Username enumeration via subtly different responses](14-authentication/lab-username-enumeration-subtle-responses/)
- [Username enumeration via response timing](14-authentication/lab-username-enumeration-response-timing/)
- [Broken brute-force protection, IP block](14-authentication/lab-broken-brute-force-ip-block/)
- [Username enumeration via account lock](14-authentication/lab-username-enumeration-account-lock/)
- [2FA broken logic](14-authentication/lab-2fa-broken-logic/)
- [Brute-forcing a stay-logged-in cookie](14-authentication/lab-stay-logged-in-cookie/)
- [Offline password cracking](14-authentication/lab-offline-password-cracking/)
- [Password reset poisoning via middleware](14-authentication/lab-password-reset-poisoning-middleware/)
- [Password brute-force via password change](14-authentication/lab-password-brute-force-password-change/)

### WebSockets

- [Manipulating WebSocket messages to exploit vulnerabilities](15-websockets/lab-manipulating-websocket-messages/)
- [Manipulating the WebSocket handshake to exploit vulnerabilities](15-websockets/lab-manipulating-websocket-handshake/)
- [Cross-site WebSocket hijacking](15-websockets/lab-cross-site-websocket-hijacking/)

### Web cache poisoning

- [Web cache poisoning with an unkeyed header](16-web-cache-poisoning/lab-web-cache-poisoning-unkeyed-header/)
- [Web cache poisoning with an unkeyed cookie](16-web-cache-poisoning/lab-web-cache-poisoning-unkeyed-cookie/)
- [Web cache poisoning with multiple headers](16-web-cache-poisoning/lab-web-cache-poisoning-multiple-headers/)
- [Targeted web cache poisoning using an unknown header](16-web-cache-poisoning/lab-targeted-web-cache-poisoning-unknown-header/)
- [Web cache poisoning via an unkeyed query string](16-web-cache-poisoning/lab-web-cache-poisoning-unkeyed-query-string/)
- [Web cache poisoning via an unkeyed query parameter](16-web-cache-poisoning/lab-web-cache-poisoning-unkeyed-query-parameter/)
- [Parameter cloaking](16-web-cache-poisoning/lab-parameter-cloaking/)
- [Web cache poisoning via a fat GET request](16-web-cache-poisoning/lab-web-cache-poisoning-fat-get-request/)
- [URL normalization](16-web-cache-poisoning/lab-url-normalization/)

### Insecure deserialization

- [Modifying serialized objects](17-insecure-deserialization/lab-modifying-serialized-objects/)
- [Modifying serialized data types](17-insecure-deserialization/lab-modifying-serialized-data-types/)
- [Using application functionality to exploit insecure deserialization](17-insecure-deserialization/lab-using-application-functionality/)
- [Arbitrary object injection in PHP](17-insecure-deserialization/lab-arbitrary-object-injection-php/)
- [Exploiting Java deserialization with Apache Commons](17-insecure-deserialization/lab-exploiting-java-deserialization-apache-commons/)
- [Exploiting PHP deserialization with a pre-built gadget chain](17-insecure-deserialization/lab-exploiting-php-deserialization-prebuilt-gadget-chain/)
- [Exploiting Ruby deserialization using a documented gadget chain](17-insecure-deserialization/lab-exploiting-ruby-deserialization-documented-gadget-chain/)

### Information disclosure

- [Information disclosure in error messages](18-information-disclosure/lab-information-disclosure-error-messages/)
- [Information disclosure on debug page](18-information-disclosure/lab-information-disclosure-debug-page/)
- [Source code disclosure via backup files](18-information-disclosure/lab-source-code-disclosure-backup-files/)
- [Authentication bypass via information disclosure](18-information-disclosure/lab-authentication-bypass-via-information-disclosure/)
- [Information disclosure in version control history](18-information-disclosure/lab-information-disclosure-version-control-history/)

### Business logic vulnerabilities

- [Excessive trust in client-side controls](19-business-logic-vulnerabilities/lab-excessive-trust-client-side-controls/)
- [High-level logic vulnerability](19-business-logic-vulnerabilities/lab-high-level-logic-vulnerability/)
- [Inconsistent security controls](19-business-logic-vulnerabilities/lab-inconsistent-security-controls/)
- [Flawed enforcement of business rules](19-business-logic-vulnerabilities/lab-flawed-enforcement-business-rules/)
- [Low-level logic flaw](19-business-logic-vulnerabilities/lab-low-level-logic-flaw/)
- [Inconsistent handling of exceptional input](19-business-logic-vulnerabilities/lab-inconsistent-handling-exceptional-input/)
- [Weak isolation on dual-use endpoint](19-business-logic-vulnerabilities/lab-weak-isolation-dual-use-endpoint/)
- [Insufficient workflow validation](19-business-logic-vulnerabilities/lab-insufficient-workflow-validation/)
