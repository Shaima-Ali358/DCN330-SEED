dir C:\*spr320_lab5_data.zip /s


```
dir C:\Tools\SharpHound\spr320_lab5_data.zip

copy C:\Windows\System32\20261212085137_spr320_lab5_data.zip C:\Tools\SharpHound\spr320_lab5_data.zip


Get-ChildItem -Path C:\Tools -Recurse -Filter *.exe


# 1. مسح المجلد القديم لضمان النظافة
Remove-Item -Path "C:\Tools\SharpHound" -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Force -Path "C:\Tools\SharpHound" | Out-Null

# 2. تحميل ملف الـ ZIP الصحيح
$url = "https://github.com/SpecterOps/SharpHound/releases/download/v2.18.0/SharpHound_v2.18.0_windows_x86.zip"
$zip = "C:\Tools\SharpHound\sharp.zip"
Invoke-WebRequest -Uri $url -OutFile $zip -UseBasicParsing

# 3. فك الضغط
Expand-Archive -Path $zip -DestinationPath "C:\Tools\SharpHound" -Force

# 4. البحث عن ملف الـ exe وطباعة مساره الحقيقي
$exe = Get-ChildItem -Path "C:\Tools\SharpHound" -Recurse -Filter "SharpHound.exe" | Select-Object -First 1
Write-Host "Found SharpHound at: $($exe.FullName)" -ForegroundColor Green




Set-Location -Path "C:\Tools\SharpHound"  # ادخل للمجلد
Unblock-File -Path ".\SharpHound.exe"     # إزالة الحظر
.\SharpHound.exe -c All --zipfilename spr320_lab5_data.zip




.\SharpHound.exe -c All -d spr320.test --DomainController DC01.spr320.test --zipfilename spr320_lab5_data.zip

nltest /dsgetdc:spr320.test

Test-NetConnection -ComputerName DC01.spr320.test -Port 389


cd C:\Tools\SharpHound
.\SharpHound.exe -c All -d spr320.test --DomainController DC01.spr320.test --zipfilename spr320_lab5_data.zip




cd C:\Tools\SharpHound
.\SharpHound.exe -c All -d spr320.test --DomainController DC01.spr320.test --LdapUsername "SPR320\Administrator" --LdapPassword "كلمة_المرور_الخاصة_بك" --zipfilename spr320_lab5_data.zip

cd C:\Tools\SharpHound
.\SharpHound.exe -c All -d spr320.test --DomainController DC01.spr320.test --zipfilename spr320_lab5_data.zip



cd C:\Tools\SharpHound
.\SharpHound.exe -c All -d spr320.test --DomainController DC01.spr320.test --LdapUsername "SPR320\Administrator" --LdapPassword "shimtoa2024!" --zipfilename spr320_lab5_data.zip

runas /user:SPR320\Administrator "C:\Tools\SharpHound\SharpHound.exe -c All -d spr320.test --DomainController DC01.spr320.test --zipfilename spr320_lab5_data.zip"


dir C:\Tools\SharpHound\*.zip
copy C:\Users\Administrator\spr320_lab5_data.zip C:\Tools\SharpHound\
dir C:\Users\Administrator\*.zip /s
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
