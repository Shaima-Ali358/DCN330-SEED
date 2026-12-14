كذا تمام 100% من ناحية الحفظ والتوثيق. ظهر فوق تأكيد **Saved System Network Configuration Discovery**.

**Test Case 1 – T1016**

Complete

Test Case Outcome

Logged

Defense Success

Unsuccessful

Note

Saved ✓

📸 **احتفظي بهذه الصورة للتقرير، ممتازة.**

عنوانها:\
**VECTR – T1016 Test Case Results and Completion**

## **الحين نكمل الاختبارات المتبقية**

اضغطي X فوق على اليمين، وارجعي للـ Campaign، ثم **Campaign Actions → Create Test Case**.

هذه معلومات التصنيف للاختبارات المتبقية عشان ما تحتاجين ترجعين تسألين عن كل واحد:

| الخانة       | Test Case 2       | Test Case 3       | Test Case 4       |
| ------------ | ----------------- | ----------------- | ----------------- |
| Name         | Kerberoasting     | Password Spraying | DCSync            |
| MITRE ID     | T1558.003         | T1110.003         | T1003.006         |
| Phase        | Credential Access | Credential Access | Credential Access |
| Organization | SRA               | SRA               | SRA               |
| Automation   | فاضي              | فاضي              | فاضي              |
| Defenses     | SIEM              | SIEM              | SIEM              |
| Outcome      | TBD               | TBD               | TBD               |

خلي الخانات الاختيارية الأخرى فاضية مؤقتاً، وسجلي النتائج بعد مراجعة أدلة كل اختبار.

**مهم:** الاختبار الأول وثقناه بناءً على نتائج Lab 4 السابقة. أما الاختبارات الثلاثة المتبقية، فلا نعتبرها مكتملة قبل التأكد من نتائجها الفعلية.










هذي الـ Descriptions لكل Test Case، بنفس أسلوب الاختبار الأول وبشكل بسيط وطبيعي. انسخي كل واحد في خانة Description الخاصة فيه.

### **Test Case 2 – Kerberoasting (T1558.003)**

The purpose of this test is to evaluate the detection capabilities of Elastic Security by monitoring suspicious Kerberos service ticket activities in the Active Directory environment.

### **Test Case 3 – Password Spraying (T1110.003)**

The purpose of this test is to identify suspicious authentication activities and verify whether multiple failed login attempts across different user accounts can be identified in Elastic Security.

### **Test Case 4 – DCSync (T1003.006)**

The purpose of this test is to evaluate whether suspicious Active Directory replication activities can be identified through Windows security logs and Elastic Security.

**بالنسبة لباقي الخانات في الاختبارات الثلاثة:**

- **Organizations:** SRA
- **References:** فاضي
- **Tags:** فاضي
- **Phase:** Credential Access
- **Red Team:** فاضي
- **Automation:** فاضي
- **Execution Context:** فاضي حالياً
- **Blue Team – Defenses:** SIEM
- **Metadata:** فاضي

بعدها اضغطي Save لكل اختبار.

خليت الـ Descriptions بصيغة توضح هدف الاختبار، بدون ما أدّعي أنه نجح أو تم اكتشافه، لأننا للحين ما راجعنا الأدلة الفعلية لكل واحد.

📸 بعد ما تخلصين الثلاثة، صوري جدول الـ Campaign وفيه الاختبارات الأربعة كلها.




📸 الصورة المهمة التالية تكون لما تظهر الاختبارات الأربعة مع بعض في جدول الـ Campaign. ما يحتاج تصورين كل خطوة إنشاء.
