ممتاز، هذا هو التصحيح الصحيح. بما أن `user1` و `user2` غير موجودين في الدومين، فالمحاولات السابقة لم تصل أصلاً إلى DC01. الآن سنستخدم مستخدمين **موجودين فعلاً** في الدومين.

من الصورة التي أرسلتِها، يظهر أن هناك مستخدمين حقيقيين مثل:
- **`Guest`** (Built-in account for guest access)
- **`Lab4TestUser`**
- **`LabAttack`**
- **`Administrator`**

لكن للأسف، `net user /domain` قد يحتاج صلاحيات Domain Admin أو فشل سابقاً. لذلك سنستخدم طريقة أخرى لجلب قائمة مستخدمين حقيقيين.

---

### المجموعة 1: جلب قائمة مستخدمين حقيقيين من الدومين

على **CLIENT01** (PowerShell كمسؤول):
```powershell
# جلب أول 5 مستخدمين حقيقيين من الدومين
Get-ADUser -Filter * -Properties SamAccountName | Select-Object -First 5 SamAccountName
```

إذا نجح الأمر، ستظهر أسماء مستخدمين حقيقية. **📸 التقط سكرين شوت** للنتيجة.

إذا لم يعمل `Get-ADUser` (لأن وحدة AD DS غير مثبتة)، استخدم البديل:
```powershell
# استخدام net user /domain
net user /domain | Select-Object -First 20
```

**📸 التقط سكرين شوت** للنتيجة.

---

### المجموعة 2: إنشاء `users.txt` بمستخدمين حقيقيين

بعد أن نحصل على أسماء حقيقية (مثلاً `Guest`, `LabAttack`, `Lab4TestUser`, `Administrator`)، نفّذ:
```powershell
# استبدل الأسماء بما ظهر لك فعلاً
"Guest","LabAttack","Lab4TestUser","Administrator" | Out-File -FilePath "$env:TEMP\users.txt" -Encoding ASCII
Get-Content "$env:TEMP\users.txt"
```
**📸 التقط سكرين شوت** للتحقق.

---

### المجموعة 3: إعادة تنفيذ Password Spraying مع تسجيل الوقت

```powershell
Get-Date
Invoke-AtomicTest T1110.003 -TestNumbers 1 -TimeoutSeconds 300
Get-Date
```

**📸 التقط سكرين شوت** لوقت البدء والانتهاء والنتيجة.

---

### المجموعة 4: التحقق في Elastic (فوراً بعد التنفيذ)

على **الأوبنتو**، افتح Elastic Cloud → Discover:
1. اضبط النطاق الزمني: **Absolute**، من وقت البدء (ناقص دقيقة) إلى وقت الانتهاء (زائد دقيقة).
2. استخدم الاستعلام:
   ```kql
   event.code : 4625 and host.name : "dc01"
   ```
3. أضف عمود `user.name` و `winlog.event_data.TargetUserName`.
4. إذا ظهرت أحداث تخص `Guest` أو `LabAttack` أو `Lab4TestUser` **خلال النافذة الزمنية**، فهذا دليل مباشر على أن الاختبار **نُفذ فعلاً وولّد أحداثاً**.

**📸 التقط سكرين شوت** للنتائج.

---

**ابدأ بالمجموعة 1 (جلب مستخدمين حقيقيين) وأرسل الصورة.**
