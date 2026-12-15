ممتاز، الآن أصبح لدينا أسماء مستخدمين حقيقية موجودة فعلاً في الدومين (من نافذة Active Directory Users and Computers):

- **`Administrator`**
- **`Guest`**
- **`LabAttack`**
- **`Lab4TestUser`** (يظهر كـ Security Group، لكن قد يكون مستخدم أو مجموعة — سنستخدمه بحذر)
```
Get-Date
Invoke-AtomicTest T1558.003 -TestNumbers 5 -TimeoutSeconds 300
Get-Date
```
بما أن `Get-ADUser` و `net user /domain` فشلا بسبب الصلاحيات، سنعتمد على هذه الأسماء مباشرة.

---

### المجموعة 1: إنشاء `users.txt` بأسماء حقيقية (على CLIENT01)

```powershell
"Administrator","Guest","LabAttack" | Out-File -FilePath "$env:TEMP\users.txt" -Encoding ASCII
Get-Content "$env:TEMP\users.txt"
```

**📸 التقط سكرين شوت** للتحقق.

---

### المجموعة 2: إعادة تنفيذ Password Spraying مع تسجيل الوقت

```powershell
Get-Date
Invoke-AtomicTest T1110.003 -TestNumbers 1 -TimeoutSeconds 300
Get-Date
```

**📸 التقط سكرين شوت** لوقت البدء والانتهاء والنتيجة.

---

### المجموعة 3: التحقق في Elastic (فوراً بعد التنفيذ)

على **الأوبنتو**، افتح Elastic Cloud → Discover:
1. اضبط النطاق الزمني: **Absolute**، من وقت البدء (ناقص دقيقة) إلى وقت الانتهاء (زائد دقيقة).
2. استخدم الاستعلام:
   ```kql
   event.code : 4625 and host.name : "dc01"
   ```
3. أضف عمود `user.name` و `winlog.event_data.TargetUserName`.
4. إذا ظهرت أحداث تخص `Administrator` أو `Guest` أو `LabAttack` **خلال النافذة الزمنية**، فهذا دليل مباشر على أن الاختبار **نُفذ فعلاً وولّد أحداثاً**.

**📸 التقط سكرين شوت** للنتائج.

---

**ابدأ بالمجموعة 1 و 2 على CLIENT01، وأرسل لي الصور.**
