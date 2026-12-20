# Server-side template injection with information disclosure via user-supplied objects

## 1. Lab overview

يسمح محرر وصف المنتج بتقييم تعبيرات Django. يكشف وسم `debug` الكائنات المتاحة، ومنها `settings` التي تحتوي على المفتاح السري.

## 2. Objective

استخراج قيمة Django `SECRET_KEY` وإرسالها إلى نموذج الحل.

## 3. Walkthrough

احفظ fuzz string غير صالح مثل `${{<%[%'"}}%\`؛ رسالة الخطأ تلمّح إلى Django.

![تحديد Django](img/1.png)

ضع `{% debug %}` في القالب واحفظه لعرض الكائنات والخصائص المتاحة.

![كشف الكائنات](img/2.png)

استبدل وسم debug بالتعبير `{{settings.SECRET_KEY}}`، ثم أرسل القيمة إلى Submit solution.

![استخراج المفتاح](img/3.png)

Use the following lab-specific payload in the indicated parameter or template:

```text
{{settings.SECRET_KEY}}
```

## 4. Python script

`exploit.py` submits the lab-specific payload. It was not executed during repository maintenance.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net --template-path https://YOUR-LAB-ID.web-security-academy.net/YOUR_TEMPLATE_ENDPOINT
```
