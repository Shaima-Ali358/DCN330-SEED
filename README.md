data_stream.dataset : "windows.sysmon_operational" and winlog.event_id : 1 and process.name : ("ipconfig.exe" or "arp.exe" or "nbtstat.exe" or "netsh.exe")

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



whoami
hostname
ipconfig
notepad.exe
calc.exe
New-Item -Path "$env:TEMP\Lab4-Test.txt" -ItemType File -Force



data_stream.dataset : "windows.sysmon_operational"

data_stream.dataset : "windows.sysmon_operational" and winlog.event_id : 1




process.name
process.command_line
- winlog.event_id
kibana.alert.workflow_status
source.ip

destination.ip


$PSVersionTable.PSVersion
Get-PSDrive C
Test-Path C:\AtomicRedTeam
Get-Module -ListAvailable Invoke-AtomicRedTeam

message




https://github.com/redcanaryco/invoke-atomicredteam
Get-Module -ListAvailable Invoke-AtomicRedTeam

Test-Path C:\AtomicRedTeam\atomics

Get-ChildItem "$env:USERPROFILE\Downloads\invoke-atomicredteam-master" -Recurse -Filter "Invoke-AtomicRedTeam.psd1"

$module = Get-ChildItem "$env:USERPROFILE\Downloads\invoke-atomicredteam-master" -Recurse -Filter "Invoke-AtomicRedTeam.psd1" | Select-Object -First 1


Import-Module $module.FullName

Get-Command Invoke-AtomicTest




Install-Module -Name powershell-yaml -Scope CurrentUser

Import-Module powershell-yaml


Import-Module $module.FullName

Get-Command Invoke-AtomicTest



||||||||||||||||||||||||||||||

Install-Module -Name invoke-atomicredteam,powershell-yaml -Scope CurrentUser

Import-Module Invoke-AtomicRedTeam
Get-Command Invoke-AtomicTest



New-Item -ItemType Directory -Path "C:\AtomicRedTeam\atomics\T1016" -Force

Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/redcanaryco/atomic-red-team/master/atomics/T1016/T1016.yaml" -OutFile "C:\AtomicRedTeam\atomics\T1016\T1016.yaml"

Invoke-AtomicTest T1016 -ShowDetailsBrief -PathToAtomicsFolder "C:\AtomicRedTeam\atomics"

Get-Date
ipconfig /all




Invoke-AtomicTest T1016 -TestNumbers 1 -ShowDetails -PathToAtomicsFolder "C:\AtomicRedTeam\atomics"

Invoke-AtomicTest T1016 -TestNumbers 1 -PathToAtomicsFolder "C:\AtomicRedTeam\atomics"



```
Get-ExecutionPolicy -List

Get-AuthenticodeSignature (Join-Path $module.DirectoryName "Private\AtomicClassSchema.ps1")
