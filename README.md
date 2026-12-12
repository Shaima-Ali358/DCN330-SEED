

### **Step 2: التأكد من الدومين وبيانات BadBlood**

في **DC01** افتحي PowerShell as Administrator ونفذي:

```
hostname
docker --version
docker compose version
docker ps


Import-Module ActiveDirectory
Get-ADDomain | Select-Object DNSRoot,NetBIOSName
```

بعدين نفذي هذي الأوامر مع بعض:

```
(Get-ADUser -Filter *).Count
(Get-ADGroup -Filter *).Count
(Get-ADComputer -Filter *).Count
```

هذي تعطينا عدد المستخدمين والمجموعات وأجهزة الكمبيوتر الموجودة في الدومين.

بعدين افتحي Active Directory Users and Computers باستخدام:

```
dsa.msc
```

تأكدي من وجود المستخدمين والمجموعات اللي أنشأها BadBlood سابقاً.

**Screenshot 1 — مهمة**

**Active Directory Environment Populated with BadBlood**

صوري نافذة Active Directory Users and Computers وهي تعرض الحسابات والمجموعات الموجودة عندك.

إذا BadBlood موجود، ما نعيد تشغيله.

### **Step 3: Basic System Enumeration**

في Windows 11 VM افتحي CMD ونفذي:

```
whoami
hostname
whoami /priv
```

وبعدين:

```
systeminfo
```

```
net users
net localgroup administrators
netstat -ano
```

هذي الأوامر تساعدنا نفهم هوية المستخدم الحالي وصلاحياته ومعلومات النظام والاتصالات الموجودة فيه.

وهذا مرتبط بمفهوم Situational Awareness اللي ذكره الدكتور.

**Screenshot 2 — مهمة للتوثيق**

**Initial System and User Privilege Enumeration**

صوري نتيجة `whoami` و`hostname` و`whoami /priv`.

باقي الأوامر ما يحتاج تصورين كل واحد منها.

## **Part 2 — Installing BloodHound Community Edition**

BloodHound CE يحتاج Docker، وعشان ما نواجه مشاكل بسبب إصدار الويندوز القديم في الـ VM، أفضل نثبت BloodHound على جهازك الأساسي، ونستخدم الـ VM لجمع البيانات فقط.

طريقة توزيع الأدوات المقترحة للاب 5

### **Step 4: تثبيت Docker Desktop**

على جهازك الأساسي افتحي:

[Download Docker Desktop](https://www.docker.com/products/docker-desktop/?utm_source=chatgpt.com)

إذا Docker مثبت عندك من قبل، افتحيه فقط.

المتطلبات الرسمية لـ BloodHound CE هي 8GB RAM و4 processor cores و10GB مساحة تخزين على الأقل.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://bloodhound.specterops.io\&sz=32)

SpecterOps



بعد ما يشتغل Docker، افتحي PowerShell على جهازك الأساسي ونفذي:

```
docker --version
docker compose version
docker ps
```

إذا اشتغلت الأوامر بدون أخطاء، كملي.

ما يحتاج صورة لتثبيت Docker.

### **Step 5: تحميل BloodHound CLI**

إذا جهازك الأساسي Windows بمعالج Intel أو AMD، نفذي الأوامر التالية في PowerShell:

```
mkdir C:\Lab5
cd C:\Lab5
```

حملي BloodHound CLI من المستودع الرسمي:

```
curl.exe -L -o bloodhound-cli.zip https://github.com/SpecterOps/bloodhound-cli/releases/latest/download/bloodhound-cli-windows-amd64.zip
```

فكي الضغط:

```
Expand-Archive .\bloodhound-cli.zip -DestinationPath .\BloodHound
```

```
cd .\BloodHound
dir
```

### **Step 6: تثبيت BloodHound CE**

```
.\bloodhound-cli.exe install
```

انتظري لين يخلص تحميل وتشغيل الـ containers.

المفروض تظهر لك رسالة مثل:

```
BloodHound is ready to go!
```

وبيطلع لك باسورد مؤقت لحساب `admin`. احفظيه عندك.

بعدين نفذي:

```
docker ps
```

**Screenshot 3 — مهمة**

**Successful Installation of BloodHound CE and Docker Containers**

صوري نتيجة `docker ps` وهي تعرض الـ containers الشغالة.

لا تظهرين الباسورد في الصورة.

### **Step 7: فتح BloodHound CE**

افتحي المتصفح على جهازك الأساسي وروحي إلى:

[http://localhost:8080/ui/login](http://localhost:8080/ui/login?utm_source=chatgpt.com)

سجلي الدخول باستخدام:

- Username: `admin`
- Password: الباسورد المؤقت اللي ظهر لك.

غيري الباسورد.
