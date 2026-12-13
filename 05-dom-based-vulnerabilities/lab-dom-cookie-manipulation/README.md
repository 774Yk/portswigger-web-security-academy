# DOM-based cookie manipulation

## Lab Information
- Vulnerability section: DOM-based vulnerabilities
- Difficulty: Practitioner
- Lab page: https://portswigger.net/web-security/dom-based/cookie-manipulation/lab-dom-cookie-manipulation

## 1. Lab Objective

Poison the client-side `lastViewedProduct` cookie so the home page renders a script that calls `print()`.

## 2. Vulnerability Explanation

A product page stores `window.location` in a client-side cookie. The home page later trusts that cookie when building the last-viewed-product link, allowing markup to be introduced into the page.

## 3. Solution Walkthrough

1. Inspect the product-page script. It stores `window.location` in `lastViewedProduct`, so attacker-controlled URL text becomes cookie data.

   ![DOM-based cookie manipulation walkthrough step 1](img/cookie_source.png)

2. Load a product URL with an appended payload such as `&'><script>print()</script>`. The browser records the crafted URL in the cookie.

   ![DOM-based cookie manipulation walkthrough step 2](img/home_cookie.png)

3. Return to the home page and inspect the cookie-backed Last viewed product control. Its generated link contains the attacker-controlled value.

   ![DOM-based cookie manipulation walkthrough step 3](img/crafted_url.png)

4. Use an iframe whose first load sets the poisoned URL and whose `onload` navigates to the home page. This preserves the lab-specific sequencing needed for the client-side cookie flow.

   ![DOM-based cookie manipulation walkthrough step 4](img/last_product.png)

5. Deliver the stored exploit to the victim. When the home page renders the poisoned cookie value, the script executes and calls `print()`.

   ![DOM-based cookie manipulation walkthrough step 5](img/xss_payload.png)

## 4. Python Script

`exploit.py` prints the lab-specific payload or redirect URL from the supplied arguments. Its inputs, sink, endpoint, and payload are specific to this lab.
