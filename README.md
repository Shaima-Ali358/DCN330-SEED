تمام، الحين شفت كل الخانات. بعطيك إعدادات الاختبارات الأربعة دفعة واحدة، عشان ما نرجع لكل خانة لحالها. ما تحتاجين تعبين كل شيء، خصوصاً الخانات الاختيارية اللي ما نحتاجها 
لتوثيق النتائج.


Monitor Windows process creation logs and review related activities in Elastic Security.

Apply least privilege and monitor unusual system discovery activities.

## **1. Basic Information**

استخدمي المعلومات التالية لكل Test Case منفصل.

**Test Case 1**

Name

System Network Configuration Discovery

Description

This test was performed to identify network configuration information and verify that the related process activities were recorded in Elastic Security.

Copy description

**Test Case 2**

Name

Kerberoasting

Description

This test was used to evaluate the visibility of suspicious Kerberos-related activities. The attempt could not be completed because the required PowerShell command was not recognized.

Copy description

**Test Case 3**

Name

Password Spraying

Description

This test was intended to evaluate the detection of suspicious authentication activities. The attempt could not be completed because a required file was missing.

Copy description

**Test Case 4**

Name

DCSync

Description

This test was used to evaluate security monitoring related to Active Directory replication activities. The attempt returned an access denied error, and no matching events were found in the Elastic Security query.

Copy description

بالنسبة لباقي خانات Basic Information، خليها نفسها في الأربعة:

| Field         | Value                  |
| ------------- | ---------------------- |
| Organizations | Security Risk Advisors |
| References    | اختياري                |
| Tags          | بدون تحديد             |
| Icon          | Default                |

## **2. Classification**

لكل اختبار اختاري التصنيف المناسب:

| Technique                              | MITRE ID  | Phase             |
| -------------------------------------- | --------- | ----------------- |
| System Network Configuration Discovery | T1016     | Discovery         |
| Kerberoasting                          | T1558.003 | Credential Access |
| Password Spraying                      | T1110.003 | Credential Access |
| DCSync                                 | T1003.006 | Credential Access |

خلي CAPEC ID وTemplate فاضية.

## **3. Red Team & Automation**

بما إننا نسجل اختبارات سبق حاولتي تنفيذها، مو قاعدين نجهز اختبارات آلية جديدة، خلي الخانات كالتالي:

| Field             | المطلوب       |
| ----------------- | ------------- |
| Operator Guidance | اتركيه فاضي   |
| Test Assets       | اختياري       |
| Attack Tools      | اختياري       |
| Automation        | لا تغيرين شيء |

## **4. Execution Context**

| Field               | المطلوب                                |
| ------------------- | -------------------------------------- |
| User Context        | الحساب المستخدم فعلياً، إذا تأكدتي منه |
| Privileges Required | اتركيه فاضي حالياً                     |
| Internal / External | Internal                               |
| Stealth             | فاضي                                   |
| Attack Vector       | فاضي                                   |
| Attack Complexity   | فاضي                                   |

ما نبي نخمن معلومات عن الصلاحيات أو الحسابات المستخدمة.

## **5. Blue Team**

في خانة **Defenses** اختاري الأدوات اللي جهزناها:

- Elastic Security - SIEM
- Sysmon

وبالنسبة لخانات Detection Guidance وPrevention Guidance، استخدمي النصوص التالية:

**Test Case 1 – Network Discovery**

Detection Guidance

Monitor Windows process creation logs and review related activities in Elastic Security.

CopyPrevention Guidance

Apply least privilege and monitor unusual system discovery activities.

Copy

**Test Case 2 – Kerberoasting**

Detection Guidance

Monitor Kerberos authentication logs and investigate unusual service ticket activity.

CopyPrevention Guidance

Use strong service account passwords and managed service accounts where possible.

Copy

**Test Case 3 – Password Spraying**

Detection Guidance

Monitor failed authentication attempts and unusual login patterns across multiple accounts.

CopyPrevention Guidance

Enforce strong password policies and appropriate account lockout policies.

Copy

**Test Case 4 – DCSync**

Detection Guidance

Monitor Active Directory replication activities and investigate unauthorized replication requests.

CopyPrevention Guidance

Restrict directory replication permissions and regularly review privileged accounts.

Copy

## **6. الحفظ والسكرين شوت**

اضغطي **Save** بعد كل Test Case، وكرري نفس العملية للأربعة.




The System Network Configuration Discovery test was successfully performed using Atomic Red Team. The related process creation events were recorded by Sysmon and were visible in Elastic Security.
بعدها باقي لنا تسجيل الـ Status والـ Outcome الفعلي لكل اختبار، ثم استخراج النتائج النهائية من Reporting.

**انتبهي:** نصوص Detection وPrevention Guidance هي توصيات دفاعية، وليست إثباتاً أن الاكتشاف أو المنع حصل فعلياً. كذلك اختبار T1016 نتيجته المؤكدة من Lab 4، فلا نسجله على أنه تنفيذ جديد في Assignment 3 إلا إذا كنتِ أعدتيه بالفعل.
