# پیکربندی و استقرار

محیط staging جدا در مخزن تعریف نشده است. «استقرار» یعنی Node 20 یا جدیدتر، فایل `.env` که commit نمی‌شود، و PostgreSQL وقتی داده باید بماند.

## متغیرها

همه از `backend/src/config/env.js` خوانده می‌شوند.

| نام | پیش‌فرض | اثر |
| --- | --- | --- |
| `NODE_ENV` | `development` | `production` چک راز را روشن می‌کند |
| `PORT` | `4080` | پورت listen |
| `WEB_ROOT` | `../web` | پوشه کنسول |
| `CORS_ORIGINS` | `http://localhost:4080` | فهرست جداشده با ویرگول |
| `DB_DRIVER` | خالی | `pg` یا `pglite`؛ وگرنه اگر URL باشد pg |
| `DATABASE_URL` | خالی | اتصال PostgreSQL |
| `PGLITE_DATA_DIR` | `./.pglite` | `memory` یعنی بدون فایل |
| `JWT_ACCESS_SECRET` | مقدار `dev-only-` | access |
| `JWT_REFRESH_SECRET` | مقدار `dev-only-` | refresh |
| `JWT_ACCESS_TTL` | `15m` | |
| `JWT_REFRESH_TTL` | `30d` | |
| `INVITE_CODE_PEPPER` | مقدار `dev-only-` | هش کد دعوت |
| `BCRYPT_ROUNDS` | `10` | |
| `PHONE_VERIFICATION_REQUIRED` | false | |
| `SMS_DRIVER` | `console` | |
| `SMS_API_KEY` | خالی | |
| `SMS_TEMPLATE` | `safestep-verify` | |
| `RATE_LIMIT_AUTH_MAX` | `10` | |
| `RATE_LIMIT_AUTH_WINDOW_MS` | `900000` | |
| `RATE_LIMIT_SOS_MAX` | `3` | |
| `RATE_LIMIT_SOS_WINDOW_MS` | `60000` | |
| `RATE_LIMIT_INVITE_MAX` | `20` | |
| `RATE_LIMIT_INVITE_WINDOW_MS` | `900000` | |
| `GEOFENCE_HYSTERESIS_M` | `25` | |
| `GEOFENCE_DEBOUNCE_COUNT` | `2` | |
| `GEOFENCE_COOLDOWN_SEC` | `60` | |
| `STOP_DETECT_DEFAULT_MINUTES` | `20` | |
| `STOP_DETECT_DEFAULT_RADIUS_M` | `40` | |
| `STOP_DETECT_MIN_PINGS` | `4` | |
| `GPS_LOST_AFTER_SEC` | `180` | |
| `NOTIFICATION_DRIVER` | `auto` | |
| `FCM_PROJECT_ID` | خالی | |
| `FCM_SERVICE_ACCOUNT_PATH` | خالی | |
| `FCM_SERVICE_ACCOUNT_JSON` | خالی | |
| `DEMO_MODE` | true | شبیه‌ساز |
| `SIMULATOR_TICK_MS` | `1500` | |
| `SEED_DEFAULT_PASSWORD` | رمز کوتاه توسعه | فقط seed |
| `CORS_ORIGINS` در `.env.example` | `localhost:4080` و `localhost:5173` | نمونه؛ کد پیش‌فرض فقط `4080` است |
| `SMS_DRIVER` در نمونه | `console`، و کامنت `kavenegar` و `ghasedak` | پیاده‌سازی در `smsAdapter.js` |

مقدار واقعی راز را اینجا تکرار نمی‌کنیم. در production سه راز JWT و pepper نباید با `dev-only-` بمانند.

## نصب محلی

```bash
cd backend
npm install
npm test
npm start
```

`npm start` همان `node src/server.js` است. سلامت: `http://localhost:4080/health`. کنسول: `http://localhost:4080/`.

مهاجرت در شروع سرور اجرا می‌شود. دستور جدا: `npm run migrate`. مدیر: `npm run create:admin`.

## Docker

شناسه اپ اندروید و iOS هر دو هنوز `com.example.safestep` است. نام نمایشی iOS در `Info.plist` برابر `Safestep` و نام بسته `safestep` است. نسخه در `pubspec.yaml` برابر `1.0.0+1` است و `publish_to` برابر `none` است. هدف استقرار iOS برابر ۱۵٫۰ است. هدف تست `RunnerTests` شناسه `com.example.safestep.RunnerTests` دارد و تنها متدش `testExample` خالی است. صفحه شروع iOS زمینه سفید دارد و متن ندارد. سه فایل `LaunchImage` هر سه PNG یک‌دریک و هم‌هش هستند، پس تصویر قابل‌دیدن همان زمینه سفید است. متادیتای storyboard اندازه ۱۶۸ در ۱۸۵ را نوشته، ولی فایل واقعی ۱ در ۱ پیکسل است. لوگوی `logo-hamghadam.jpg` در وب و اپ یک فایل JPEG پیش‌رونده ۱۲۵۴ در ۱۲۵۴ است. چهار وزن Vazirmatn به صورت TTF داخل مخزن است و از شبکه گرفته نمی‌شود. `pubspec.lock` نسخه حل‌شده را نگه می‌دارد، از جمله Riverpod `2.6.1`، go_router `14.8.1` و dio `5.11.1`. قید `pubspec.yaml` بازه است و با عدد قفل یکی نیست. `Main.storyboard` فقط `FlutterViewController` با زمینه سفید است. صفحه شروع اندروید روی API ۲۱ به بالا رنگ پس‌زمینه سیستم است و فایل قدیمی‌تر سفید است. تم شب پنجره اندروید سیاه و بدون نوار عنوان است. ساخت release اندروید با کلید debug امضا می‌شود. کامنت همان فایل Gradle می‌گوید این برای `flutter run --release` است و امضای انتشار جدا لازم است.

`backend/Dockerfile` از `node:22-alpine` است، `npm ci --omit=dev` را امتحان می‌کند، فقط `src` را کپی می‌کند، `PORT=4000` می‌گذارد و `EXPOSE 4000` دارد. کاربر `node` و `tini` استفاده می‌شود. وب و مهاجرت داده و `.env` داخل تصویر نیستند. برای دیدن کنسول باید `WEB_ROOT` به پوشه‌ای برسد که در تصویر وجود دارد، یا وب جدا سرو شود. این Dockerfile آن کپی را انجام نمی‌دهد. `.dockerignore` پوشه‌های `tests` و `.pglite` و فایل `.env` و هر `*.md` را هم کنار می‌گذارد. `classifier.js` در بالای فایل `scripts/falls/generate_synthetic.js` را import می‌کند و Dockerfile آن پوشه را کپی نمی‌کند. این تصویر در این بررسی ساخته نشد؛ با همین Dockerfile ماژول دسته‌بند داخل تصویر به آن فایل نمی‌رسد. مدل `model.json` کنار خودِ `classifier.js` است و چون زیر `src` است کپی می‌شود. `vectors.json` زیر `data/falls` است و کپی نمی‌شود.

Gradle اندروید نسخه `9.3.1` است، افزونه Android `9.1.0` و Kotlin `2.4.0`. مخزن اول Aliyun است و بعد از آن Google و Maven Central. حافظه Gradle دو گیگابایت است و daemon خاموش است. مانیفست debug و profile فقط مجوز `INTERNET` را اضافه می‌کنند. `SceneDelegate` خالی و زیرکلاس `FlutterSceneDelegate` است.

## PostgreSQL

راهنمای `docs/deployment-postgres.md` ساخت role و database و `DB_DRIVER=pg` را می‌گوید. خود آن فایل استقرار را اجرا نمی‌کند. اختلاف آن با کد درباره رد شدن راز کوتاه در [`07-security-and-access.md`](07-security-and-access.md) است.

## بازگشت

داده در PostgreSQL است. برگرداندن کد به یک commit قدیمی جدول‌های جدید را پاک نمی‌کند. مهاجرت پایین‌رو در فهرست اسکریپت‌های `package.json` نیست. پشتیبان پایگاه کار بهره‌بردار است و اسکریپت backup در این SHA دیده نشد.

اپ موبایل نسخه `1.0.0+1` است. نشانی پیش‌فرض API برابر `http://10.0.2.2:4080` است تا شبیه‌ساز اندروید به میزبان برسد. روی گوشی واقعی باید `API_BASE_URL` با `--dart-define` به IP همان شبکه داده شود. مهلت اتصال ۱۲ ثانیه و دریافت ۱۵ ثانیه است. SOS هشت ثانیه مهلت دارد. ساخت IPA در این محیط انجام نشده است.
