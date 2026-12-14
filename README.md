الخطأ واضح: سياسة تنفيذ السكربتات (Execution Policy) تعيد ضبط نفسها في جلسة PowerShell الجديدة. الحل هو تجاوزها مؤقتاً في نفس الجلسة قبل تحميل الوحدة.

### المجموعة المصححة (نفذها بالترتيب في PowerShell كمسؤول)

```powershell
# 1. تجاوز سياسة التنفيذ في الجلسة الحالية
Set-ExecutionPolicy Bypass -Scope Process -Force

# 2. تحميل Atomic Red Team
Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force

# 3. إنشاء ملف users.txt
$users = @("user1","user2","user3","admin1","admin2","Guest","Administrator")
$users | Out-File -FilePath "$env:TEMP\users.txt" -Encoding ASCII

# 4. التحقق
Get-Content "$env:TEMP\users.txt"

# 5. إعادة تنفيذ Password Spraying
Invoke-AtomicTest T1110.003 -TestNumbers 1
```

**📸 التقط سكرين شوت** لنتيجة الأمر الأخير (يجب أن ترى محاولات تنفيذ الاختبار، وليس خطأ "file not found").

---

### بعد ذلك، نفذ اختبار Kerberoasting (PowerShell)

```powershell
Invoke-AtomicTest T1558.003 -TestNumbers 4
```

**📸 التقط سكرين شوت** للنتيجة (إذا حظرها Antivirus، فهذا أيضاً دليل مهم للتقرير).

أرسل لي الصورتين، وسننتقل إلى توثيق DCSync و LSASS.
