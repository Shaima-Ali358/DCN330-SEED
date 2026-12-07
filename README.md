winlog.channel: "Security" and winlog.event_id: 4720



IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicsfolder.ps1' -UseBasicParsing)

Install-AtomicsFolder -noPayloads -Force

(Get-ChildItem "C:\AtomicRedTeam\atomics" -Directory).Count

(Get-ChildItem "C:\AtomicRedTeam\atomics" -Recurse -Filter *.yaml).Count

Get-Command Invoke-AtomicTest

Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4720} -MaxEvents 5 | Format-List TimeCreated,Id,Message
winlog.channel: "Security" and winlog.event_id: 4720

Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4720} -MaxEvents 5 | Format-List TimeCreated,Id,Message

(Get-ChildItem "C:\AtomicRedTeam\atomics" -Directory).Count

(Get-ChildItem "C:\AtomicRedTeam\atomics" -Directory).Count

https://github.com/redcanaryco/atomic-red-team?utm_source=chatgpt.com

https://github.com/redcanaryco/atomic-red-team

```
Set-MpPreference -DisableRealtimeMonitoring $true

Set-MpPreference -DisableBehaviorMonitoring $true
Set-MpPreference -DisableIOAVProtection $true
Set-MpPreference -DisableScriptScanning $true

Set-MpPreference -DisableRealtimeMonitoring $false
\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\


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

|||||||||

Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4720} -MaxEvents 5 | Format-List TimeCreated, Id, Message

event.code: "4625"

event.code: ("4624" or "4625") and winlog.event_data.TargetUserName: "LabAttack"

\\\\\\\\\\\\\\\\\\\\\\\\\\

auditpol /get /subcategory:"Logon"
auditpol /get /subcategory:"User Account Management"
auditpol /get /subcategory:"Security Group Management"

Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4720,4625} -MaxEvents 10 | Format-List TimeCreated, Id, Message

runas /user:SPR320\LabAttack cmd.exe

Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} -MaxEvents 3 | Format-List TimeCreated, Id, Message

winlog.event_id: 4625

winlog.event_id: 4720

Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} -MaxEvents 3 | Format-List TimeCreated, Id, Message

Get-ADUser -Identity LabAttack -Properties Enabled,PasswordLastSet | Select-Object Name,Enabled,PasswordLastSet



Get-ADUser -Identity LabAttack -Properties WhenCreated | Select-Object Name,WhenCreated
```

تمام، إضافة المستخدم للمجموعة نجحت، وElastic سجل العملية فعلاً بـ **Event ID 4728**.

## **الصور اللي نعتمدها**

| الصورة  | العنوان                                                        |
| ------- | -------------------------------------------------------------- |
| الأولى  | Adding a Test User to a Security Group                         |
| الثانية | Active Directory Group Membership Modification – Event ID 4728 |
| الثالثة | Windows Authentication Events in Kibana                        |

احتفظي بالثلاث، لكن الصورة الثالثة ما تثبت تسجيل الدخول الفاشل إلى الآن، والثانية ما يظهر فيها Event ID 4720 الخاص بإنشاء المستخدم.

## **الخطوات التالية — دفعة واحدة**

### **1. التحقق من إنشاء المستخدم**

في Discover غيري الوقت إلى **Last 24 hours** وحطي:

```
event.code: "4720"
```

### **2. التحقق من تسجيل الدخول الفاشل**

```
event.code: "4625"
```

### **3. التحقق من تسجيل دخول المستخدم التجريبي**

```
event.code: ("4624" or "4625") and winlog.event_data.TargetUserName: "LabAttack"
```

إذا ما ظهرت نتائج، جربي تسجيل الدخول بالحساب التجريبي من جهاز Windows داخل اللاب، مرة بكلمة مرور خاطئة ومرة بالصحيحة.

📸 **خذي صورة عند ظهور 4624 و4625 للمستخدم التجريبي.**

### **4. تجهيز Detection Rule**

من القائمة اليسار:

- اضغطي **Rules**.
- اختاري **Detection rules** إذا ظهر الخيار.
- اضغطي **Create new rule**.
- اختاري **Threshold**.

ما يحتاج تصورين صفحات الإعدادات الآن، بنصور القاعدة بعد اكتمالها.

**باقي علينا:** التحقق من إنشاء الحساب والمصادقة، مكتبة Atomic الكاملة، AD User Enumeration، Detection Rule، اختبار التنبيهات، Investigation Guide، Dashboard والـ Logstash. ما حذفت أي قسم من القائمة المتبقية.



الحين بنسوي دفعة كبيرة من الخطوات، تشمل استكمال اختبارات Active Directory وإنشاء Detection Rule والـ Investigation Guide والـ Dashboard. ما يحتاج ترسلين لي صورة بعد كل خطوة.

## **1. استكمال AD User Enumeration**

في PowerShell داخل DC01 نفذي:

```
Get-ADUser -Filter * | Select-Object -First 10 Name, Enabled
```

```
Get-ADGroupMember -Identity "Lab4TestUser"
```

ثم في Discover حطي:

```
data_stream.dataset: "windows.sysmon_operational" and winlog.event_id: 1 and process.name: "powershell.exe"
```

خلي الوقت **Last 1 hour**.

📸 خذي صورة لنتائج PowerShell.

**العنوان:** `Active Directory User and Group Enumeration`

## **2. إنشاء Detection Rule**

من Kibana روحي إلى:

**Security → Rules → Detection rules → Create new rule**

اختاري **Threshold**.

حطي الـ KQL التالي:

```
event.code: "4625" and winlog.event_data.LogonType: ("2" or "3" or "10")
```

وعبي الإعدادات:

| Setting              | Value                                               |
| -------------------- | --------------------------------------------------- |
| Group by             | `source.ip`                                         |
| Threshold            | 10                                                  |
| Rule name            | Windows Brute-Force Authentication Attempt Detected |
| Severity             | High                                                |
| Risk score           | 75                                                  |
| Runs every           | 1 minute                                            |
| Additional look-back | 30 seconds                                          |

في Description حطي:

```
Detects multiple failed Windows authentication attempts from the same source IP within a short period of time.
```

## **3. إضافة Investigation Guide**

في إعدادات القاعدة، ابحثي عن Investigation guide وحطي:

```
### Triage Checklist

1. Check the source IP address.
2. Identify the targeted user accounts.
3. Check if a successful login happened after the failed attempts.
4. Review the logon type.
5. Investigate the related Windows security events.
```

بعدها اضغطي **Create and enable rule**.

📸 خذي صورة بعد إنشاء القاعدة وتفعيلها.

**العنوان:** `Windows Authentication Threshold Detection Rule`

## **4. التحقق من Security Alerts**

روحي إلى **Security → Alerts**.

خلي الوقت Last 24 hours، وتأكدي أن القاعدة مفعلة وتعمل بدون أخطاء من صفحة Rules.

إذا ما ظهر Alert، نحتاج نختبر القاعدة باستخدام أحداث مصادقة تجريبية من جهاز منفصل داخل اللاب. هنا ممكن نستخدم Kali، لكن لا تشغلين اختبارات عشوائية قبل تجهيز البيئة.

📸 خذي صورة فقط إذا ظهر التنبيه الخاص بقاعدتنا.

**العنوان:** `Windows Authentication Security Alert`

## **5. إنشاء Dashboard**

من القائمة اليسار اضغطي:

**Dashboards → Create dashboard → Create visualization**

اختاري Lens إذا طلب منك، واستخدمي Data view باسم `Security solution default` للسجلات.

### **Visualization 1 – Active Security Alerts**

| Setting    | Value            |
| ---------- | ---------------- |
| Chart type | Metric           |
| Metric     | Count of records |

الفلتر:

```
kibana.alert.workflow_status: "open"
```

استخدمي Data view يتضمن بيانات Security Alerts.

### **Visualization 2 – Authentication Failures by Reason**

| Setting    | Value                         |
| ---------- | ----------------------------- |
| Chart type | Donut                         |
| Slice by   | `winlog.event_data.SubStatus` |
| Metric     | Count of records              |

الفلتر:

```
event.code: "4625"
```

### **Visualization 3 – Top Targeted Usernames**

| Setting    | Value                              |
| ---------- | ---------------------------------- |
| Chart type | Horizontal bar                     |
| Category   | `winlog.event_data.TargetUserName` |
| Metric     | Count of records                   |

الفلتر:

```
event.code: ("4625" or "4740")
```

### **Visualization 4 – AD Event Trends Over Time**

| Setting         | Value            |
| --------------- | ---------------- |
| Chart type      | Line             |
| Horizontal axis | `@timestamp`     |
| Vertical axis   | Count of records |
| Breakdown       | `event.code`     |

الفلتر:

```
event.code: ("4624" or "4625" or "4720" or "4728" or "4732" or "4740")
```

### **Visualization 5 – Critical AD Modifications**

| Setting    | Value                               |
| ---------- | ----------------------------------- |
| Chart type | Table                               |
| Rows       | `@timestamp`                        |
| Rows       | `event.code`                        |
| Rows       | `winlog.event_data.SubjectUserName` |
| Rows       | `winlog.event_data.TargetUserName`  |
| Metric     | Count of records                    |

الفلتر:

```
event.code: ("4720" or "4722" or "4724" or "4728" or "4732" or "4738")
```

## **6. حفظ وترتيب الـ Dashboard**

رتبي الخمس Visualizations بهذا الشكل:

**Active Directory Security Monitoring Dashboard**

Active Security Alerts

# **—**

Authentication Failures by Reason

Top Targeted Usernames

AD Event Trends Over Time

Critical AD Modifications

| Timestamp | Event ID | Subject | Target |
| --------- | -------- | ------- | ------ |
| —         | —        | —       | —      |
| —         | —        | —       | —      |

شكل توضيحي للترتيب فقط، وليس نتائج فعلية.

احفظيه باسم:

`Active Directory Security Monitoring Dashboard`

خلي الوقت **Last 24 hours** عشان تظهر الأحداث السابقة، وفعلي **Auto-refresh كل 30 seconds**.

📸 خذي صورة واحدة للـ Dashboard كامل.

## **وش باقي بعد هذه الدفعة؟**

| القسم                             | الحالة         |
| --------------------------------- | -------------- |
| Elastic وSysmon                   | مكتمل          |
| Windows Security Logs             | مكتمل          |
| Atomic T1016                      | مكتمل          |
| AD Group Modification             | مكتمل          |
| AD Account Creation وFailed Login | يحتاج تحقق     |
| AD Enumeration                    | الدفعة الحالية |
| Detection Rule                    | الدفعة الحالية |
| Investigation Guide               | الدفعة الحالية |
| Security Alert Testing            | يحتاج اختبار   |
| Dashboard                         | الدفعة الحالية |
| مكتبة Atomic الكاملة              | متبقي          |
| Logstash Pipeline                 | متبقي          |
| التقرير النهائي                   | متبقي          |

اخترت Last 24 hours للـ Dashboard حتى ما تختفي الأحداث اللي سويناها قبل ساعة. كذلك إذا بعض الرسومات طلعت No data، لا تعتبرينها مكتملة قبل التحقق من السجلات.

نفذي هذه الدفعة كلها، وإذا واجهتي مشكلة في خطوة، كملي الخطوات المستقلة عنها عشان ما نضيع وقت





\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\


2. About rule


Name Multiple Failed Login Attempts


Description	Detects multiple failed login attempts for the same user.

Severity	Medium

Risk score	47

Tags	SPR320, Lab4, Authentication

اضغطي Continue.
3. Schedule rule
الإعداد	القيمة
Runs every	1 minute
Additional look-back time	5 minutes
