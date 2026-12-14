يلا نكمل، وبنعطيك مجموعة خطوات مع بعض عشان نخلص أسرع.

## **1. التحقق النهائي من Elastic Fleet**

على **Ubuntu**، افتحي Elastic:

1. روحي إلى **Fleet → Agents**.
2. تأكدي أن الجهازين موجودين:
   - `DC01`
   - `CLIENT01`
3. تأكدي أن حالتهم **Healthy** وأنهم مرتبطين بالـ Agent Policy المناسبة.

📸 **Screenshot مهمة للتقرير:** صوري الجهازين مع حالتهم في نفس الصفحة.

**عنوان الصورة:**\
Elastic Agent Enrollment and Health Status on DC01 and CLIENT01

## **2. مراجعة أدلة الاختبارات في Elastic**

روحي إلى **Discover** وخلي الـ Data View على `logs-*` والوقت على `Last 7 days`.

نفذي الاستعلامات التالية واحد واحد في خانة البحث.

**Query 1 – Failed Login Attempts**

```
host.name : "dc01" and event.code : "4625"
```

**Query 2 – Kerberos Service Ticket Events**

```
host.name : "dc01" and event.code : "4769"
```

**Query 3 – Directory Service Access Events**

```
host.name : "dc01" and event.code : "4662"
```

**Query 4 – Process Creation Events on CLIENT01**

```
host.name : "client01" and event.code : "1" and winlog.channel : "Microsoft-Windows-Sysmon/Operational"
```

📸 صوري نتيجة كل استعلام، حتى لو طلع No results.

## **3. وضعنا الحالي في VECTR**

**System Network Configuration Discovery**

T1016 — Logged / Complete

**Password Spraying**

تم إنشاء Test Case — باقي التحقق من النتيجة

**Kerberoasting**

تم إنشاء Test Case — باقي التحقق من النتيجة

**DCSync**

تم إنشاء Test Case — باقي التحقق من النتيجة

لا تغيرين نتائج VECTR الحين، لأن وجود سجلات Kerberos أو محاولات تسجيل دخول فاشلة لحاله ما يثبت حدوث الهجوم المحدد.

**أرسلي لي صورة Fleet ونتائج الاستعلامات الأربعة دفعة وحدة**، وبعدها نحدد وش الأدلة اللي نقدر نعتمد عليها ووش باقي فعلياً، بدون ما نعيد تثبيت أي شيء أو نكرر الشغل اللي خلصناه.
