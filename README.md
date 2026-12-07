Part 3: Installing Sysmon
1. افتحي PowerShell باستخدام Run as administrator.
2. نفذي الأمر التالي للتأكد إذا كان Sysmon مثبت من قبل:
Get-Service Sysmon* -ErrorAction SilentlyContinue


إذا ما ظهر شيء، نفذي الأوامر التالية بالترتيب لتحميله وتثبيته مباشرة، بدون الحاجة للمتصفح:
Invoke-WebRequest -Uri "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "$env:TEMP\Sysmon.zip"


Expand-Archive -Path "$env:TEMP\Sysmon.zip" -DestinationPath "C:\Sysmon" -Force


cd C:\Sysmon


.\Sysmon64.exe -accepteula -i


بعدها تأكدي أن الخدمة تعمل:
Get-Service Sysmon*


📸 الصورة رقم 3: خذيها لما تظهر حالة Running.

عنوانها: Sysmon Installation and Service Verification
Part 4: Connecting Sysmon to Elastic
بعد ما تخلصين، كملي مباشرة:
1. ارجعي إلى Kibana.
2. روحي إلى Fleet → Agent policies.
3. اضغطي على SPR320-Windows-Policy.
4. اضغطي Add integration.
5. ابحثي عن Windows.
6. اختاري Windows Integration.
7. اضغطي Add Windows.
8. تأكدي من تفعيل Sysmon Operational و PowerShell Operational.
9. تأكدي أن الـ Agent Policy المختارة هي SPR320-Windows-Policy.
10. اضغطي Save and continue ثم تأكيد التغييرات إذا طلب منك.
📸 الصورة رقم 4: بعد إضافة Windows Integration وظهورها داخل الـ Policy.

عنوانها: Windows Integration Added to Elastic Agent Policy
Part 5: Testing and Viewing Logs
افتحي PowerShell ونفذي الأوامر البسيطة التالية لتوليد نشاط يسجله Sysmon:

whoami
hostname
ipconfig
calc.exe


بعدها ارجعي إلى Kibana:
1. ابحثي عن Discover باستخدام البحث أعلى الصفحة.
2. اختاري logs-* إذا كان متاحاً.
3. غيري الفترة الزمنية إلى Last 15 minutes.
4. اكتبي في خانة KQL:
data_stream.dataset : "windows.sysmon_operational"


5. اضغطي Enter ثم Refresh.
