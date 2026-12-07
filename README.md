```
Get-Service Sysmon* -ErrorAction SilentlyContinue


Invoke-WebRequest -Uri "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "$env:TEMP\Sysmon.zip"

Expand-Archive -Path "$env:TEMP\Sysmon.zip" -DestinationPath "C:\Sysmon" -Force

cd C:\Sysmon

.\Sysmon64.exe -accepteula -i

Get-Service Sysmon*


whoami
hostname
ipconfig
calc.exe


Clear-Host
Get-Service Sysmon*

```
