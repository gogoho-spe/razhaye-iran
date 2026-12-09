رازهای ایران باستان — پروژه اندروید

این پروژه یک پوسته Android WebView برای بازی HTML/JavaScript شماست.

ساخت APK:
1) Android Studio را نصب کنید.
2) پوشه RazhayeIran را در Android Studio باز کنید.
3) اجازه دهید Gradle Sync کامل شود و SDK 35 نصب شود.
4) از منوی Build گزینه Build Bundle(s) / APK(s) > Build APK(s) را انتخاب کنید.
5) فایل خروجی معمولاً در app/build/outputs/apk/debug/app-debug.apk قرار می‌گیرد.

نکته‌ها:
- برای دریافت فونت وزیرمتن و تصاویر آثار، اتصال اینترنت لازم است.
- مجوز اینترنت در Manifest اضافه شده است.
- حداقل نسخه اندروید: Android 6.0 (API 23).
- برای انتشار عمومی باید نسخه release را با کلید امضای اختصاصی امضا کنید.

توجه: در محیط فعلی Android SDK و ابزار Gradle نصب نیست؛ بنابراین فایل APK باینری در اینجا ساخته نشده است. سورس کامل پروژه آماده باز شدن و Build در Android Studio است.

ساخت خودکار APK با GitHub (بدون نصب Android Studio روی کامپیوتر):
1) فایل ZIP را از حالت فشرده خارج کنید و محتویات پروژه را در یک مخزن GitHub بارگذاری کنید.
2) وارد بخش Actions مخزن شوید و گردش‌کار Build Android APK را اجرا کنید.
3) پس از پایان موفق، از بخش Artifacts فایل razhaye-iran-debug-apk را دریافت کنید.
