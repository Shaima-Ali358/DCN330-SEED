افتح الرابط http://localhost:5601 أو http://127.0.0.1:5601.


```
cd ~/elastic-lab
sudo docker compose restart
Get-Service -Name "Elastic Agent"




sudo find / -name "docker-compose.yml" 2>/dev/null | grep -i -E "elastic|elk|kibana"
mkdir ~/elastic-lab && cd ~/elastic-lab
nano docker-compose.yml

version: '3'
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
  kibana:
    image: docker.elastic.co/kibana/kibana:8.11.0
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200

sudo docker compose up -d


event.code : 4662 and winlog.event_data.Properties : "*1131f6aa-9c07-11d1-f79f-00c04fc2dcd2*"

event.code : 4625
event.code : 4769
```
host.name : "CLIENT01"

```
Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force
Invoke-AtomicTest T1003.006 -TestNumbers 1
Invoke-AtomicTest T1558.003 -TestNumbers 1
Invoke-AtomicTest T1558.003 -GetPrereqs
Invoke-AtomicTest T1558.003 -TestNumbers 1
Invoke-AtomicTest T1110.003 -GetPrereqs
Invoke-AtomicTest T1110.003 -TestNumbers 1


Get-Module -ListAvailable *Atomic*
Test-Path C:\AtomicRedTeam
Set-ExecutionPolicy Bypass -Scope Process -Force
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing); Install-AtomicRedTeam -getAtomics

Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force

Invoke-AtomicTest -List


Invoke-AtomicTest -List

Invoke-AtomicTest T1558.003 -GetPrereqs
Invoke-AtomicTest T1558.003 -TestNumbers 1

Invoke-AtomicTest T1110.003 -GetPrereqs
Invoke-AtomicTest T1110.003 -TestNumbers 1


event.code : 4769

event.code : 4625

ادخل إلى Elastic Kibana (عادة http://127.0.0.1:5601 أو IP الأوبنتو).


```



```
cd ~/.config/bloodhound
sudo docker compose up -d
cd ~/Downloads/bloodhound-cli-linux-amd64
./bloodhound-cli install



find ~ -name "docker-compose.yml"
sudo docker compose up -d

sudo docker ps

zip bloodhound_data.zip *.json

Invoke-AtomicTest -List
Invoke-AtomicTest T1558.003
```



```
sudo apt update
sudo apt install python3 python3-pip -y

sudo apt install pipx -y
pipx ensurepath
pipx install bloodhound

bloodhound-python -u Administrator -p 'shimtoa2024!' -d spr320.test -ns 192.168.56.10 -c All
```



```
.\SharpHound.exe -c All --outputdirectory C:\Temp

bloodhound-python -u <أدمن_يوزر> -p '<باسوورد>' -d spr320.test -ns <IP_DC01> -c All


```

ممتاز، لنبدأ المرحلة الأولى. بما أن بيئتك جاهزة (BloodHound CE، SharpHound، Elastic، Sysmon، وAtomic Red Team مثبتة بالفعل)، **لن تحتاج إلى تشغيل أوامر التثبيت أو النشر**. كل ما نحتاجه الآن هو تشغيل الأدوات الموجودة، جمع البيانات، والبدء في التحليل.

### 🖥️ ما هي الأجهزة الافتراضية (VMs) التي يجب تشغيلها الآن؟

لإنجاز هذه المرحلة، شغّل الأجهزة التالية:

1.  **Ubuntu VM**: هذه هي التي تستضيف **BloodHound CE** (عبر Docker) و **Elastic Stack**. تأكد من أن خدمات Docker تعمل.
2.  **CLIENT01 (Windows 11)**: سنستخدمها لتشغيل **SharpHound** لجمع البيانات من الـ Active Directory. (تأكد من أن الجهاز متصل بالدومين `spr320.test`).
3.  **DC01 (Windows Server)**: يجب أن يكون يعمل لأن SharpHound سيستعلم منه عبر LDAP. (لن نستخدمه لتشغيل الأوامر في هذه الخطوة، لكنه يجب أن يكون متاحاً على الشبكة).

---

### 📜 الأوامر والخطوات (المرحلة الأولى)

#### الخطوة 1: جمع البيانات باستخدام SharpHound (من CLIENT01)

افتح **PowerShell كمسؤول (Run as Administrator)** على جهاز **CLIENT01**، ثم انتقل إلى المجلد الذي يحتوي على أداة SharpHound (عادةً ما يكون `C:\Tools` أو مكان التحميل).

نفّذ الأمر التالي لجمع **كل** البيانات (بما في ذلك ACLs، Sessions، Trusts) والتي نحتاجها لتحليل مسارات الهجوم:
```powershell
.\SharpHound.exe -c All --outputdirectory C:\Temp
```
**ملاحظة:** إذا كان الدومين يحتوي على عدد كبير من المستخدمين، فقد يستغرق هذا بضع دقائق. بعد الانتهاء، ستجد ملفاً مضغوطاً (`.zip`) في المجلد `C:\Temp`. هذا هو ملف البيانات الذي سنستخدمه.

> **⚠️ تحذير من التعارض:** إذا كانت الأداة ترفض العمل أو تظهر خطأ متعلق بالإصدار، فقد يكون SharpHound لديك مخصصاً لـ BloodHound Legacy وليس CE. في هذه الحالة، استخدم الأمر البديل من **Ubuntu** (إذا كان `bloodhound-python` مثبتاً):
> ```bash
> bloodhound-python -u <أدمن_يوزر> -p '<باسوورد>' -d spr320.test -ns <IP_DC01> -c All
> ```
> *(استبدل `<أدمن_يوزر>` و `<باسوورد>` و `<IP_DC01>` بالبيانات الصحيحة لدومينك).*

#### الخطوة 2: رفع البيانات وتحليلها في BloodHound CE (من Ubuntu)

1.  افتح متصفح الويب على جهازك المضيف وتوجه إلى واجهة BloodHound CE (عادةً `https://localhost:8080` أو `http://localhost:8080` حسب إعدادك).
2.  قم بتسجيل الدخول.
3.  ابحث عن خيار **"File Ingest"** أو **"Upload Data"** (عادةً أيقونة سهم للأعلى في الزاوية).
4.  اسحب ملف الـ `.zip` الذي جمعته من CLIENT01 إلى الواجهة. سيبدأ BloodHound في معالجة البيانات. انتظر حتى تنتهي العملية.

#### الخطوة 3: تحليل مسار الهجوم (Attack Path Analysis)

بعد رفع البيانات، سنستخدم الاستعلامات الجاهزة (Pre-Built Queries) الموجودة في BloodHound للبحث عن مسارات الهجوم. الأسايمنت يطلب منك تحليل مسار هجوم.

1.  في القائمة الجانبية، اذهب إلى **"Analysis"** أو **"Explore"**.
2.  ابحث عن الاستعلام المسمى **"Shortest Paths to Domain Admins"** أو **"Find Shortest Paths to Domain Admins"**.
3.  شغّل الاستعلام. ستظهر لك خريطة (Graph) توضح المسار الأقصر من مستخدم/كمبيوتر معين إلى مجموعة Domain Admins.
4.  **لتحديد نقطة بداية واقعية (Foothold):** اختر مستخدماً عادياً (من مستخدمي BadBlood، مثلاً مستخدم ليس لديه صلاحيات إدارية). انقر عليه بزر الفأرة الأيمن واختر **"Mark as Owned"** (أو "Mark as Owned" في الإصدارات الأحدث). ثم أعد تشغيل استعلام **"Shortest Path from Owned Principals"**.
5.  **ماذا تفعل الآن؟** انقر على أي عقدة (Node) في المسار (مثل مجموعة أو مستخدم) لعرض التفاصيل. انظر إلى الحواف (Edges) التي تربط العقد (مثلاً `MemberOf`, `GenericAll`, `AdminTo`, `HasSession`). هذه هي الثغرات التي سيستغلها المهاجم.

---

### 📸 سكرين شوت مطلوبة الآن (احتفظ بها للتقرير)

يجب أن تأخذ لقطات شاشة واضحة لهذه العناصر:

1.  **صورة لنتيجة الاستعلام في BloodHound**: التقط الشاشة التي تظهر مسار الهجوم (الرسم البياني) من مستخدم "Owned" إلى **Domain Admins**. تأكد من أن أسماء العقد (المستخدمين، المجموعات، الأجهزة) واضحة.
2.  **صورة لتفاصيل إحدى الحواف (Edge)**: انقر على أحد الأسهم (الحواف) في المسار، والتقط صورة للنافذة المنبثقة التي تشرح نوع الصلاحية (مثلاً `GenericAll` أو `ForceChangePassword`). هذا يثبت أنك فهمت *كيف* يمكن استغلال المسار، وليس مجرد رؤيته.

---

### 📝 ماذا بعد؟

بمجرد أن تنتهي من الخطوات أعلاه وتأخذ السكرين شوت، عد إليّ. سننتقل إلى:
*   **اختيار حملة MITRE ATT&CK** (سأقترح عليك حملة مناسبة وسهلة التطبيق في بيئتك).
*   **تحديد التقنيات (Techniques)** التي سنستخدمها من Atomic Red Team.

هل واجهت أي مشكلة في تشغيل SharpHound أو رفع البيانات؟ إذا كان كل شيء يعمل، أخبرني وسنكمل.

https://github.com/SpecterOps/SharpHound/releases
