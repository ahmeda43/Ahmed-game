# تطبيق أندرويد للعبة Fabulous Kleicha

هذا المشروع يغلّف رابط اللعبة (`https://fabulous-kleicha-b579e9.netlify.app/`) داخل تطبيق أندرويد بوضع ملء الشاشة (WebView).

## طريقة استخراج ملف APK

### الطريقة الأولى: بدون تثبيت برامج (عبر GitHub Actions)
1. أنشئ مستودعاً (Repository) جديداً على GitHub وارفع هذه الملفات إليه.
2. انتقل إلى تبويب **Actions** في المستودع.
3. سيبدأ البناء تلقائياً (أو اضغط **Run workflow**).
4. بعد انتهاء البناء، حمّل ملف `FabulousKleicha-debug-apk` من قسم **Artifacts** وثبّت ملف `.apk` على هاتفك.

### الطريقة الثانية: عبر Android Studio
1. افتح هذا المجلد في **Android Studio**.
2. انتظر حتى ينتهي Gradle Sync.
3. من القائمة العلوية اختر **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. ستجد ملف `app-debug.apk` جاهزاً للتثبيت.
