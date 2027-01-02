# Flawed enforcement of business rules

## 1. Lab overview

The purchasing workflow applies new-user discount codes inconsistently and allows the discounts to be combined.

## 2. Objective

Exploit the discount logic to buy the Lightweight l33t leather jacket for free.

## 3. Walkthrough

The lab provides the normal user credentials and a jacket purchase objective.

![Walkthrough screenshot 1](img/1.png)

A new-user discount code is available in the account workflow.

![Walkthrough screenshot 2](img/2.png)

The first discount code is applied with a POST request.

![Walkthrough screenshot 3](img/3.png)

A second attempt with the same code is rejected.

![Walkthrough screenshot 4](img/4.png)

The sign-up workflow provides another discount code.

![Walkthrough screenshot 5](img/5.png)

The second code can be applied to the cart.

![Walkthrough screenshot 6](img/6.png)

The two codes can be alternated to bypass the one-use restriction.

![Walkthrough screenshot 7](img/7.png)

The combined discounts reduce the jacket price to zero.

![Walkthrough screenshot 8](img/8.png)

Key procedure:

- Log in with `wiener:peter`.
- Add the Lightweight l33t leather jacket to the cart.
- Apply `SIGNUP30` and `NEWCUST5` alternately when the previous code is rejected.
- Continue alternating the codes until the cart total reaches `$0.00`, then complete the purchase.

## 4. Exploit

Install the dependencies, then run the script with the lab URL as an argument. The script automates the core requests for this lab:

```bash
python3 exploit.py https://YOUR-LAB-ID.web-security-academy.net
```

If you use Burp Suite, adjust the proxy settings in the file when needed. The script was not executed and no lab requests were sent during documentation.
