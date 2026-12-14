ممتاز، ضبط التثبيت والربط بنجاح! واضح من الصورة الثانية:

- ✓ Elastic Agent successfully installed.
- ✓ Successfully enrolled the Elastic Agent.
- ✓ Hostname: CLIENT01.
- ✓ Elastic Agent: Running.
- ✓ Sysmon: Running.

📸 **احتفظي بالصورة الثانية للتقرير.** الأولى ما نحتاجها لأنها تحتوي على الـ Enrollment Token.

**عنوان الصورة الثانية:**\
Elastic Agent Installation and Service Verification on CLIENT01

## **الحين نكمل على Ubuntu**

### **Step 1 – Fleet**

روحي إلى Elastic → Fleet → Agents.

تأكدي من ظهور DC01 وCLIENT01 وحالتهم Healthy.

📸 خذي Screenshot للجهازين إذا ظهروا بحالة Healthy.

### **Step 2 – CLIENT01 Logs**

روحي إلى Discover، واختاري Data view: `logs-*`، وخلي الوقت Last 15 minutes.

نفذي الاستعلامات التالية، كل واحد لحاله.

**Query 1 – جميع سجلات CLIENT01**

```
host.name : "client01"
```

**Query 2 – Sysmon Logs**

```
host.name : "client01" and winlog.channel : "Microsoft-Windows-Sysmon/Operational"
```

**Query 3 – Windows Security Logs**

```
host.name : "client01" and winlog.channel : "Security"
```

**Query 4 – Process Creation Events**

```
host.name : "client01" and winlog.channel : "Microsoft-Windows-Sysmon/Operational" and event.code : "1"
```

📸 صوري نتائج الاستعلامات الأربعة إذا ظهرت، لأنها تثبت أنواع السجلات اللي نقدر نراقبها من CLIENT01.

## **وين وصلنا حالياً؟**

Active Directory Environment

BloodHound Setup

Elastic Security Setup

VECTR Environment

VECTR Assessment and Campaign

VECTR – Four Test Cases Created

DC01 Monitoring

CLIENT01 Elastic Agent Installation

**CLIENT01 Log Collection Verification**

Remaining Security Testing

Threat Hunting and Detection Analysis

VECTR Final Outcomes

Assignment 3 Report

الحين ما تحتاجين تغيرين أي شيء في Windows. باقي نتأكد أن السجلات توصل فعلياً إلى Elastic، لأن نجاح التثبيت لحاله ما يثبت وصولها.

وبرضو ألغِي الـ Enrollment Token المكشوف من Fleet بعد التأكد من نجاح الربط. ما يحتاج تعيدين تثبيت الـ Agent بسبب إلغاء التوكن.
