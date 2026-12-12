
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


https://github.com/SpecterOps/SharpHound/releases
