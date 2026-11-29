```
    # حذف قاعدة السماح للمسؤولين من AppLocker
$policy = Get-AppLockerPolicy -Local
$rule = $policy.RuleCollections | Where-Object { $_.Name -like "*Administrators*" }
if ($rule) { Remove-AppLockerPolicy -Rule $rule -ErrorAction SilentlyContinue }


gpupdate /force

# محاولة تشغيل الملف
C:\Lab3\TrustMe.exe

# التحقق من سجلات AppLocker (البحث عن Event ID 8004)
Get-WinEvent -LogName "Microsoft-Windows-AppLocker/EXE and DLL" -MaxEvents 10 | Where-Object {$_.Id -eq 8004} | Format-List TimeCreated, Id, Message

# إعادة تشغيل خدمة Application Identity
Restart-Service AppIDSvc


$action = New-ScheduledTaskAction -Execute "C:\Lab3\TrustMe.exe"
$principal = New-ScheduledTaskPrincipal -UserId "labuser" -LogonType Password
Register-ScheduledTask -TaskName "TestAppLocker" -Action $action -Principal $principal
Start-ScheduledTask -TaskName "TestAppLocker"
    
```



 chatgpt
    
    
    
    ```
$action = New-ScheduledTaskAction -Execute "C:\Lab3\TrustMe.exe"
$principal = New-ScheduledTaskPrincipal -UserId "labuser" -LogonType Password
Register-ScheduledTask -TaskName "TestAppLocker" -Action $action -Principal $principal
Start-ScheduledTask -TaskName "TestAppLocker"




```
