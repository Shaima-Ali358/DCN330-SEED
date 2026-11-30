        
```
New-Item -Path "HKCU:\Software\SPR320_Attack" -Force
New-ItemProperty -Path "HKCU:\Software\SPR320_Attack" -Name "MaliciousStartup" -Value "C:\Temp\bad.exe" -PropertyType String -Force



Get-WinEvent -FilterHashtable @{LogName="Microsoft-Windows-Sysmon/Operational"; ID=12,13} -MaxEvents 5 | Format-List TimeCreated, Id, Message

Set-Content -Path C:\Temp\Evidence.txt -Value "Secret Data"
Remove-Item -Path C:\Temp\Evidence.txt -Force


Get-WinEvent -FilterHashtable @{LogName="Microsoft-Windows-Sysmon/Operational"; ID=26} -MaxEvents 5 | Format-List TimeCreated, Id, Message



🔴 Part 6: التفاعل بين AppLocker و Sysmon

Get-WinEvent -FilterHashtable @{LogName="Microsoft-Windows-Sysmon/Operational"; ID=1} -MaxEvents 10 | Where-Object {$_.Message -like "*TrustMe*"} | Format-List TimeCreated, Id, Message


Get-WinEvent -FilterHashtable @{LogName="Microsoft-Windows-Sysmon/Operational"; ID=1} -MaxEvents 10 | Where-Object {$_.Message -like "*TrustMe*"} | Format-List TimeCreated, Id, Message
```
