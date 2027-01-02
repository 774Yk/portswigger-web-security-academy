# Insufficient workflow validation

## 1. Lab overview

The purchasing workflow does not verify that the order-confirmation step follows a successful payment.

## 2. Objective

Exploit the order-confirmation workflow to buy the Lightweight l33t leather jacket without sufficient funds.

## 3. Walkthrough

The lab provides normal user credentials and a jacket purchase objective.

![Walkthrough screenshot 1](img/1.png)

A cheaper product is used to observe the normal order workflow.

![Walkthrough screenshot 2](img/2.png)

The Place order action generates a POST request.

![Walkthrough screenshot 3](img/3.png)

A successful order redirects to the order-confirmation endpoint.

![Walkthrough screenshot 4](img/4.png)

The jacket purchase fails because the cart reports insufficient funds.

![Walkthrough screenshot 5](img/5.png)

Replacing the error URL with the order-confirmation URL creates the order.

![Walkthrough screenshot 6](img/6.png)

Key procedure:

- Log in with `wiener:peter`.
- Add the Lightweight l33t leather jacket to the cart and place the order.
- Capture the redirect to `/cart?err=INSUFFICIENT_FUNDS`.
- Replace the error path with `/cart/order-confirmation?order-confirmed=true` and request it to complete the purchase.

## 4. Exploit

Install the dependencies, then run the script with the lab URL as an argument. The script automates the core requests for this lab:

```bash
python3 exploit.py https://YOUR-LAB-ID.web-security-academy.net
```

If you use Burp Suite, adjust the proxy settings in the file when needed. The script was not executed and no lab requests were sent during documentation.
