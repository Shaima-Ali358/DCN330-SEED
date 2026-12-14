تمام، قرأت المحادثة كاملة مع الـ AI الثاني وعرفت وين وصلتي. الحين بنركز على **VECTR فقط، من التجهيز إلى تسجيل النتائج وتوثيقها بالسكرين شوت**، بدون ما نعيد اللابات من البداية.

## **أولاً: وش بنسوي في VECTR؟**

VECTR مختلفة عن BloodHound وElastic:

| الأداة          | وظيفتها في الأسايمنت                            |
| --------------- | ----------------------------------------------- |
| BloodHound      | تحليل العلاقات والصلاحيات في Active Directory   |
| Atomic Red Team | محاكاة تقنيات الهجوم                            |
| Elastic         | البحث عن الأحداث والسجلات وتحليلها              |
| VECTR           | توثيق الاختبارات ونتائج التنفيذ والكشف والحماية |

يعني في VECTR بنسجل الاختبارات اللي سويتيها بالفعل، ونوضح وش نجح ووش فشل ووش ظهر في Elastic.

**ما تحتاجين تعيدين جميع الاختبارات لمجرد أنك ما جهزتي VECTR من البداية.** نقدر نسجل النتائج الموجودة يدويًا.

## **ثانياً: وش بنسجل من شغلك السابق؟**

بناءً على المحادثة اللي أرسلتيها:

| Test Case         | MITRE ID  | نتيجة التنفيذ المبدئية | نتيجة البحث في Elastic |
| ----------------- | --------- | ---------------------- | ---------------------- |
| Kerberoasting     | T1558.003 | خطأ في تشغيل السكربت   | ظهرت أحداث 4769        |
| Password Spraying | T1110.003 | ملف users.txt مفقود    | ظهرت أحداث 4625        |
| DCSync            | T1003.006 | Access Denied          | لم تظهر نتائج مطابقة   |
| LSASS Memory      | T1003.001 | Access Denied          | لم يتم تأكيد الكشف     |

فيه نقطة مهمة بننتبه لها وقت التسجيل: الـ AI الثاني اعتبر بعض النتائج دليلًا على نجاح الهجمات أو منعها بواسطة Defender، لكن الأدلة المذكورة ما تكفي لتأكيد ذلك. مثلاً ظهور Event 4769 وحده لا يثبت نجاح Kerberoasting.

بنسجل النتائج الفعلية بدون ما ننسب نجاح أو فشل لأداة حماية معينة إلا إذا عندنا دليل عليها.

## **ثالثاً: وين نثبت VECTR؟**

على **Ubuntu VM** نفسها اللي فيها BloodHound، بشرط تكون الموارد كافية.

**Ubuntu VM**

Docker & Docker Compose

**BloodHound CE**

موجود مسبقًا

**VECTR**

بنثبته الآن

**DC01 – Windows Server**

Active Directory, Sysmon, Elastic Agent

**CLIENT01 – Windows 11**

Atomic Red Team

**Elastic Cloud**

جمع السجلات وتحليلها

## **رابعاً: خطة شغلنا كاملة**

**VECTR – Assignment 3**

0 / 9

التحقق من Docker والموارد والمنافذ

تحميل VECTR من المصدر الرسمي

إعداد VECTR وتشغيل Docker containers

فتح واجهة VECTR وتسجيل الدخول

إنشاء Assessment خاص بـ Assignment 3

إنشاء Campaigns وتنظيم الاختبارات

إضافة Test Cases وربطها بتقنيات MITRE

تسجيل نتائج التنفيذ والكشف الفعلية

تصوير النتائج النهائية للتقرير

الوقت المتوقع تقريبًا **45–90 دقيقة** إذا ما واجهتنا مشاكل في التثبيت.

## **خامساً: نبدأ التطبيق الآن**

افتحي جهاز **Ubuntu** وافتحي Terminal.

نفذي هذه الأوامر بالترتيب:

**1. نتأكد من Docker:**

```
docker --version
docker compose version

sudo mkdir -p /opt/vectr
sudo chown "$USER":"$USER" /opt/vectr
cd /opt/vectr
wget https://github.com/SecurityRiskAdvisors/VECTR/releases/download/ce-9.14.0/sra-vectr-runtime-9.14.0-ce.zip
unzip sra-vectr-runtime-9.14.0-ce.zip
ls -la
nproc
sudo docker ps -a
sudo ss -ltn
```

**2. نشوف الحاويات اللي تشتغل حاليًا:**

```
sudo docker ps
```

**3. نتأكد من الرام والمساحة المتوفرة:**

```
free -h
df -h /
```

**4. نشوف المنافذ المستخدمة:**

```
sudo ss -tulpn
```

سبب التحقق هو أنك مشغلة BloodHound، بالإضافة إلى أنك جهزتي Elastic محليًا أثناء المحاولات السابقة. ما أبي يصير تعارض في المنافذ أو ترجع مشكلة تعليق الأوبنتو.

المصدر الرسمي اللي بنعتمد عليه للتثبيت:

- [VECTR Documentation](https://docs.vectr.io/?utm_source=chatgpt.com)
- [VECTR GitHub Releases](https://github.com/SecurityRiskAdvisors/VECTR/releases?utm_source=chatgpt.com)

**أرسلي لي صورة نتائج الأوامر كلها.** ما تحتاجين تحفظينها للتقرير، هذي فقط للتحقق من البيئة.

بعدها نبدأ التثبيت حسب وضع جهازك الفعلي. وما راح نحذف BloodHound أو نغير الدومين أو نعيد إعداد Elastic عشان نثبت VECTR.
