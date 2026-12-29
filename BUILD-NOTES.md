# arrabli — نسخة الجوال (BUILD NOTES)

- Repo: https://github.com/amtv-player/arrabli (عام). أصل الإصدار: `arrabli.apk` (ثابت بهالاسم).
- رابط التحميل داخل التطبيق: https://github.com/amtv-player/arrabli/releases/latest/download/arrabli.apk
- فحص التحديث داخل التطبيق: GitHub API `/repos/amtv-player/arrabli/releases/latest` مقابل `BuildConfig.VERSION_NAME`.
- الإصدارات المنشورة: v1.0.0 (وضع المربع)، v1.1.0 (كل الشاشة)، v1.2.0 (كاميرا)، v1.2.1 (تصقيل الكاميرا).
- المصدر الكامل لكل إصدار داخل الـzip: `arrabli-1.2.1.zip` (أحدث نسخة).

## البناء
1. فكّ `arrabli-1.2.1.zip` في /tmp/app.
2. مفتاح التوقيع: `arrabli-keystore.jks` من المستودع الخاص `amtv-player/arrabli-private` (الاسم والكلمات في `KEY.txt` هناك). انسخه إلى `app/app.jks` أو عدّل `storeFile` في `app/build.gradle`.
3. `local.properties`: `sdk.dir=<Android SDK>`.
4. سلسلة الأدوات: JDK 17 (Temurin) + Gradle 8.7 + AGP 8.5.2 + compileSdk/targetSdk 34 + minSdk 24 + ML Kit text-recognition 16.0.1 (مدمج) + translate 17.0.3 + CameraX 1.3.4 + androidx.activity 1.8.2.
5. `gradle --no-daemon assembleRelease` → `app/build/outputs/apk/release/app-release.apk`.
6. ارفع الـAPK كأصل إصدار جديد باسم `arrabli.apk` بالضبط، والـtag = `v<versionName>`.

## ملاحظات
- CameraX بيجرّ kotlin-stdlib-jdk7/jdk8 1.6.21 وبيتعارض مع kotlin-stdlib 1.8.22؛ الحل موجود في `constraints` داخل `app/build.gradle`.
- الأوضاع: 0 مربع الترجمة، 1 كل الشاشة، 2 كاميرا (`CameraTranslateActivity`).
- ملاحظة أمنية: الإصدارات القديمة (1.1.0، 1.2.0، 1.2.1) تحتوي نسخة من المفتاح وكلمة السر داخل الـzip العام. اعتبر المفتاح عاماً؛ التفاصيل في `KEY.txt` بالمستودع الخاص.

## غير متحقَّق
ولا وضع انجرّب على جهاز حقيقي (ما في محاكي في بيئة البناء). المترجَم والموقّع موجود، والاختبار الحقيقي عند المستخدم.
