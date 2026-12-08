بناء ملف APK لتطبيق "عبد العزيز - القرآن"
==========================================

الطريقة 1 (بدون تثبيت أي برنامج): البناء على GitHub
-----------------------------------------------------
1) أنشئ حسابًا مجانيًا على github.com ثم أنشئ مستودعًا جديدًا (New repository) باسم quran-apk.
2) في صفحة المستودع اضغط "uploading an existing file" واسحب إليها كل محتويات هذا المجلد
   (ومنها المجلد المخفي .github والمجلد www والملفات package.json و capacitor.config.json).
   إذا لم يظهر المجلد المخفي: اضغط Add file ← Create new file واكتب الاسم
   .github/workflows/build-apk.yml والصق فيه محتوى الملف نفسه، ثم Commit.
3) افتح تبويب Actions ← Build APK ← Run workflow (أو يبدأ تلقائيًا بعد الرفع).
4) بعد 5-8 دقائق تظهر علامة صح خضراء. افتح التشغيل ونزّل من قسم Artifacts الملف
   abdulaziz-quran-apk (ملف zip فيه app-debug.apk).
5) انقل app-debug.apk إلى الهاتف وافتحه، وفعّل "التثبيت من مصادر غير معروفة" إذا طلب.

الطريقة 2: البناء على جهازك (يحتاج Android Studio)
-----------------------------------------------------
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android      ← ثم من Android Studio: Build > Build APK(s)

لتعديل البرنامج لاحقًا: عدّل www/index.html ثم أعد الرفع (الطريقة 1) أو نفّذ npx cap sync android.
