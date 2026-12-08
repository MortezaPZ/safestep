# گزارش اقدامات

مخزن هدف از `gemopt` به `MortezaPZ/safestep` اصلاح شد. تحلیل gemopt در این بسته استفاده نشده است.

1. `git clone` و `git fetch origin main`.
2. مقایسه ریشه شاخه‌ها. نسخه هدف روی آخرین commit شاخه پیش‌فرض ثابت شد، نه روی شاخه جدیدترِ بی‌ارتباط.
3. خواندن `app.js`، `env.js`، `constants.js`، `routes/index.js`، `auth.js`، موتور geofence، classifier، متادیتای مدل، Dockerfile، تب‌های وب، روتر Flutter و اندپوینت‌های اپ.
4. `npm ci` و `npm test` در `backend` با Node v22.23.5. نتیجه در فصل ۱۲.
5. نوشتن فصل‌های ۰ تا ۱۳، نمودارها، ledger و ماتریس.
6. سورس اجرایی edit نشد.
7. خواندن نماهای وب کاربر، شبیه‌ساز، محدودیت نرخ، JWT و فیلتر فهرست هشدار. ledger به ۷۸ reviewed و ۲۳۱ partial رسید.
8. خواندن ورود، جفت‌شدن، سوکت، مبدأ سرور و تنظیمات اپ. ledger به ۹۸ reviewed و ۲۱۱ partial رسید.
9. خواندن خانه اپ، نگه داشتن SOS، صفحه سقوط، لاگ درخواست و تب‌های admin. ledger به ۱۰۹ reviewed و ۲۰۰ partial رسید.
10. خواندن درج پینگ، محدوده، تاریخچه و نقشه اپ. ledger به ۱۱۸ reviewed و ۱۹۱ partial رسید.
11. خواندن کاربر، دستگاه، OTP، صف اعلان، مهاجرت و ساخت مدیر. ledger به ۱۲۶ reviewed و ۱۸۳ partial رسید.
12. خواندن قیدهای schema، حذف نرم حساب و دامنه purge. ledger به ۱۳۴ reviewed و ۱۷۵ partial رسید. کش تعلیق در همان فرایند باطل می‌شود.
13. خواندن نگاشت API، رسم محدوده اپ، ثبت‌نام و دسترس‌پذیری محلی. ledger به ۱۴۲ reviewed و ۱۶۷ partial رسید.
14. خواندن پیکربندی کلاینت، ساخت محدوده برای دیگری، امتیاز SUS و لاگر. ledger به ۱۴۶ reviewed و ۱۶۳ partial رسید. اپ `GET /config/client` را صدا نمی‌زند.
15. علت شش شکست تست باز شد: UUID دستگاه variant نامعتبر است و بردار synthetic را مدل سقوط حساب نمی‌کند. ledger به ۱۴۷ reviewed و ۱۶۲ partial رسید.
16. خواندن `train.js`، تبدیل SisFall و `loadtest.js` بدون اجرای آن‌ها. مدل دیسک برچسب `sisfall-real` دارد و اسکریپت فعلی این رشته را نمی‌نویسد. ledger به ۱۵۱ reviewed و ۱۵۸ partial رسید.
17. خواندن نوار پایین، دعوت، بازخرید و مدل کاربر اپ. تب نقشه مدیر مختصات ندارد. ledger به ۱۵۶ reviewed و ۱۵۳ partial رسید.
18. خواندن قالب تاریخ وب و شمسی اپ و کلیدهای `safestep.lang` و `safestep.theme`. ledger به ۱۶۲ reviewed و ۱۴۷ partial رسید.
19. مقابله `docs/phase3` و `package.json` با درخت فایل. `train_real.js` و `train_sisfall.js` در این SHA نیستند. ledger به ۱۶۹ reviewed و ۱۴۰ partial رسید.
20. خواندن `loadtest-postgres.js` و تست دارت بدون اجرا. جدول ۲۴ سپتامبر ۲۰۲۶ تکرار نشد. ledger به ۱۷۳ reviewed و ۱۳۶ partial رسید.
21. خواندن `export-charts.js` و CSVهای ارزیابی بدون اجرای دوباره. `dataset.csv` در درخت نیست. ردیف ۰٫۸۰ همان عدد نثر را دارد. ledger به ۱۸۱ reviewed و ۱۲۸ partial رسید.
22. خواندن تست geofence، آداپتور پیامک و ورودی اندروید و iOS. ledger به ۱۸۶ reviewed و ۱۲۳ partial رسید.
23. خواندن زمان‌بندی محدوده، تست ماندگاری و `detectGpsLost(null)`. شناسه اندروید `com.example.safestep` است. ledger به ۱۹۰ reviewed و ۱۱۹ partial رسید.
24. خواندن تست یکپارچه SOS، قفل مدارک و OTP. ledger به ۱۹۵ reviewed و ۱۱۴ partial رسید.
25. خواندن تست صف FCM و محدوده چندضلعی. ledger به ۱۹۷ reviewed و ۱۱۲ partial رسید.
26. خواندن تست کاشی، دود وب، هندسه و ویژگی سقوط. ledger به ۲۰۲ reviewed و ۱۰۷ partial رسید.
27. خواندن تست واحد دسته‌بند و ویجت‌های پوسته اپ. ledger به ۲۰۹ reviewed و ۱۰۰ partial رسید. تست یکپارچه سقوط روی مدل دیسک شکست خورده است و پاس گزارش نشد.
28. خواندن تست admin. ورود حساب معلق ۴۰۳ است و کامنت «می‌تواند وارد شود» با `authService` یکی نیست. ledger به ۲۱۰ reviewed و ۹۹ partial رسید.
29. خواندن Dockerfile در برابر import دسته‌بند، `vectors.json`، Gradle و رنگ‌ها. ledger به ۲۲۳ reviewed و ۸۶ partial رسید. تصویر Docker ساخته نشد.
30. خواندن stylesheet وب، تایپوگرافی و ترجمه تولیدشده. ledger به ۲۳۱ reviewed و ۷۸ partial رسید.
31. خواندن شناسه iOS، صفحه شروع و تست خالی Runner. ledger به ۲۴۲ reviewed و ۶۷ partial رسید.
32. خواندن READMEها و طرح Xcode. `train:fall` بدون CSV برای هر کلاس ۲۰۰۰ نمونه می‌سازد. ledger به ۲۷۱ reviewed و ۳۸ partial رسید.
33. شناسایی آیکون، لوگو و فونت و خواندن `pubspec.lock`. LaunchImage یک PNG یک‌دریک است. ledger به ۳۰۹ reviewed، ۰ partial و ۱۳ excluded رسید. vendor همچنان excluded است.

PDF با فونت Vazir، اگر در همین پوشه باشد، بعد از این متن ساخته شده است.
