تمام، كذا أضفنا **Elastic Security - SIEM** بنجاح، والـ Defense Layer صار SIEM والأداة مفعّلة.

اسم المنتج ما زال `Elastic Security for endpoint`، لكنه مو مطابق تمامًا لاستخدامنا. نخليه مؤقتًا ونكمل، وما راح نعتبره دليل على استخدام EDR.

### **الخطوة الثانية: إضافة Sysmon**

اضغطي **Create New Defense Tool** وعبّي الخانات كالتالي:

Defense Tool Product

**Sysmon** أو **Microsoft Sysmon**

Name

Sysmon - Endpoint Monitoring

Description

Used to monitor and record Windows system activities, including process creation and network connections. Sysmon logs are collected and analyzed in Elastic Security.

&#x20;Copy description

Defense Layers

Endpoint Monitoring أو Logging إذا موجود.

بعدها اضغطي **Save**.

### **وين وصلنا؟**

&#x20;VECTR Installation

&#x20;Environment Creation

&#x20;Elastic Security

&#x20;Sysmon — نسويه الحين

&#x20;Microsoft Defender — بعد التحقق

&#x20;Assessment Creation

&#x20;Campaigns & Test Cases

&#x20;Final Reporting

📸 للحين ما يحتاج تصورين. بنصور الأدوات كلها مع بعض بعد ما نخلص إضافتها


```
Get-MpComputerStatus | Select-Object AntivirusEnabled, RealTimeProtectionEnabled
```


أوكي، بعطيك باقي خطوات VECTR دفعة واحدة إلى نهاية الجزء المطلوب، بدل ما نوقف عند كل خانة.
1. إنهاء إعداد Defense Tools
إذا تأكدتي أن Microsoft Defender مفعّل، أضيفيه بالإعدادات اللي أعطيتك. بعدها خلاص ما نحتاج نضيف أدوات دفاع ثانية.

📸 Screenshot 1: Configured Defense Tools in VECTR.
2. إنشاء Assessment
- من القائمة العلوية اضغطي Testing → Assessments.
- اضغطي customize أو خيار إنشاء Assessment جديد.
- عبّي المعلومات التالية إذا ظهرت لك الخانات:
NameSPR320 Assignment 3 - Active Directory Security Assessment


DescriptionThis assessment documents the security testing activities performed in my SPR320 Active Directory lab using Atomic Red Team, BloodHound, Sysmon and Elastic Security. The main goal is to evaluate detection capabilities and identify security weaknesses in the environment.
Copy description
احفظي الـ Assessment.

📸 Screenshot 2: Creation of the SPR320 Security Assessment.
3. تنظيم الـ Campaigns
داخل الـ Assessment ابحثي عن خيار Create Campaign أو Add Campaign.

أقترح نقسم شغلك إلى مجموعتين:
Campaign Name	
المحتوى
MITRE ATT&CK Campaign Emulation	
الحملة اللي اشتغلتي عليها سابقًا
Additional Active Directory Security Tests
الاختبارات الإضافية اللي سويتيها للأسايمنت

هذا التقسيم للتنظيم، مو أسماء إلزامية من الدكتور.
4. تسجيل Test Cases والنتائج
داخل كل Campaign سجلي الاختبارات اللي سبق وسويتيها، باستخدام خيار إضافة Test Case.

لكل اختبار سجلي اسمه، MITRE Technique ID، الجهاز المستخدم، النتيجة الفعلية، نتيجة البحث في Elastic، وأي ملاحظات أو أدلة عندك.

من الاختبارات اللي سبق ووريتيني نتائجها:
Test Case	MITRE ID	
النتيجة المعروفة
System Network Configuration Discovery	T1016	
نجح وظهرت سجلات في Elastic في Lab 4
Kerberoasting	T1558.003	Command not recognized

Password Spraying	T1110.003	Missing required file

DCSync	T1003.006	Access denied

لا تسجلين الاختبارات الفاشلة على أنها ناجحة أو أن Defender منعها بدون دليل.

وبالنسبة للـ Detection Results:
الحالة الفعلية	التسجيل المناسب
ظهر دليل على النشاط في Elastic	Logged / Detected بحسب نوع الدليل
ظهر Alert فعلي	Alerted
ثبت أن أداة الحماية منعته	Blocked
الاختبار لم يكتمل	Failed / Incomplete
ما ظهرت نتائج في Elastic	No matching events found

الأسماء الدقيقة للخيارات ممكن تختلف في نسختك.

📸 Screenshot 3: قائمة الـ Campaigns والـ Test Cases.

📸 Screenshot 4: تفاصيل الاختبارات ونتائجها المسجلة.
5. عرض النتائج النهائية
بعد ما تخلصين تسجيل الاختبارات، افتحي Reporting من القائمة العلوية وابحثي عن تقرير الـ Assessment أو ملخص النتائج.

المطلوب إظهار نتائج الاختبارات، والتغطية الدفاعية، والأنشطة التي تم تسجيلها، وأي فجوات في الرصد.

إذا فيه خيار Export للتقرير، احفظيه أيضًا.

📸 Screenshot 5: VECTR Assessment Results and Detection Coverage.










Active Directory Security Testing


This campaign documents the security tests performed in my Active Directory lab and evaluates the detection capabilities of Elastic Security and Sysmon.
