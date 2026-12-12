المشكلة غالباً في **صلاحيات الوصول إلى Docker**، لأن `sudo docker ps` اشتغل معك سابقاً، لكن BloodHound ما قدر يتصل بمحرك Docker.

### **1. تحققي من Docker**

نفذي داخل Ubuntu:

```
sudo systemctl start docker
sudo systemctl status docker --no-pager
```
```
sudo usermod -aG docker "$USER"
newgrp docker

groups
docker ps
docker compose version

docker ps
docker compose ls
```



### **2. تحققي من الصلاحيات**

```
docker ps
sudo docker ps
```

إذا الأول أعطاك `Permission denied` والثاني اشتغل، فهذا يؤكد أن المشكلة في صلاحيات المستخدم، وليس في تثبيت Docker.

### **3. تحققي من مجموعات المستخدم**

```
groups
ls -l /var/run/docker.sock
```

أرسلي لي نتائج الأوامر. ما نحتاج نعيد تثبيت Docker أو تحميل BloodHound، ولا نحتاج نعطل أي حماية.

📸 **ما يحتاج تصوير هذي الخطوات للتقرير.** نحتفظ بصورة Figure 5 السابقة، وننتظر نجاح التثبيت لأخذ Figure 6.

\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\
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










\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\

تمام، بنعتمد **Ubuntu 24.04 VM** بشكل نهائي، وبنمشي بدفعات كبيرة بدون ما نتخطى أجزاء اللاب. وبحدد لك متى تحتاجين Screenshot ومتى ما تحتاجين.

كل الأوامر التالية داخل **Ubuntu Terminal**، وليس Windows Server أو اللابتوب الأساسي.

# **Part 2 — Docker and BloodHound CE Setup**

## **Step 1: Verify Ubuntu Environment**

نفذي الأوامر التالية:

```
lsb_release -a
free -h
df -h /
nproc
```

المواصفات المستهدفة لتشغيل BloodHound:

| Resource        | Recommended      |
| --------------- | ---------------- |
| RAM             | 8 GB             |
| CPU             | 4 cores          |
| Free disk space | 10 GB على الأقل  |
| OS              | Ubuntu 24.04 LTS |

📸 ما يحتاج تصوير.

## **Step 2: Update Ubuntu**

```
sudo apt update
```

ثم ثبتي الحزم الأساسية:

```
sudo apt install -y ca-certificates curl unzip
```

## **Step 3: Install Docker Engine**

بنستخدم Docker Engine بدلاً من Docker Desktop، عشان ما نحتاج WSL أو Nested Virtualization.

نفذي كل مجموعة أوامر بالترتيب.

**إضافة مفتاح Docker الرسمي:**

```
sudo install -m 0755 -d /etc/apt/keyrings
```

```
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```

```
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

**إضافة Docker Repository:**

```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

```
sudo apt update
```

**تثبيت Docker والحزم المطلوبة:**

```
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## **Step 4: Start and Verify Docker**

```
sudo systemctl enable --now docker
```

```
sudo systemctl status docker --no-pager
```

المفروض يظهر `active (running)`.

بعدها اختبري Docker:

```
sudo docker run hello-world
```

ثم نفذي:

```
clear
docker --version
docker compose version
sudo docker ps
```

📸 **Screenshot 5 — مهمة**

**Figure 5: Successful Docker Engine Installation and Verification on Ubuntu**

هذي الصورة بتستبدل صورة Docker اللي أخذناها على اللابتوب.

## **Step 5: BloodHound Community Edition**

استخدمي [دليل BloodHound CE الرسمي](https://bloodhound.specterops.io/get-started/quickstart/community-edition-quickstart?utm_source=chatgpt.com)، واختاري تعليمات Linux من قسم Installation.

ملفات الإصدار موجودة في [BloodHound CLI Releases](https://github.com/SpecterOps/bloodhound-cli/releases?utm_source=chatgpt.com).

تقدرين تتأكدين من معمارية Ubuntu بالأمر:

```
uname -m
```

إذا ظهر `x86_64`، فالنسخة المناسبة هي Linux AMD64.

خلي تثبيت الأداة داخل الـVM المعزولة، ولا تتجاوزين أي تحذير أمني يظهر أثناء التحميل.

## **Step 6: Verify BloodHound Installation**

بعد اكتمال التثبيت، تحققي من حالة الـContainers:

```
sudo docker ps
```

📸 **Screenshot 6 — مهمة**

**Figure 6: BloodHound CE Installation and Running Docker Containers**

## **Step 7: BloodHound Dashboard**

افتحي Firefox داخل Ubuntu واستخدمي عنوان الواجهة المحلية الموضح في دليل التثبيت.

بعد تسجيل الدخول، صوري الواجهة الرئيسية بدون إظهار بيانات الدخول.

📸 **Screenshot 7 — مهمة**

**Figure 7: BloodHound Community Edition Dashboard**

## **خطة اللاب كاملة**

## **3 / 11**

المراحل المكتملة

Active Directory Verification

BadBlood Verification

Basic System Enumeration

Docker Engine Installation on Ubuntu

BloodHound CE Installation

BloodHound Dashboard

Active Directory Data Collection

Data Ingestion

Active Directory Relationship Analysis

Security Risk and Attack Path Analysis

Summary and Reflection

**مهم:** Ubuntu ما يحتاج ينضم للدومين. اختيار Ubuntu هدفه حل مشكلة توافق Docker، وليس تغيير بيئة Active Directory أو إضافة متطلبات جديدة للاب.

باقي ما تأكدنا من موارد Ubuntu عندك، ولا من نجاح تثبيت BloodHound عليه. احتفظي بكل الصور السابقة من Figure 1 إلى Figure 4، ونكمل عليها بدون إعادة الشغل.
- Username: `admin`
- Password: الباسورد المؤقت اللي ظهر لك.





||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

فهمتك، تبغين دفعة كاملة من التعليمات مع الأوامر والتصوير، مو كل شوي أعطيك أمر وأنتظر النتيجة. بنمشي على مراحل كاملة، وإذا واجهك خطأ توقفي عنده فقط.

# **Part 2: BloodHound CE Setup**

كل هذا الجزء داخل **Ubuntu 24.04 VM**.

## **Step 6: Verify the downloaded files**

نفذي:

```
./bloodhound-cli install
cd ~/Downloads/bloodhound-cli-linux-amd64
ls -lah
file bloodhound-cli
```

تأكدي أن الملف موجود ومعماريته `x86-64`.

## **Step 7: Check Docker and system resources**

```
sudo systemctl status docker --no-pager
sudo docker ps
free -h
df -h /
nproc
```

تأكدي أن Docker شغال وأن عندك مساحة ورام كافية.

## **Step 8: Install BloodHound CE**

كملي قسم Linux Installation من [دليل BloodHound CE الرسمي](https://bloodhound.specterops.io/get-started/quickstart/community-edition-quickstart?utm_source=chatgpt.com).

انتظري انتهاء تحميل الـDocker Images، واحتفظي ببيانات الدخول المؤقتة بشكل آمن.

## **Step 9: Verify the containers**

```
clear
sudo docker ps
sudo docker compose ls
```

📸 **Figure 6: BloodHound CE Installation and Running Docker Containers**

صوري النتائج بعد ظهور الـContainers بحالة تشغيل ناجحة.

## **Step 10: Access BloodHound**

افتحي Firefox داخل Ubuntu:

[http://localhost:8080/ui/login](http://localhost:8080/ui/login?utm_source=chatgpt.com)

سجلي الدخول وغيري الباسورد المؤقت إذا طلب منك.

📸 **Figure 7: BloodHound Community Edition Dashboard**

## **Step 11: Explore the interface**

تعرفي على الأقسام التالية:

- Explore
- Search
- Pathfinding
- Administration
- Data Collection
- File Ingest

ما يحتاج تصورين كل قسم لحاله.

# **Part 3: Active Directory Security Analysis**

بعد تجهيز المنصة، بنغطي جميع الأجزاء التالية باستخدام بيانات اللاب المصرح بها، بدون تنفيذ استغلال فعلي للصلاحيات.

| المرحلة                       | الصورة المطلوبة                                 |
| ----------------------------- | ----------------------------------------------- |
| مراجعة البيانات المستوردة     | Figure 8: Active Directory Data Ingestion       |
| استعراض المستخدمين والمجموعات | Figure 9: Active Directory Objects              |
| مراجعة المجموعات الإدارية     | Figure 10: Privileged Group Memberships         |
| تحليل العلاقات والصلاحيات     | Figure 11: Active Directory Permission Analysis |
| توثيق المخاطر الظاهرة         | Figure 12: Identified Security Risks            |
| التوصيات الأمنية              | شرح كتابي                                       |
| Summary and Reflection        | شرح كتابي                                       |

في التحليل النهائي بنشرح كل نتيجة فعلية، وش تعني الصلاحيات الموجودة، وليش تعتبر خطراً، وكيف يمكن تقليل هذا الخطر.

**ما راح نخترع نتائج أو نتخطى أجزاء مطلوبة في اللاب.** عدد الصور النهائي يعتمد على النتائج اللي تظهر فعلياً، وأسماء بعض أقسام BloodHound ممكن تختلف حسب الإصدار.

ولا تحتاجين حالياً تعيدين أي خطوة على Windows Server أو Windows 11.
