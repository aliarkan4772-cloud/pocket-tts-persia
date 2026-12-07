# راهنمای بیلد — کتاب صوتی فارسی (Pocket-TTS v2) — نسخه v5

## مهم: این پروژه gradle wrapper ندارد

پوشه‌های `gradlew` و `gradle/wrapper/` در این پروژه **وجود ندارند**. پس دستور `./gradlew assembleDebug`
کار نمی‌کند. دو راه درست:

### راه ۱ — Android Studio (ساده‌ترین)

1. ZIP را باز کنید.
2. Android Studio → **Open** → پوشه `PocketTTSPersianStage1` را انتخاب کنید.
3. Android Studio خودش Gradle wrapper را می‌سازد و Sync می‌کند (چند دقیقه، نیاز به اینترنت).
4. **Build → Build Bundle(s) / APK(s) → Build APK(s)**
5. خروجی: `app/build/outputs/apk/debug/app-debug.apk`

### راه ۲ — خط فرمان با Gradle نصب‌شده

نیازمندی‌ها: **JDK 17** و **Android SDK** با `platforms;android-35` و `build-tools;35.0.0`.

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
echo "sdk.dir=$ANDROID_HOME" > local.properties

gradle assembleDebug
```

اگر Gradle نصب نیست، اول wrapper را بسازید:

```bash
gradle wrapper --gradle-version 8.7
./gradlew assembleDebug
```

### راه ۳ — GitHub Actions (بدون نصب چیزی روی سیستم خودتان)

فایل `.github/workflows/build-apk.yml` از قبل در پروژه هست و از `gradle/actions/setup-gradle`
با نسخه ۸.۷ استفاده می‌کند، پس به wrapper نیاز ندارد.

1. یک ریپازیتوری در GitHub بسازید.
2. کل پوشه `PocketTTSPersianStage1` را push کنید (شاخه `main`).
3. تب **Actions** → workflow «Build PocketTTS Stage1 APK» → **Run workflow**.
4. بعد از پایان، از بخش **Artifacts** فایل `PocketTTS-Persian-Stage1-APK` را دانلود کنید.

## مدل‌ها

موتور آفلاین Pocket-TTS v2 به فایل‌های مدل روی حافظه گوشی نیاز دارد
(پیش‌فرض: `/sdcard/PocketTTS/model`). این فایل‌ها داخل ZIP نیستند.
مسیر را از داخل اپ — کارت «پوشه مدل و وضعیت موتور» — انتخاب کنید و مجوز دسترسی فایل‌ها را بدهید.

## نسخه

`versionName = "1.0.0-stage1"` — `minSdk 26` — `targetSdk 35` — `compileSdk 35`
