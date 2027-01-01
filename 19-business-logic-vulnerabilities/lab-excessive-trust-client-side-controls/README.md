# Excessive trust in client-side controls

## 1. Lab overview

The purchasing workflow trusts a client-supplied price parameter.

## 2. Objective

Exploit the price validation flaw to buy the Lightweight l33t leather jacket at an unintended price.

## 3. Walkthrough

The lab description and objective.

![Walkthrough screenshot 1](img/1.png)

The add-to-cart request contains a client-controlled `price` parameter.

![Walkthrough screenshot 2](img/2.png)

Changing the price to a low value allows the jacket to be purchased.

![Walkthrough screenshot 3](img/3.png)

Key procedure:

- Log in with `wiener:peter`.
- Add the jacket to the cart while changing the submitted price parameter to a low value.
- Complete checkout and verify the lab is solved.

## 4. Exploit

Install the dependencies, then run the script with the lab URL as an argument. The script logs in, changes the submitted jacket price, and attempts to complete the purchase:

```bash
python3 exploit.py https://YOUR-LAB-ID.web-security-academy.net
```

If you use Burp Suite, adjust the proxy settings in the file when needed. The script was not executed and no lab requests were sent during documentation.
