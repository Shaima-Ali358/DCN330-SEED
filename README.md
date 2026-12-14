تمام، الحين نترك VECTR مفتوح وننتقل إلى **Elastic Security**. ما يحتاج نضيف إعدادات ثانية في VECTR حالياً.

بنعمل مجموعة خطوات مع بعض عشان ما نضيع وقت.

## **Step 1 – التأكد من جاهزية الأجهزة**

خلي الأجهزة التالية شغالة:

- **DC01 – Windows Server:** الـ Active Directory.
- **CLIENT01 – Windows 11:** جهاز الاختبارات.
- **Ubuntu:** عليه VECTR والمتصفح اللي نستخدم فيه Elastic.

في DC01 افتحي PowerShell كـ Administrator ونفذي:

```
Get-Service *elastic*, *sysmon*
```

المفروض نشوف Elastic Agent وSysmon بحالة `Running`.

## **Step 2 – التأكد من وصول الـ Logs**

ارجعي إلى Ubuntu وافتحي تبويب **Discover - Elastic** الموجود جنب VECTR.

1. اختاري Data View الخاص بالـ logs، مثل `logs-*`.
2. غيري الفترة الزمنية إلى `Last 24 hours`.
3. امسحي أي استعلام سابق.
4. في خانة KQL اكتبي:

```
host.name : "DC01"
```

5\. اضغطي Refresh.

إذا ما ظهرت نتائج، امسحي الاستعلام وجربي بدون فلتر، لأن اسم الجهاز المسجل في Elastic ممكن يكون مختلف.

## **Step 3 – التأكد من Windows Security Logs**

في نفس صفحة Discover جربي:

```
winlog.channel : "Security"
```

المفروض تظهر أحداث Windows Security إذا كان جمع السجلات شغال.

بعدها جربي:

```
winlog.channel : "Microsoft-Windows-Sysmon/Operational"
```

هذا للتأكد من وصول أحداث Sysmon أيضاً.

## **📸 متى تصورين؟**

| الخطوة                                | Screenshot              |
| ------------------------------------- | ----------------------- |
| التحقق من الخدمات في PowerShell       | مو ضروري إذا كلها شغالة |
| ظهور Windows Security Logs في Elastic | مهم                     |
| ظهور Sysmon Logs في Elastic           | مهم                     |
| إعدادات VECTR السابقة                 | صورناها خلاص            |

## **Step 4 – مراجعة أدلة الاختبارات**

بعد التأكد من وصول السجلات، بنراجع الأدلة المتعلقة بكل Test Case ونوثق النتائج الفعلية في VECTR.

خلي الاختبارات الثلاثة المتبقية على `TBD` و`Test Case Complete` مقفل إلى أن نتحقق من نتائجها.

**نفذي الخطوات 1 إلى 3 كلها وأرسلي لي النتائج مع بعض.** ما تأكدنا للحين إن Elastic يستقبل سجلات حديثة، وعشان كذا اخترت نتحقق من جاهزية الـ Detection أولاً قبل ما نكمل بقية الشغل.
