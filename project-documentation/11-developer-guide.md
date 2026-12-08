# راهنمای توسعه‌دهنده

## درخت

```text
backend/src/server.js      شروع فرایند
backend/src/app.js         Express، health، کاشی، استاتیک وب
backend/src/routes/index.js
backend/src/services/      محدوده، سقوط، SOS، اعلان، شبیه‌ساز
backend/src/db/migrations  001 تا 009
backend/src/docs/openapi.yaml
web/js/app.js              تب و نقش
mobile/lib/app/router.dart
mobile/lib/core/network/api_endpoints.dart
docs/                      استقرار و ارزیابی
```

تست backend با Vitest 5 است: `npm test` در پوشه `backend`. اسکریپت، worker را یکی می‌کند و file parallelism را خاموش می‌کند. timeout هوک ۳۰ ثانیه است.

تست موبایل tracked در این SHA: `mobile/test/widget_test.dart`.

## قرارداد افزودن endpoint

1. مسیر را در `routes/index.js` با Zod و در صورت نیاز `requireAuth` ثبت کنید.
2. اگر قابلیت مراقبتی است، تصمیم بگیرید `requireVerified` لازم است یا نه. admin از آن رد می‌شود و محیط `test` هم رد می‌شود.
3. رشته را در `api_endpoints.dart` هم بگذارید اگر اپ صدا می‌زند.
4. OpenAPI را با route یکی کنید. امروز این بررسی تطبیق کامل OpenAPI را تمام نکرده است.
5. رویداد Socket را اگر به UI می‌رسد در `WS_EVENTS` بنویسید تا نام بین سه بخش یکی بماند.

## مدل سقوط

ورودی همیشه ۱۴ عدد است. تغییر طول آرایه، route را می‌شکند. `model.json` را با اسکریپت آموزش عوض کنید و متادیتای `trainedAt` و `datasetKind` را بعد از تولید چک کنید.inference از `dataset.csv` مصنوعی استفاده نمی‌کند. سند ارزیابی می‌گوید ROC آن فایل حدود شانس است.

## تست

تست یکپارچه باید بدون پورت بالا بیاید، چون `createApp` از `listen` جداست. پایگاه تست معمولاً PGlite در حافظه است. این الگو را با وصل کردن تست به PostgreSQL مشترک نشکنید.

## ابزار و فایل نادیده‌گرفته

READMEهای پوشه‌ها فهرست هستند. ادعای `backend/data/falls/README.md` که پیکره SisFall و MobiAct و UP-Fall در مخزن نیست با درخت همین SHA یکی است. README خانه اپ از «supervisor» حرف می‌زند؛ در کد این یک صفحه برای ناظر اصلی است، نه نقش چهارم. پوشه `push/` اعلان محلی است. `.gitignore` اندروید `key.properties` و فایل‌های `keystore` و `jks` را کنار می‌گذارد. طرح Xcode اجرا را با پیکربندی Debug بالا می‌آورد، بایگانی را Release می‌سازد، و شبیه‌سازی مکان Xcode را روشن گذاشته است. این سوئیچ دیباگر است و با شبیه‌ساز مسیر SafeStep یکی نیست.

`.metadata` اپ revision پایدار `d3b14c876900e553bc736ca19295fc09e3853e8e` را ثبت کرده است. این رشته شماره نسخه Flutter نیست. `.gitignore` ریشه `.env` و `*.apk` را کنار می‌گذارد. `.gitignore` بک‌اند فقط `node_modules/` است. تحلیل‌گر دارت پوشه‌های `build`، `android` و `ios` را از بررسی کنار می‌گذارد.

## شاخه دیگر را به main قاطی نکنید

`main` و شاخه `bugfix/client-review-86-90-2026-11-13` ریشه جدا دارند. فایلی که فقط در آن شاخه است، از جمله `deployment/` و مهاجرت‌های بالاتر از 009، در این درخت نیست. اگر آن خط را ادغام می‌کنید، اول تعارض schema و مسیر را روی یک SHA تازه مستند کنید.

## سبک

پیام خطای کاربر فارسی است. شناسه مسیر و نقش انگلیسی می‌ماند. کامنت‌های زیادی فارسی‌اند. هنگام تغییر، رشته‌ای که اپراتور می‌بیند را فارسی نگه دارید.
