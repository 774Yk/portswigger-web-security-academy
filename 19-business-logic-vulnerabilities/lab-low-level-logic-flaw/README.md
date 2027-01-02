# Low-level logic flaw

## 1. Lab overview

The application does not safely validate large quantities, allowing integer overflow behavior to produce an unintended cart total.

## 2. Objective

Exploit the quantity handling flaw to buy the Lightweight l33t leather jacket at an unintended price.

## 3. Walkthrough

The lab requires a jacket purchase and recommends controlled, single-request Intruder attacks.

![Walkthrough screenshot 1](img/1.png)

The add-to-cart request contains the quantity parameter.

![Walkthrough screenshot 2](img/2.png)

The checkout request is identified.

![Walkthrough screenshot 3](img/3.png)

An initial quantity produces a very large positive total.

![Walkthrough screenshot 4](img/4.png)

A larger quantity causes the total to wrap to a negative value.

![Walkthrough screenshot 5](img/5.png)

The integer boundary explains the quantity calculation.

![Walkthrough screenshot 6](img/6.png)

The quantity calculation is prepared for the large request.

![Walkthrough screenshot 7](img/7.png)

The large quantity is sent to the cart.

![Walkthrough screenshot 8](img/8.png)

The cart total is brought close to zero.

![Walkthrough screenshot 9](img/9.png)

A second product is used to move the total into the affordable range.

![Walkthrough screenshot 10](img/10.png)

Intruder is configured to attack the quantity parameter.

![Walkthrough screenshot 11](img/11.png)

Null payloads are selected for the repeated requests.

![Walkthrough screenshot 12](img/12.png)

Concurrency is limited to one request at a time.

![Walkthrough screenshot 13](img/13.png)

The resulting cart can be purchased at the unintended price.

![Walkthrough screenshot 14](img/14.png)

Key procedure:

- Log in with `wiener:peter`.
- Send the add-to-cart request to Burp Intruder and mark the quantity value.
- Use null payloads and set maximum concurrent requests to one.
- Repeat requests until the integer overflow makes the cart total affordable, then complete checkout.

## 4. Exploit

Install the dependencies, then run the script with the lab URL as an argument. The script automates the core requests for this lab:

```bash
python3 exploit.py https://YOUR-LAB-ID.web-security-academy.net
```

If you use Burp Suite, adjust the proxy settings in the file when needed. The script was not executed and no lab requests were sent during documentation.
