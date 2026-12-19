# Velora – برنامج الفواتير (مع قاعدة بيانات)

## 1) إنشاء مشروع Firebase
1. ادخل console.firebase.google.com واضغط Add project وسمّيه (مثلاً velora-invoice). Google Analytics مش لازم.
2. من القائمة: Build ← Firestore Database ← Create database ← اختار Production mode وأقرب منطقة ← Enable.
3. Build ← Authentication ← Get started ← Sign-in method ← Email/Password ← Enable ← Save.
4. Authentication ← Users ← Add user: اكتب إيميلك وكلمة سر. ده حسابك اللي هتدخل بيه البرنامج.
5. (مهم) Authentication ← Settings ← User actions: اقفل Enable create (sign-up).
6. Firestore Database ← Rules: امسح اللي موجود والصق محتوى firestore.rules بعد ما تغيّر YOUR_EMAIL@example.com لإيميلك، ثم Publish.
7. Project settings (علامة الترس) ← Your apps ← أيقونة الويب </> ← سجّل التطبيق (من غير Hosting) ← انسخ الـ firebaseConfig.
8. افتح firebase-config.js والصق القيم فيه (apiKey وباقيهم).

## 2) الرفع (GitHub Pages)
1. ارفع كل الملفات في Repository جديد (في الجذر).
2. Settings ← Pages ← Branch: main ، Folder: / (root) ← Save.
3. بعد دقيقة افتح الرابط.
4. لازم تضيف نطاق الموقع في Firebase: Authentication ← Settings ← Authorized domains ← Add domain: `اسمك.github.io`

## 2-ب) الرفع (Firebase Hosting)
1. `npm i -g firebase-tools` ثم `firebase login`
2. جوه المجلد: `firebase init hosting` (public = `.` ، ارفض single-page app ، ارفض الكتابة فوق index.html)
3. `firebase deploy --only hosting`

## 3) التثبيت على الموبايل
- أندرويد (Chrome): اضغط «تثبيت التطبيق» أعلى الصفحة.
- آيفون (Safari): المشاركة ← «إضافة إلى الشاشة الرئيسية».

## ملاحظات
- أول مرة تدخل: الأصناف والفواتير اللي على الجهاز بتترفع تلقائياً للسحابة.
- الشغل بيكمل بدون نت وبيتزامن لما النت يرجع.
- بعد أي تعديل في index.html غيّر velora-v2 في sw.js لرقم أعلى.
