        
```
Write-Host "`n=== Windows Edition ===" -ForegroundColor Cyan
DISM.exe /Online /Get-CurrentEdition

Write-Host "`n=== Domain Status ===" -ForegroundColor Cyan
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain

Write-Host "`n=== Application Identity ===" -ForegroundColor Cyan
Get-Service AppIDSvc

Write-Host "`n=== Local AppLocker Policy ===" -ForegroundColor Cyan
[xml]$local = Get-AppLockerPolicy -Local -Xml
$local.AppLockerPolicy.RuleCollection |
Format-Table Type, EnforcementMode

Write-Host "`n=== Effective AppLocker Policy ===" -ForegroundColor Cyan
[xml]$effective = Get-AppLockerPolicy -Effective -Xml
$effective.AppLockerPolicy.RuleCollection |
Format-Table Type, EnforcementMode

Write-Host "`n=== Executable Rules ===" -ForegroundColor Cyan
$effective.AppLockerPolicy.RuleCollection |
Where-Object {$_.Type -eq "Exe"} |
Select-Object -ExpandProperty FilePathRule |
Format-Table Name, Action, UserOrGroupSid

Write-Host "`n=== Recent AppLocker Events ===" -ForegroundColor Cyan
Get-WinEvent -LogName "Microsoft-Windows-AppLocker/EXE and DLL" -MaxEvents 10 -ErrorAction SilentlyContinue |
Format-List TimeCreated, Id, Message

secpol.msc


Start-Service AppIDSvc
gpupdate /force

Get-Service AppIDSvc

[xml]$policy = Get-AppLockerPolicy -Effective -Xml

$policy.AppLockerPolicy.RuleCollection |
Format-Table Type, EnforcementMode



Get-AppLockerPolicy -Effective |
Test-AppLockerPolicy -Path "C:\Lab3\TrustMe.exe" -User (whoami)


Copy-Item "C:\Windows\System32\whoami.exe" "C:\Lab3\AppLockerTest.exe" -Force


& "C:\Lab3\AppLockerTest.exe"

explorer.exe C:\Lab3

Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-AppLocker/EXE and DLL"
    ID = 8004
} -MaxEvents 10 -ErrorAction SilentlyContinue |
Format-List TimeCreated, Id, Message



```
