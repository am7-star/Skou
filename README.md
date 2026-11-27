# استوديو بوابة سكورة – مشروع تطبيق أندرويد

هذا مشروع Android Studio يغلّف محرر بوابة سكورة داخل تطبيق أندرويد:
- اختيار صور PNG من الهاتف.
- تحرير التصميم داخل التطبيق.
- حفظ التصميم النهائي PNG في تطبيق الصور ضمن Pictures/Boabat Skoura.
- لا يحتاج إلى اتصال بالإنترنت أثناء الاستخدام.

## إنشاء APK
1. فك ضغط الملف.
2. افتح مجلد `BoabatSkouraAndroid` بواسطة Android Studio.
3. انتظر مزامنة Gradle وتنزيل مكونات Android المطلوبة.
4. من القائمة اختر Build ثم Build Bundle(s) / APK(s) ثم Build APK(s).
5. ستجد ملف APK داخل `app/build/outputs/apk/debug/`.
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:allowBackup="true"
        android:label="استوديو بوابة سكورة"
        android:supportsRtl="true"
        android:theme="@android:style/Theme.Material.Light.NoActionBar"
        android:usesCleartextTraffic="false">
        <activity
            android:name=".MainActivity"
            android:configChanges="orientation|screenSize|keyboardHidden"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
## ملاحظة
هذا مشروع المصدر الجاهز للبناء، وليس ملف APK موقّعاً جاهزاً للتثبيت. يلزم Android Studio أو بيئة بناء أندرويد لإنتاج APK.