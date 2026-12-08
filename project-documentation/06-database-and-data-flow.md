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

شماره `003` و `004` و `008` جدول `CREATE TABLE` تازه در جست‌وجوی همین الگو نداشتند. آن فایل‌ها در درخت هستند و ممکن است ستون یا ایندکس اضافه کنند. این سند ادعای خالی بودن آن‌ها را نمی‌کند؛ فقط جدول تازه را از الگوی `CREATE TABLE` فهرست کرده است.

## رابطه اصلی

یک `users` چند دستگاه، تنظیم، پینگ، محدوده و هشدار دارد. `guardianships` دو کاربر را با مجوز و وضعیت `active` یا `revoked` وصل می‌کند. `zone_states` آخرین وضعیت داخل یا خارج را برای debounce نگه می‌دارد. `refresh_tokens` نشست را از توکن access جدا می‌کند. `notification_outbox` ارسال را از درخواست کاربر جدا می‌کند تا شکست FCM همان درخواست را ناکام نگذارد.

## جریان

پینگ به `location_pings` می‌رود. موتور محدوده `zone_states` را عوض می‌کند و در گذار، ردیف `alerts` می‌سازد. تحویل در `alert_deliveries` و در صورت صف، `notification_outbox` ثبت می‌شود. خواندن هشدار در `alert_reads` است.

مدرک هویتی در `identity_documents` است. در این SHA کلید جداگانه `IDENTITY_DATA_ENCRYPTION_KEY` در `env.js` نیست. رمزنگاری مدرک را نباید از شاخه دیگر به این نسخه نسبت داد.

نگه‌داری موقعیت در تنظیم کاربر فیلد `locationRetentionDays` را دارد، با بازه ۰ تا ۳۶۵۰ در schema مسیر settings. job زمان‌بند جدا در `server.js` برای پاک‌سازی روزانه در بخش راه‌اندازی که خوانده شد دیده نشد. وجود فیلد به معنی اجرای خودکار پاک‌سازی نیست.

داده نمونه seed رمز پیش‌فرض را از `SEED_DEFAULT_PASSWORD` می‌گیرد. مقدار پیش‌فرض کد یک رمز کوتاه توسعه است و برای production مناسب نیست.
