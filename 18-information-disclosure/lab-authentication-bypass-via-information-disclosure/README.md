# Authentication bypass via information disclosure

## 1. Lab overview

The administration interface trusts a custom HTTP header used by the front-end, and the header name is disclosed by the TRACE method.

## 2. Objective

Obtain the custom header name, use it to bypass authentication, and delete Carlos’s account.

## 3. Walkthrough

The lab description and login credentials.

![Walkthrough screenshot 1](img/1.png)

A TRACE request discloses the `X-Custom-IP-Authorization` header.

![Walkthrough screenshot 2](img/2.png)

Adding the header with `127.0.0.1` grants access to `/admin`.

![Walkthrough screenshot 3](img/3.png)

The same header allows deleting Carlos from the admin interface.

![Walkthrough screenshot 4](img/4.png)

Key procedure:

- Log in with `wiener:peter` and send a TRACE request.
- Record the disclosed `X-Custom-IP-Authorization` header name.
- Request `/admin` with the header set to `127.0.0.1`.
- Request `/admin/delete?username=carlos` with the same header.

## 4. Exploit

شغّل الملف بعد تثبيت الاعتماديات، ثم مرّر رابط المختبر كوسيط. يستعمل السكربت العنوان لإرسال طلب الحذف مع ترويسة تجاوز المصادقة:

```bash
python3 exploit.py https://YOUR-LAB-ID.web-security-academy.net
```

إذا كنت تستخدم Burp Suite، عدّل إعدادات الـ proxy داخل الملف عند الحاجة. السكربت لم يتم تشغيله أو إرسال طلبات من خلاله أثناء التوثيق.
