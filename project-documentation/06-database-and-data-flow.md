# داده

پایگاه تولیدی PostgreSQL است. اگر `DB_DRIVER` خالی باشد و `DATABASE_URL` نباشد، PGlite روی پوشه `backend/.pglite` یا در حافظه وقتی مقدار `memory` باشد استفاده می‌شود. schema محیط production را این سند با یک سرور زنده یکی نمی‌داند. آنچه هست، مهاجرت‌های همین درخت است.

## جدول‌ها

| مهاجرت | جدول تازه |
| --- | --- |
| `001_init.sql` | `users`، `user_settings`، `devices`، `guardianships`، `invite_codes`، `safe_zones`، `zone_states`، `location_pings`، `alerts`، `alert_reads`، `refresh_tokens` |
| `002_phase1_admin_and_telemetry.sql` | `request_logs`، `location_telemetry`، `alert_deliveries`، `audit_logs`، `notification_outbox`، `fall_events` |
| `005_phone_otp.sql` | `phone_otps` |
| `006_identity_documents.sql` | `identity_documents` |
| `007_position_error_and_sus.sql` | `location_references`، `sus_responses` |
| `009_support_health_supervisor.sql` | `support_messages` و ستون `is_main_supervisor` روی سرپرستی |

`003_phase2_geofence_and_notifications.sql` ستون‌های شکل، چندضلعی، زمان‌بندی، هشدار ورود و خروج و ماندگاری را به `safe_zones` اضافه می‌کند. `004_phase3_fall_detection.sql` حاشیه SVM، توافق KNN، بازخورد و `client_event_id` یکتا را به `fall_events` اضافه می‌کند و شمارش معکوس سقوط را روی تنظیمات می‌گذارد. `008_verification_gate.sql` وضعیت تأیید کاربر را اضافه می‌کند. این سه فایل جدول تازه با `CREATE TABLE` ندارند.

## رابطه اصلی

یک `users` چند دستگاه، تنظیم، پینگ، محدوده و هشدار دارد. `guardianships` دو کاربر را با مجوز و وضعیت `active` یا `revoked` وصل می‌کند. `zone_states` آخرین وضعیت داخل یا خارج را برای debounce نگه می‌دارد. `refresh_tokens` نشست را از توکن access جدا می‌کند. `notification_outbox` ارسال را از درخواست کاربر جدا می‌کند تا شکست FCM همان درخواست را ناکام نگذارد.

## جریان

پینگ به `location_pings` می‌رود. اگر `client_uuid` تکراری باشد درج انجام نمی‌شود و همان ردیف قبلی برمی‌گردد. موتور محدوده `zone_states` را عوض می‌کند و مهر ارزیابی می‌تواند زمان ثبت پینگ باشد. در گذار، ردیف `alerts` ساخته می‌شود. تحویل در `alert_deliveries` و در صورت صف، `notification_outbox` ثبت می‌شود. خواندن هشدار در `alert_reads` برای هر بیننده جداست. فهرست روزهای تاریخچه حداکثر ۳۰ گروه روزانه است.

ساخت کاربر و ردیف `user_settings` در یک تراکنش است. رنگ پیش‌فرض آواتار `#2F6FED` است. به‌روزرسانی تنظیمات با `COALESCE` است، پس مقدار null فیلد قبلی را پاک نمی‌کند. توکن refresh وقتی `revoked_at` تهی و `expires_at` نگذشته باشد فعال است. تابع `purgeExpiredRefreshTokens` ردیف‌هایی را پاک می‌کند که بیش از ۷ روز از انقضایشان گذشته باشد. در `backend/src` صدازننده‌ای برای این تابع پیدا نشد، پس نشست منقضی خودبه‌خود از جدول نمی‌رود.

دستگاه اگر `install_id` داشته باشد روی `(user_id, install_id)` وگرنه روی `(user_id, push_token)` به‌روز می‌شود. ثبت دوباره `revoked_at` را خالی می‌کند. همان `push_token` از دستگاه‌های دیگر پاک می‌شود. `touch` همه دستگاه‌های باطل‌نشده همان کاربر را با هم به‌روز می‌کند، نه فقط یک ردیف را.

صف اعلان در درایور `pg` با `FOR UPDATE SKIP LOCKED` ردیف برمی‌دارد. در PGlite این قفل نیست. شکست، تلاش بعدی را `30 * 2^(attempts-1)` ثانیه عقب می‌اندازد. سقف هر بار خواندن بین ۱ و ۲۰۰ است و پیش‌فرض ۵۰. OTP فقط `code_hash` را ذخیره می‌کند.

استخر `pg` حداکثر ۱۰ اتصال، بیکاری ۳۰ ثانیه و مهلت اتصال ۱۰ ثانیه دارد. `bigint` و `numeric` به عدد جاوااسکریپت تبدیل می‌شوند. تراکنش‌های PGlite پشت‌سرهم روی یک زنجیره اجرا می‌شوند تا `BEGIN` دو درخواست قاطی نشود. خطای کوئری ۲۰۰ نویسه اول SQL را لاگ می‌کند و پارامترها را نه. `/health` با `SELECT 1` تأخیر را می‌سنجد.

مهاجرت‌ها به ترتیب نام فایل، با الگوی `001_snake_case.sql`، هر کدام داخل یک تراکنش همراه درج `schema_migrations` اجرا می‌شوند. نام نامعتبر قبل از اجرا پرتاب می‌کند.

## قیدهای schema

نقش در `001` فقط `primary` و `guardian` است و `002` مقدار `admin` را به همان CHECK اضافه می‌کند. وضعیت حساب `active`، `suspended` یا `deleted` است. حذف مدیر، ردیف را پاک نمی‌کند: `status` برابر `deleted` و `deleted_at` پر می‌شود. فعال‌سازی دوباره `deleted_at` و دلیل تعلیق را خالی می‌کند. مدیر نمی‌تواند خودش را معلق یا حذف کند و آخرین مدیر فعال هم معلق، حذف، یا از نقش admin خارج نمی‌شود. تعلیق کش حساب را همان لحظه باطل می‌کند.

تلفن یکتا است. رابطه سرپرستی یکتا است و کاربر نمی‌تواند مراقب خودش باشد. مجوز پیش‌فرض رابطه و دعوت `view_location` و `receive_alerts` است. محدوده شعاع ۵۰ تا ۵۰۰۰ متر دارد و مرکز حتی بعد از اضافه شدن چندضلعی در schema همچنان `NOT NULL` است. شکل فقط `circle` یا `polygon` است. ماندگاری هشدار اگر باشد بین ۱ و ۱۴۴۰ دقیقه است. پینگ تطبیقی پیش‌فرض روشن است و بازه سکون پیش‌فرض ۱۲۰ ثانیه، بین ۳۰ و ۱۸۰۰ است. شمارش سقوط پیش‌فرض ۳۰ ثانیه و بین ۱۰ و ۱۲۰ است. منبع رویداد سقوط فقط `device`، `manual`، `simulator` یا `watchdog` است. نوع هشدار بعد از `002` شامل `fall_detected` هم هست. فهرست پیش‌فرض `alert_types` در `001` سقوط و ورود محدوده را ندارد.

`source` پینگ فقط `device`، `simulator` یا `import` است. ایندکس یکتای `(user_id, client_uuid)` و `(user_id, install_id)` هر دو جزئی‌اند و ردیف‌های تهی را شامل نمی‌شوند. مدرک فقط `pending`، `approved` یا `rejected` است و با حذف کاربر پاک می‌شود. هدف OTP فقط `register`، `login` یا `change_phone` است. پیام پشتیبانی فرستنده `user` یا `admin` دارد. وضعیت تأیید کاربر `unverified`، `pending`، `verified` یا `rejected` است و پیش‌فرض `unverified`. همان مهاجرت ۰۰۸ چهار شماره نمونه را `verified` می‌کند.

`purgeOlderThan` فقط `request_logs` و `location_telemetry` را پاک می‌کند. تاریخچه موقعیت، هشدار و audit در این تابع نیستند. کامنت مهاجرت ۰۰۲ می‌گوید در آن فاز مدل اجرا نمی‌شود. کد فعلی همین SHA طبقه‌بند سقوط را اجرا می‌کند و آن جمله تاریخی است.

مدرک هویتی در `identity_documents` است. در این SHA کلید جداگانه `IDENTITY_DATA_ENCRYPTION_KEY` در `env.js` نیست. رمزنگاری مدرک را نباید از شاخه دیگر به این نسخه نسبت داد.

نگه‌داری موقعیت در تنظیم کاربر فیلد `locationRetentionDays` را دارد، با بازه ۰ تا ۳۶۵۰ در schema مسیر settings. job زمان‌بند جدا در `server.js` برای پاک‌سازی روزانه در بخش راه‌اندازی که خوانده شد دیده نشد. وجود فیلد به معنی اجرای خودکار پاک‌سازی نیست.

داده نمونه seed رمز پیش‌فرض را از `SEED_DEFAULT_PASSWORD` می‌گیرد. مقدار پیش‌فرض کد یک رمز کوتاه توسعه است و برای production مناسب نیست.
