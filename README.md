MATCH (u:User {hasspn:true, enabled:true})
RETURN u.name, u.displayname, u.hasspn
LIMIT 20



MATCH (u:User) RETURN u.name LIMIT 10



MATCH p=shortestPath((u:User {enabled:true})-[*1..]->(g:Group))
WHERE g.name CONTAINS "DOMAIN ADMINS"
RETURN p
LIMIT 5




MATCH p=(n)-[:GenericAll]->(m) RETURN p LIMIT 10
```
Import-Module ActiveDirectory

Get-ADDomain | Select-Object DNSRoot,NetBIOSName

(Get-ADUser -Filter *).Count

(Get-ADGroup -Filter *).Count

(Get-ADComputer -Filter *).Count

dsa.msc



sudo systemctl start docker
sudo docker start bloodhound-app-db-1
sudo docker start bloodhound-graph-db-1

sudo docker ps

sudo docker start bloodhound-bloodhound-1


sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl status docker --no-pager

sudo docker ps -a

sudo docker start bloodhound-app-db-1
sudo docker start bloodhound-graph-db-1

sudo docker start bloodhound-bloodhound-1
sudo docker ps

sudo docker logs --tail 50 bloodhound-bloodhound-1

df -h
free -h
```







```
$url = "https://github.com/SpecterOps/SharpHound/releases/download/v2.18.0/SharpHound_v2.18.0_windows_x86.zip"
$out = "C:\Tools\SharpHound.zip"
$dest = "C:\Tools\SharpHound"

New-Item -ItemType Directory -Force -Path "C:\Tools" | Out-Null
Invoke-WebRequest -Uri $url -OutFile $out -UseBasicParsing
Expand-Archive -Path $out -DestinationPath $dest -Force

Add-MpPreference -ExclusionPath "C:\Tools"

dir C:\Tools\SharpHound\SharpHound.exe

cd C:\Tools\SharpHound
.\SharpHound.exe -c All --zipfilename spr320_lab5_data.zip




C:\Tools\SharpHound\SharpHound.exe -c All --zipfilename spr320_lab5_data.zip
Test-Path C:\Tools\SharpHound\SharpHound.exe

Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass




Unblock-File -Path C:\Tools\SharpHound\SharpHound.exe
Get-Command C:\Tools\SharpHound\SharpHound.exe -ErrorAction SilentlyContinue

C:\Tools\SharpHound\SharpHound.exe -c All --zipfilename spr320_lab5_data.zip
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
C:\Tools\SharpHound\SharpHound.exe -c All --zipfilename spr320_lab5_data.zip
Import-Module .\SharpHound.ps1
Invoke-BloodHound -CollectionMethod All -ZipFileName spr320_lab5_data.zip

```

```
hostname
whoami
(Get-CimInstance Win32_ComputerSystem).Domain

hostname
whoami
(Get-CimInstance Win32_ComputerSystem).Domain
Test-ComputerSecureChannel

$release = Invoke-RestMethod -Uri "https://api.github.com/repos/SpecterOps/SharpHound/releases/latest"
$asset = $release.assets | Where-Object { $_.name -like "*windows*amd64*.zip" } | Select-Object -First 1
Invoke-WebRequest -Uri $asset.browser_download_url -OutFile $asset.name


Expand-Archive -Path .\*windows*amd64*.zip -DestinationPath .\sharphound
cd .\sharphound
.\SharpHound.exe -c All --zipfilename spr320_lab5_data.zip


(Invoke-RestMethod -Uri "https://api.github.com/repos/SpecterOps/SharpHound/releases/latest").assets | Where-Object { $_.name -like "*windows*amd64*" } | Select-Object name, browser_download_url

.\SharpHound.exe -c All --zipfilename spr320_lab5_data.zip
```

```
# 1. إنشاء مجلد الأداة
New-Item -ItemType Directory -Force -Path "C:\Tools\SharpHound" | Out-Null

# 2. الحصول على رابط التنزيل لأحدث إصدار تلقائياً وتنزيله (تصفية جميع ملفات .zip، دون افتراض اسم الملف)
$release = Invoke-RestMethod -Uri "https://api.github.com/repos/SpecterOps/SharpHound/releases/latest"
$asset = $release.assets | Where-Object { $_.name -like "*.zip" } | Select-Object -First 1
Invoke-WebRequest -Uri $asset.browser_download_url -OutFile "C:\Tools\SharpHound\SharpHound.zip"

# 3. فك الضغط
Expand-Archive -Path "C:\Tools\SharpHound\SharpHound.zip" -DestinationPath "C:\Tools\SharpHound" -Force


dir C:\Tools\SharpHound\SharpHound.exe

cd C:\Tools\SharpHound
.\SharpHound.exe -c All --zipfilename spr320_lab5_data.zip

(Invoke-RestMethod -Uri "https://api.github.com/repos/SpecterOps/SharpHound/releases/latest").assets.name
```



```
$url = "https://github.com/SpecterOps/SharpHound/releases/download/v2.18.0/SharpHound_v2.18.0_windows_x86.zip"
Invoke-WebRequest -Uri $url -OutFile "C:\Tools\SharpHound.zip" -UseBasicParsing

Expand-Archive -Path "C:\Tools\SharpHound.zip" -DestinationPath "C:\Tools\SharpHound" -Force
```


https://github.com/SpecterOps/SharpHound/releases
