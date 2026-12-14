ممتاز، كذا تأكدنا إن **Elastic يستقبل الـ Logs من DC01**، وحتى آخر الأحداث ظاهرة اليوم الساعة 02:36.

- عدد السجلات: **151,636** خلال آخر 7 أيام.
- اسم الجهاز المسجل: `dc01`.
- Network Connection Events ظاهرة.
- DNS Query Events ظاهرة.

📸 **احتفظي بهذه الصورة للتقرير.**

**Screenshot title:** Verifying DC01 Log Collection in Elastic Security

## **الحين نكمل التحقق من الـ Logs**

خليك بنفس الصفحة ونفس الـ Data View ونفس الفترة الزمنية.

**1. Windows Security Logs**

امسحي الاستعلام الحالي وحطي:

```
host.name : "dc01" and winlog.channel : "Security"
```

اضغطي Refresh وصوري النتيجة.

**2. Sysmon Logs**

```
host.name : "dc01" and winlog.channel : "Microsoft-Windows-Sysmon/Operational"
```

اضغطي Refresh وصوري النتيجة.

**3. التأكد من وصول سجلات CLIENT01**

```
host.name : "client01"
```

إذا ما ظهرت نتائج، لا تغيرين أي إعدادات حالياً.

**4. التحقق من سجلات المصادقة**

```
host.name : "dc01" and event.code : ("4624" or "4625")
```

هذه الأحداث تمثل محاولات تسجيل الدخول الناجحة والفاشلة.

**5. التحقق من سجلات Kerberos**

```
host.name : "dc01" and event.code : ("4768" or "4769" or "4771")
```

هذه للتحقق من توفر سجلات مصادقة Kerberos، ووجودها لحاله ما يعتبر دليل على حدوث هجوم.

نفذي الخمس خطوات وأرسلي الصور كلها مع بعض. ما نحتاج نرجع لـ VECTR الآن، لأننا للحين نتحقق من توفر الأدلة قبل تسجيل نتائج الاختبارات المتبقية.
