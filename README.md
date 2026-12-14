أعتذر عن الأخطاء في الأوامر السابقة. من الصور اتضح أن **`Rubeus.exe` و `mimikatz.exe` و `procdump.exe` غير موجودة** في جهاز CLIENT01، و`Invoke-AtomicTest` لم يتم تحميلها في جلسة PowerShell الحالية. أيضاً `net user /domain` فشل بسبب الصلاحيات.

لديك معلومة ممتازة في الصورة الأخيرة: **`RunAsPPL = 2`**، وهذا دليل قاطع على أن LSA Protection مفعل (وهذا يفسر فشل LSASS).

سأعطيك الآن **مجموعة أوامر مصححة** تعمل بدون أدوات خارجية:

---

### المجموعة 1: تحميل Atomic Red Team + إنشاء users.txt

على **CLIENT01**، افتح PowerShell **كمسؤول**، ثم نفذ الأوامر التالية بالترتيب:

```powershell
# 1. تحميل Atomic Red Team
Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force

# 2. إنشاء ملف users.txt ببساطة
$users = @("user1","user2","user3","admin1","admin2","Guest","Administrator")
$users | Out-File -FilePath "$env:TEMP\users.txt" -Encoding ASCII

# 3. التحقق
Get-Content "$env:TEMP\users.txt"
```

**📸 التقط سكرين شوت** لنتيجة `Get-Content` (يجب أن تظهر الأسماء).

---

### المجموعة 2: إعادة تنفيذ Password Spraying

```powershell
Invoke-AtomicTest T1110.003 -TestNumbers 1
```

**ما تتوقعه:** يجب أن يبدأ الاختبار ويحاول استخدام الملف. إذا ظهرت رسائل مثل `Trying user...` أو نقاط، فهذا يعني أن الاختبار **نُفذ فعلياً**. إذا ظهر خطأ مختلف، أخبرني نص الخطأ.

**📸 التقط سكرين شوت** لشاشة PowerShell.

---

### المجموعة 3: Kerberoasting باستخدام PowerShell فقط

بدلاً من Rubeus، استخدم اختبار Atomic Red Team الآخر الذي يعتمد على PowerShell (وليس السكربت المحظور):

```powershell
Invoke-AtomicTest T1558.003 -TestNumbers 4
```

**ملاحظة:** TestNumber 4 هو `Request A Single Ticket via PowerShell`. إذا ظهر أن السكربت المحظور هو نفسه، جرب TestNumber 5:
```powershell
Invoke-AtomicTest T1558.003 -TestNumbers 5
```

**📸 التقط سكرين شوت** للنتيجة.

---

### المجموعة 4: توثيق RunAsPPL (دليل LSASS)

الأمر الذي نفذته أعطى `RunAsPPL = 2`. هذا دليل كافٍ. احتفظ بالصورة، وسنستخدمها في التقرير لشرح أن **LSA Protection مفعل**، وهذا هو سبب فشل LSASS Memory.

---

### المجموعة 5: DCSync (توثيق السبب)

بدون Mimikatz، يمكننا التحقق من الصلاحيات يدوياً. نفّذ في PowerShell:

```powershell
# التحقق من صلاحيات الحساب الحالي
whoami /all | Select-String "S-1-5-21"
```

إذا كان الحساب الحالي ليس `Domain Admin`، فهذا دليل على أن `Access is denied` سببه **عدم كفاية الصلاحيات**. التقط سكرين شوت.

---

**ابدأ بالمجموعة 1 و 2 معاً (لأنها مترابطة)، وأرسل لي النتائج.**
