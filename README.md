تمام، ملف الإعدادات عندك سليم. باقي نغير المفاتيح وكلمات المرور الافتراضية قبل تشغيل VECTR.


```
SPR320 - AD Lab


Active Directory lab environment used for Assignment 3 to document security testing and detection results using Atomic Red Team, BloodHound, and Elastic.
```

https://sravectr.internal:8081

Elastic Security - SIEM

Used to collect and analyze Windows security logs and Sysmon events to identify suspicious activities in the SPR320 Active Directory lab.


## **الخطوة 4: تعديل ملف&#x20;**`.env`

أنتِ الحين داخل Nano. هذه الإعدادات اللي بنخليها زي ما هي:

| الإعداد                   | القيمة              |
| ------------------------- | ------------------- |
| VECTR_HOSTNAME            | `sravectr.internal` |
| VECTR_PORT                | `8081`              |
| VECTR_CERTPROFILE         | `internal`          |
| VECTR_CONTAINER_LOG_LEVEL | `WARN`              |
| VECTR_DATA_DIR            | `/var/data/`        |
| POSTGRES_USER             | `vectr`             |
| POSTGRES_DB               | `vectr`             |

منفذ 8081 مناسب لأنه مختلف عن منفذ BloodHound اللي هو 8080.

### **1. تغيير المفاتيح وكلمات المرور**

عشان ما تتعبين في تعديل كل سطر يدويًا، اطلعي من Nano بالضغط على `Ctrl + X`، ثم نفذي:

```
chmod 600 .env

for key in VECTR_DATA_KEY JWS_KEY JWE_KEY REDIS_PASSWORD POSTGRES_PASSWORD; do
  sed -i "s/^${key}=.*/${key}=$(openssl rand -hex 32)/" .env
done
```

هذا يولد قيمة عشوائية مختلفة لكل مفتاح وكلمة مرور.

### **2. تغيير اسم المشروع**

```
sed -i 's/^COMPOSE_PROJECT_NAME=.*/COMPOSE_PROJECT_NAME=vectr/' .env
```

عشان تظهر حاويات VECTR باسم واضح ومختلف عن بقية الحاويات.

### **3. إعداد اسم الموقع محليًا**

```
echo "127.0.0.1 sravectr.internal" | sudo tee -a /etc/hosts
```

### **4. تشغيل VECTR**

نفذي:

```
sudo docker compose config --quiet
```

إذا ما ظهر أي خطأ، نفذي:

```
sudo docker compose up -d
```

انتظري لين يخلص تحميل الـ Images وتشغيل الحاويات. ممكن يأخذ عدة دقائق.

بعدها نفذي:

```
sudo docker compose ps
```

```
df -h /
```

📸 **هنا أول سكرين شوت مهمة للتقرير:** إذا اشتغلت الحاويات بنجاح، احفظي صورة نتائج `docker compose ps`.

عنوان الصورة:

**VECTR Deployment Using Docker Compose**

أرسلي لي النتيجة، وبعدها نفتح واجهة VECTR ونسوي الـ Assessment الخاص بالأسايمنت.

**ملاحظة:** اخترت نخلي المنفذ الافتراضي 8081 ونشغل VECTR محليًا على Ubuntu. المساحة المتوفرة لا تزال أقل من المتطلبات الرسمية، لذلك بنراقبها أثناء التثبيت. ولا تحتاجين تشغلين BloodHound أو Elastic المحلي الآن.
