https://github.com/redcanaryco/atomic-red-team

```
Get-Service Sysmon*
Get-Service Elastic*
Get-Command Invoke-AtomicTest
Get-ExecutionPolicy -List


Get-WinEvent -LogName Security -MaxEvents 5 |
Select-Object TimeCreated, Id, ProviderName

Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5 |
Select-Object TimeCreated, Id, ProviderName



winlog.channel: "Security"

Get-Date
powershell.exe -NoProfile -Command "Get-Process"
whoami
hostname


Test-NetConnection www.microsoft.com -Port 443

data_stream.dataset: "windows.sysmon_operational" and winlog.event_id: 1

data_stream.dataset: "windows.sysmon_operational" and winlog.event_id: 3



```
Get-ExecutionPolicy -List

Get-AuthenticodeSignature (Join-Path $module.DirectoryName "Private\AtomicClassSchema.ps1")
