        
```
New-Item -Path "HKCU:\Software\SPR320_Attack" -Force
New-ItemProperty -Path "HKCU:\Software\SPR320_Attack" -Name "MaliciousStartup" -Value "C:\Temp\bad.exe" -PropertyType String -Force



Get-WinEvent -FilterHashtable @{LogName="Microsoft-Windows-Sysmon/Operational"; ID=12,13} -MaxEvents 5 | Format-List TimeCreated, Id, Message

📸 الصورة 2: صوري النتيجة (ستظهر رسالة Event ID 26 تفيد بحذف الملف).

الهجوم الثالث: استعلام DNS (Command & Control)
(الهدف: إثبات أن Sysmon يلتقط محاولات الاتصال بسيرفرات خارجية).

انسخي هذا الأمر:

powershell
Resolve-DnsName google.com
الأمر لرؤية سجل Sysmon:

powershell
Get-WinEvent -FilterHashtable @{LogName="Microsoft-Windows-Sysmon/Operational"; ID=22} -MaxEvents 5 | Format-List TimeCreated, Id, Message


🔴 Part 6: التفاعل بين AppLocker و Sysmon

Get-WinEvent -FilterHashtable @{LogName="Microsoft-Windows-Sysmon/Operational"; ID=1} -MaxEvents 10 | Where-Object {$_.Message -like "*TrustMe*"} | Format-List TimeCreated, Id, Message


Get-WinEvent -FilterHashtable @{LogName="Microsoft-Windows-Sysmon/Operational"; ID=1} -MaxEvents 10 | Where-Object {$_.Message -like "*TrustMe*"} | Format-List TimeCreated, Id, Message
```
