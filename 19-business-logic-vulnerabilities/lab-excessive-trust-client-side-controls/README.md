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

شغّل الملف بعد تثبيت الاعتماديات، ثم مرّر رابط المختبر كوسيط. يسجّل السكربت الدخول، ويعدّل السعر المرسل للسترة، ثم يحاول إتمام الشراء:

```bash
python3 exploit.py https://YOUR-LAB-ID.web-security-academy.net
```

إذا كنت تستخدم Burp Suite، عدّل إعدادات الـ proxy داخل الملف عند الحاجة. السكربت لم يتم تشغيله أو إرسال طلبات من خلاله أثناء التوثيق.
