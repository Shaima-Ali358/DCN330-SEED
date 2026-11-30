        
```
New-Item -ItemType Directory -Path C:\Lab3 -Force

Get-AppLockerPolicy -Local -Xml |
Set-Content C:\Lab3\AppLocker-Backup.xml -Encoding UTF8

[xml]$local = Get-AppLockerPolicy -Local -Xml
[xml]$effective = Get-AppLockerPolicy -Effective -Xml

Write-Host "LOCAL POLICY" -ForegroundColor Cyan
$local.AppLockerPolicy.RuleCollection |
Format-Table Type, EnforcementMode

Write-Host "EFFECTIVE POLICY" -ForegroundColor Cyan
$effective.AppLockerPolicy.RuleCollection |
Format-Table Type, EnforcementMode



[xml]$policy = Get-AppLockerPolicy -Local -Xml

foreach ($rule in $policy.AppLockerPolicy.RuleCollection) {
    if ($rule.Type -in @("Exe","Msi","Script","Appx")) {
        $rule.SetAttribute("EnforcementMode","Enabled")
    }
}

$policy.Save("C:\Lab3\AppLocker-Enforced.xml")

Set-AppLockerPolicy -XmlPolicy "C:\Lab3\AppLocker-Enforced.xml"

Start-Service AppIDSvc

gpupdate /force


[xml]$policy = Get-AppLockerPolicy -Effective -Xml

$policy.AppLockerPolicy.RuleCollection |
Format-Table Type, EnforcementMode

Get-Service AppIDSvc

secpol.msc

gpupdate /force

Get-AppLockerPolicy -Effective |
Test-AppLockerPolicy -Path "C:\Lab3\TrustMe.exe" -User "CLIENT01\labuser"

& "C:\Lab3\AppLockerTest.exe"

explorer.exe C:\Lab3


Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-AppLocker/EXE and DLL"
    ID = 8004
    StartTime = (Get-Date).AddMinutes(-15)
} -ErrorAction SilentlyContinue |
Format-List TimeCreated, Id, Message

```
