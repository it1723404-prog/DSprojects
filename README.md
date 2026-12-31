● توقع اداء الطلبة في اللغة البرتغالية 

المشكلة:
توقع الدرجة النهائية (G3)للطلبة باستخدام بياناتهم (سجلات المدرسة) لمعرفة العوامل التي تؤثر على اداء الطالب لتمكننا من مساعدتهم في رفع درجاتهم وتحسين ادائهم

Dataset:
المصدر UCI Machine Learning Repository
اسم مجموعة البيانات Student performance Dataset
الرابط http://archive.ics.uci.edu/dataset/320/student+performance
الترخيص (CC BY 4.0)
اسم الملف المستخدم student-por.csv
تتكون من عدد 33 عمود و649 صف (649,33) 

اهم النتائج:
مافيش قيم ناقصة
مافيش صفوف مكررة
كل الأعمدة النصية داخل النطاق الصحيح
في قيم شاذة في الاعمدة الرقمية باستخدام طريقة IQR
حولت الأعمدة النصية لأرقام باستخدام One-Hot Encoding
قارنت بين موديلين الانحدار الخطي Linear Regression كموديل أساسي، و Random Forest
افضل موديل: Linear Regression
افضل نتيجة R2: 0.86

كيف تشغل الNootbook:
1. افتح Google Colab
2. ارفع ملف student-por.csv أو اربط Google Drive
3. افتح ملف ipynb من هذا المستودع
4. اضغط Runtime -> Run All
