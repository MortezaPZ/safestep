# اعتبارسنجی

## تست موجود

`backend/package.json` اسکریپت `test` را به Vitest 5 با یک worker و بدون file parallelism وصل کرده است. ۱۷ فایل تست در `backend/tests/` هستند. موبایل یک فایل tracked دارد: `mobile/test/widget_test.dart`. آن تست Flutter در این محیط اجرا نشد، چون SDK فلاتر اینجا بررسی نشده است.

CI داخل `.github` در فهرست `git ls-files` این SHA دیده نشد.

## اجرای این بررسی

| مورد | مقدار |
| --- | --- |
| SHA | `08afb0ac9a2291838fbeae3365a4dae788894b17` |
| فرمان | `npm test` در `backend` بعد از `npm ci` |
| Node | v22.23.5 |
| سیستم | Linux همین محیط بررسی |
| مدت | ۱۱٫۸۵ ثانیه |
| کد خروج | ۱ |
| نتیجه | ۲۱۲ پاس، ۶ شکست، ۱۷ فایل تست، ۲ فایل شکست‌خورده |

شکست‌ها:

| فایل | نام تست | اختلاف دیده‌شده |
| --- | --- | --- |
| `tests/admin.integration.test.js` | ثبت دوباره دستگاه با همان installId | وضعیت `400` به‌جای `201` |
| همان | ابطال دستگاه | `devices.length` برابر ۰ |
| همان | لاگ حسابرسی | عمل `admin.device.revoke` در فهرست نبود |
| `tests/fall.integration.test.js` | تشخیص مثبت | `isFall` برابر false، وضعیت پاسخ ۲۰۱ |
| همان | watchdog | `raised` برابر ۰ |
| همان | شبیه‌ساز سقوط | `isFall` برابر false، وضعیت ۲۰۱ |

این شکست یعنی انتظار تست با رفتار همین اجرا یکی نبود. از آن نتیجه نمی‌شود که کل تشخیص سقوط یا کل پنل admin وجود ندارد. مسیرها در کد هستند. علت ریشه‌ای هر assertion در این سند باز نشده است.

۲۱۲ تست دیگر در همین اجرا پاس شدند، از جمله فایل‌های geofence، geo، OTP، safe zone، SOS، stop detector، tile proxy، verification gate، notification outbox و web smoke، چون فقط دو فایل در جمع شکست بودند.

## اجرا نشده

- اپ Flutter و `flutter test`
- ساخت IPA
- `npm run loadtest` و `loadtest:postgres`
- آموزش دوباره مدل
- باز کردن کنسول در مرورگر
- FCM و SMS واقعی

عددهای حساسیت و تأخیر در `docs/evaluation/results-and-limitations.md` خروجی تاریخی مخزن‌اند. این بررسی آن سناریو را تکرار نکرده است. متادیتای `model.json` با برچسب `sisfall-real` و تاریخ `2026-10-02T21:20:52.395Z` و ۱۴۴۳ نقطه KNN خوانده شد.
