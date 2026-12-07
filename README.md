https://github.com/redcanaryco/atomic-red-team

```
Get-Service Sysmon*
Get-Service Elastic*
Get-Command Invoke-AtomicTest
Get-ExecutionPolicy -List


Get-WinEvent -LogName Security -MaxEvents 5 |
Select-Object TimeCreated, Id, ProviderName

Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5 |
Select-Object TimeCreated, Id, ProviderName



winlog.channel: "Security"

Get-Date
powershell.exe -NoProfile -Command "Get-Process"
whoami
hostname


Test-NetConnection www.microsoft.com -Port 443

data_stream.dataset: "windows.sysmon_operational" and winlog.event_id: 1

data_stream.dataset: "windows.sysmon_operational" and winlog.event_id: 3



```
تمام، كل النتائج اللي أرسلتيها ناجحة. ما عندنا مشكلة في جمع السجلات.

## **الصور اللي نعتمدها للتقرير**

| الصورة  | نعتمدها؟ | العنوان                                          |
| ------- | -------- | ------------------------------------------------ |
| الأولى  | ✅ رقم 14 | Windows Security Event Logs in Kibana            |
| الثانية | ❌ مكررة  | عندنا إثبات Process Creation سابقاً              |
| الثالثة | ✅ رقم 15 | Sysmon Network Connection Events                 |
| الرابعة | ✅ رقم 16 | Verification of Windows Security and Sysmon Logs |
| الخامسة | ✅ رقم 17 | Successful Network Connection Test               |

ظهر عندك **1,097 Windows Security Events** و**109 Network Connection Events**، والاتصال على Port 443 نجح.

## **الدفعة التالية: Active Directory Security Events**

### **1. التحقق من أحداث المصادقة**

في Discover حطي الفلتر:

```
winlog.channel: "Security" and event.code: ("4624" or "4625")
```

خلي الوقت **Last 24 hours**.

### **2. إنشاء حساب تجريبي ومجموعة**

افتحي PowerShell واكتبي:

```
dsa.msc
```

راح يفتح Active Directory Users and Computers.

- افتحي الدومين `spr320.test` ثم Users.
- أنشئي User باسم `Lab4TestUser`.
- أنشئي Group باسم `Lab4TestGroup`، من نوع Security وGlobal.
- أضيفي المستخدم التجريبي إلى المجموعة التجريبية فقط.

📸 **الصورة رقم 18:** بعد ظهور المستخدم والمجموعة.

العنوان: `Active Directory Test User and Group Creation`

### **3. اختبار تسجيل الدخول**

باستخدام الحساب التجريبي، جربي تسجيل الدخول بكلمة مرور خاطئة مرة واحدة، ثم بكلمة المرور الصحيحة، إذا كانت صلاحيات تسجيل الدخول تسمح بذلك. لا تغيرين صلاحيات الدومين عشان الاختبار.

ارجعي إلى Discover واستخدمي:

```
event.code: ("4624" or "4625")
```

📸 **الصورة رقم 19:** عند ظهور أحداث تسجيل الدخول الناجح والفاشل الخاصة بالاختبار.

العنوان: `Successful and Failed Authentication Events`

### **4. التحقق من إنشاء الحساب وتعديل المجموعة**

في Discover حطي:

```
event.code: ("4720" or "4728" or "4732")
```

📸 **الصورة رقم 20:** عند ظهور أحداث إنشاء الحساب وإضافة العضو.

العنوان: `Active Directory Account and Group Modification Events`

## **باقي علينا بعد هذه الدفعة**

- استكمال مكتبة Atomic Red Team
- AD User Enumeration
- Detection Rules
- Security Alert Validation
- Investigation Guide
- Dashboard بجميع الـ 5 Visualizations
- Dashboard Auto-refresh
- Logstash Pipeline
- التقرير النهائي

**خلي الإنترنت شغال حالياً.** اخترت مجموعة تجريبية بدلاً من Domain Admins لتجنب تغيير الصلاحيات الحساسة. وما راح نعتبر أي قسم مكتمل قبل التحقق من نتائجه.
