# ماتریس شواهد

SHA همه ردیف‌ها: `08afb0ac9a2291838fbeae3365a4dae788894b17` روی `main`.

| ID | ادعا | فایل | وضعیت |
| --- | --- | --- | --- |
| E-001 | HEAD بعد از fetch برابر همین SHA است | git | SOURCE_CONFIRMED |
| E-002 | API زیر `/api/v1` و health و کاشی و SPA در `createApp` | `backend/src/app.js` | SOURCE_CONFIRMED |
| E-003 | فهرست مسیرها از `router.*` در routes | `backend/src/routes/index.js` | SOURCE_CONFIRMED |
| E-004 | نقش‌ها و مجوزها و انواع هشدار و رویداد سوکت | `backend/src/config/constants.js` | SOURCE_CONFIRMED |
| E-005 | سقوط هم critical است در حالی که کامنت فقط SOS را می‌گوید | همان، `ALERT_SEVERITY` | SOURCE_CONFIRMED |
| E-006 | پیش‌فرض پورت ۴۰۸۰، درایور پایگاه، راز dev-only، DEMO_MODE پیش‌فرض true | `backend/src/config/env.js` | SOURCE_CONFIRMED |
| E-007 | production فقط سه راز با پیشوند dev-only را رد می‌کند | `assertProductionSecrets` | SOURCE_CONFIRMED |
| E-008 | requireVerified برای ping، batch، ساخت محدوده، SOS، شروع شبیه‌ساز و falls/detect؛ admin و NODE_ENV=test معاف | `routes/index.js` و `auth.js` | SOURCE_CONFIRMED |
| E-009 | نقش از پایگاه با کش ۱۵ ثانیه | `backend/src/middleware/auth.js` | SOURCE_CONFIRMED |
| E-010 | هیسترزیس پیش‌فرض ۲۵ متر و debounce دو | `geofenceEngine.js` و `env.js` | SOURCE_CONFIRMED |
| E-011 | مدل sisfall-real، k=5، ۱۴۴۳ نقطه، آموزش 2026-10-02 | `model.json` | SOURCE_CONFIRMED |
| E-012 | قانون predict: هر دو رأی، یا حاشیه SVM بالای ۱، یا توافق KNN حداقل ۰٫۸ | `classifier.js` | SOURCE_CONFIRMED |
| E-013 | عدد حساسیت 0.9889 در سند ارزیابی مخزن است و اینجا دوباره حساب نشده | `docs/evaluation/results-and-limitations.md` | PARTIAL |
| E-014 | is_main_supervisor پیش‌فرض false و INSERT بازخرید آن را ست نمی‌کند | مهاجرت 009 و `guardianshipRepository.js` | SOURCE_CONFIRMED |
| E-015 | تب وب مدیر فقط forAdmin | `web/js/app.js` | SOURCE_CONFIRMED |
| E-016 | مسیرهای عمومی اپ شامل دسترس‌پذیری است | `mobile/lib/app/router.dart` | SOURCE_CONFIRMED |
| E-017 | اندپوینت موبایل ارزیابی و admin را ندارد | `api_endpoints.dart` | SOURCE_CONFIRMED |
| E-018 | Dockerfile پورت 4000 و بدون کپی web | `backend/Dockerfile` | SOURCE_CONFIRMED |
| E-019 | main با شاخه review جد مشترک ندارد | git merge-base | SOURCE_CONFIRMED |
| E-020 | npm test: ۲۱۲ پاس، ۶ شکست، خروج ۱ | اجرای همین محیط | TEST_FAILED برای ۶ مورد، TEST_PASSED برای ۲۱۲ مورد |
| E-021 | Flutter test اجرا نشد | محیط | NOT_VERIFIED |
| E-022 | OpenAPI مسیر `/locations/history/delete` دارد و کد `DELETE /locations/history` دارد. ۱۷ مسیر کد در OpenAPI نیست | مقایسه مسیرها | SOURCE_CONFIRMED |
| E-023 | سوکت توکن را از `handshake.auth` می‌گیرد و نقش را از claim توکن می‌گذارد. `subscribe` مجوز را چک نمی‌کند | `backend/src/realtime/socket.js` | SOURCE_CONFIRMED |
| E-024 | پخش زنده با اشتراک خاموش بیننده ندارد. خواندن جاری برای ناظر اصلی استثنا دارد | `locationService.js` | SOURCE_CONFIRMED |
| E-025 | تاریخچه غیر از خود شخص مجوز `emergency` می‌خواهد | `getHistory` | SOURCE_CONFIRMED |
| E-026 | SOS با اشتراک خاموش هم هشدار می‌سازد. کهنگی آخرین نقطه ۱۲۰ ثانیه است | `sosService.js` | SOURCE_CONFIRMED |
| E-027 | `falls/detect` فقط `primary` است و در سقوط مثبت همان‌جا `raiseAlert` می‌کند | `fallService.js` | SOURCE_CONFIRMED |
| E-028 | watchdog هر ۱۵ ثانیه و نه در `env.isTest` برای `start`؛ انتخاب ردیف با `alert_id IS NULL` | `fallWatchdog.js` و `fallEventRepository.js` | SOURCE_CONFIRMED |
| E-029 | دعوت ۶ رقمی و ۱۵ دقیقه‌ای است و فقط هش ذخیره می‌شود. ورود پیام یکسان دارد. تازه‌سازی توکن چرخشی است و ناهماهنگی هش همه نشست‌ها را باطل می‌کند. هشدار سقوط به admin فعال هم می‌رود. صف FCM حداکثر ۵ تلاش و تایمر ۲ ثانیه دارد. OTP سه دقیقه و پنج تلاش است. محدوده حداکثر ۲۰ عدد است | `authService.js`، `guardianshipService.js`، `alertService.js`، `notificationOutbox.js`، `otpService.js`، `safeZoneService.js` | SOURCE_CONFIRMED |
| E-030 | خطای API شیء `error` با `code` و `message` است. ۵۰۰ در production فیلد `debug` ندارد | `backend/src/middleware/error.js` | SOURCE_CONFIRMED |
| E-031 | اپ نقطه با دقت بدتر از ۱۵۰ متر را نمی‌فرستد. فیلتر فاصله ۱۰ متر است. صف محلی سقف ۵۰۰۰ و دسته ۲۰۰ دارد. پیش‌فرض API `http://10.0.2.2:4080` است | `tracking_controller.dart`، `location_queue.dart`، `app_config.dart` | SOURCE_CONFIRMED |
| E-032 | SOS اپ ۳ ثانیه شمارش لغو دارد. سقوط اپ هر ۲۰ میلی‌ثانیه نمونه می‌گیرد، پنجره ۱۵۰تایی است و پیش‌غربال `smvMax >= 2.3` دارد | `sos_button.dart`، `fall_detector_service.dart`، `fall_features.dart` | SOURCE_CONFIRMED |
| E-033 | مانیفست اندروید این SHA فقط اینترنت و دو مجوز مکان و cleartext دارد. Info.plist موقعیت، حرکت و پس‌زمینه را دارد | `AndroidManifest.xml`، `Info.plist` | SOURCE_CONFIRMED |
| E-034 | توقف طولانی اگر شکاف بیش از ۶ دقیقه باشد یا پنجره به ۹۵ درصد نرسد رد می‌شود. seed یک ناظر اصلی با مجوز اضطراری و یک مراقب بدون آن می‌سازد. نشست وب در `localStorage` با کلید `safestep.session` است | `stopDetector.js`، `seed.js`، `web/js/api.js`، `web/js/views/zones.js` | SOURCE_CONFIRMED |
| E-035 | ورود ناموفق ۱۰ بار در ۱۵ دقیقه است و `LOADTEST=1` محدودکننده‌ها را رد می‌کند. فهرست هشدار SOS و سقوط دیگری را بدون `emergency` حذف می‌کند ولی شمارنده‌ها را نه. شبیه‌ساز چهار مسیر نسبی دارد و پینگ را با `isSimulated` از `ingestPing` می‌فرستد | `rateLimit.js`، `alertService.js`، `simulatorService.js`، `web/js/views/auth.js`، `web/js/views/dashboard.js`، `web/js/realtime.js` | SOURCE_CONFIRMED |
| E-036 | اپ توکن را در secure storage نگه می‌دارد، ۴۰۱ را یک‌بار و تک‌مسیره تازه می‌کند، و خطای شبکه هنگام بازیابی نشست را خروج حساب نمی‌داند. سوکت فقط websocket است. گزارش سقوط دستی فقط برای `primary` هشدار می‌سازد | `token_store.dart`، `api_client.dart`، `auth_controller.dart`، `socket_client.dart`، `fallService.js` | SOURCE_CONFIRMED |
| E-037 | SOS اپ اول ۱٫۲ ثانیه نگه داشته می‌شود و بدون مراقب `emergency` شروع نمی‌شود. شمارش سقوط به `no_response` می‌رسد. لاگ درخواست UUID را پاک می‌کند و `/health` را نمی‌نویسد. نمونه دقت بالای ۳۰ متر در سنجش رد می‌شود | `sos_button.dart`، `fall_check_page.dart`، `requestLog.js`، `geo.js`، `web/js/views/admin.js` | SOURCE_CONFIRMED |
| E-038 | پینگ تکراری با `client_uuid` درج نمی‌شود و ردیف قبلی برمی‌گردد. فهرست روزها سقف ۳۰ دارد. حذف تاریخچه `DELETE` است. مرکز پیش‌فرض محدوده در اپ ۵۱٫۴۰۵۶ است و با خانه seed یکی نیست | `locationRepository.js`، `safeZoneRepository.js`، `supervisor_zones_page.dart`، `history_page.dart` | SOURCE_CONFIRMED |
| E-039 | ساخت کاربر و تنظیمات در یک تراکنش است. دستگاه با `install_id` یکتا می‌شود و ثبت دوباره ابطال را برمی‌دارد. صف اعلان با نمای ۲ به توان تلاش عقب می‌افتد. `purgeExpiredRefreshTokens` در راه‌اندازی صدا زده نمی‌شود. مدیر فقط از اسکریپت CLI ساخته یا ارتقا داده می‌شود | `userRepository.js`، `deviceRepository.js`، `outboxRepository.js`، `createAdmin.js`، `db/index.js` | SOURCE_CONFIRMED |
| E-040 | حذف کاربر نرم است و آخرین مدیر فعال حذف نمی‌شود. purge فقط `request_logs` و `location_telemetry` را پاک می‌کند. نقش admin و نوع `fall_detected` در مهاجرت ۰۰۲ به CHECK اضافه شده‌اند | `001_init.sql`، `002_phase1_admin_and_telemetry.sql`، `adminService.js`، `logRepository.js` | SOURCE_CONFIRMED |
| E-041 | نگاشت API هش رمز، توکن push و هش دعوت را برنمی‌گرداند و مشکل سلامت را فقط برای حساب تأییدشده می‌فرستد. نقشه اپ محدوده را فقط دایره می‌کشد و بدون مرکز یا شعاع آن را حذف می‌کند. همگام‌سازی دسترس‌پذیری تم و زبان را از سرور نمی‌گیرد | `mappers.js`، `zone_overlay.dart`، `accessibility_settings.dart`، `register_page.dart` | SOURCE_CONFIRMED |
| E-042 | `GET /config/client` آستانه سکون ۰٫۵ متر بر ثانیه و ۳۰۰ ثانیه را می‌دهد و اپ این مسیر را صدا نمی‌زند. ساخت محدوده برای دیگری فقط ناظر اصلی است. امتیاز SUS جمع تعدیل‌شده ضربدر ۲٫۵ است. لاگر مختصات را با نام کلید حذف می‌کند | `controllers/index.js`، `api_endpoints.dart`، `logRepository.js`، `logger.js`، `fa.dart` | SOURCE_CONFIRMED |
| E-043 | شش شکست `npm test` از دو جا می‌آید: UUID تست دستگاه variant نامعتبر است و بردار synthetic را مدل فعلی سقوط حساب نمی‌کند | `admin.integration.test.js`، `validate.js`، `fall.integration.test.js`، `classifier.js` | TEST_FAILED |
| E-044 | `train.js` برچسب `sisfall-real` نمی‌نویسد، ولی `model.json` همین برچسب، k=5، ۱۴۴۳ نقطه و lambda برابر ۰٫۱ را دارد. گزارش Markdown اسکریپت نوع داده را همیشه مصنوعی می‌نویسد. loadtest در این بررسی اجرا نشد | `train.js`، `model.json`، `loadtest.js`، `convert_sisfall.js` | SOURCE_CONFIRMED |
| E-045 | تب نقشه مدیر مختصات نشان نمی‌دهد و `GET /admin/families` را می‌خواند. مدل اپ اگر `verificationStatus` نباشد آن را `verified` می‌گیرد و تنظیمات سقوط را از JSON نمی‌خواند. بازخرید کد دوربین هم دارد | `main_nav.dart`، `admin_home_page.dart`، `auth_models.dart`، `redeem_page.dart` | SOURCE_CONFIRMED |
| E-046 | زبان وب در `safestep.lang` و تم در `safestep.theme` است. تم سیستم در صفحه روشن رسم می‌شود. زمان نسبی وب زیر یک دقیقه «هم‌اکنون» است و تاریخ اپ شمسیِ محلی است | `web/js/i18n.js`، `web/js/ui.js`، `web/js/format.js`، `jalali_format.dart` | SOURCE_CONFIRMED |
| E-047 | دستورهای `train:fall:real` و `train:fall:sisfall` به فایل‌هایی اشاره می‌کنند که در این SHA نیستند. هدف لمسی ۵۶ و دکمه SOS ۱۱۲ است. لرزش اضطراری تنظیم خاموش بودن لرزش را نادیده می‌گیرد | `backend/package.json`، `a11y.dart`، `app_spacing.dart`، `app_theme.dart` | SOURCE_CONFIRMED |
| E-048 | آزمون بار PostgreSQL اگر نشانی پایگاه نباشد با کد ۴ متوقف می‌شود. جدول ۲۴ سپتامبر ۲۰۲۶ در این بررسی تکرار نشد. تست دارت فقط نرمال‌سازی مبدأ سرور را دارد و اجرا نشد. کاهش حرکت مدت انیمیشن را صفر می‌کند | `loadtest-postgres.js`، `load-test-postgres-2026-09-24.md`، `widget_test.dart`، `app_motion.dart` | SOURCE_CONFIRMED |
| E-049 | `export-charts.js` به `dataset.csv` نیاز دارد و آن فایل در این SHA نیست. ردیف ۰٫۸۰ در `roc-sisfall-loo.csv` همان ۳۵۶ و ۱ و ۴ نثر ارزیابی است و leave-one-out روی پیش‌نمونه‌های ذخیره‌شده است | `export-charts.js`، `roc-sisfall-loo.csv`، `roc-threshold.csv`، `position-error.csv` | SOURCE_CONFIRMED |
| E-050 | تست geofence در اجرای `npm test` پاس شد و آستانه ۱۷۵ و ۱۲۵ را برای شعاع ۱۵۰ می‌خواهد. پیامک غیر از کاوه‌نگار و قاصدک به console می‌افتد. plist جهت افقی را دارد و `main.dart` فقط عمودی را می‌گذارد | `geofence.test.js`، `smsAdapter.js`، `Info.plist`، `main.dart` | SOURCE_CONFIRMED |
| E-051 | جمعه در زمان‌بندی روز ۵ است و پنجره `from` بعد از `to` از نیمه‌شب رد می‌شود. ماندگاری ۳ دقیقه‌ای در تست یکپارچه یک بار هشدار می‌دهد. نبود پینگ، قطع GPS حساب نمی‌شود. شناسه اندروید `com.example.safestep` است و release با کلید debug امضا می‌شود | `geofenceEngine.js`، `geofence.schedule.test.js`، `geofence.exit.dwell.test.js`، `stopDetector.js`، `build.gradle.kts` | SOURCE_CONFIRMED |
| E-052 | شش مسیر `requireVerified` در تست پاس‌شده هستند و admin معاف است. SOS یکپارچه فقط به دارنده `emergency` می‌رسد و اشتراک خاموش موقعیت را از خانواده مخفی می‌کند | `verification.gate.test.js`، `sos.integration.test.js`، `routes/index.js` | SOURCE_CONFIRMED |
| E-053 | درایور local صف نمی‌سازد. SOS صف FCM می‌سازد، UNREGISTERED توکن را پاک می‌کند، پنج شکست ردیف را abandoned می‌کند، و توکن تکراری از دستگاه قبلی برداشته می‌شود. پیش‌نمایش چندضلعی مساحت مثبت می‌دهد و محدوده بیرون پنجره زمان‌بندی هشدار همان محدوده را نمی‌سازد | `notification.outbox.test.js`، `safezones.integration.test.js` | SOURCE_CONFIRMED |
| E-054 | زوم کاشی حداکثر ۱۹ است و x و y باید کوچک‌تر از `2^z` باشند. صفحه اصلی CSP بدون `upgrade-insecure-requests` است. گوشه خالی چندضلعی L بیرون است. فاصله آزادی تا ونک در بازه ۸۷۰۰ تا ۹۶۰۰ متر است و `vectors.json` با استخراج‌کننده یکی است | `tileProxy.js`، `web.smoke.test.js`، `geofence.polygon.test.js`، `geo.test.js`، `fall.features.test.js` | SOURCE_CONFIRMED |
| E-055 | تست واحد دسته‌بند روی مدل تازه synthetic با seed ۷ پاس شد و F1 هر دو مدل حداقل ۰٫۹ است. همان بردار روی مدل دیسک سقوط نیست. ورود نرم اپ مقدار انیمیشن را از اول ۱ می‌گذارد و رقم فارسی فیلد هنگام تایپ لاتین می‌شود | `fall.classifier.test.js`، `animated_entrance.dart`، `app_text_field.dart`، `app_snackbar.dart`، `app_scaffold.dart`، `app_card.dart` | SOURCE_CONFIRMED |
| E-056 | ورود حساب معلق ۴۰۳ است. نقش آخرین مدیر ۴۰۹ می‌دهد و نقش از پایگاه خوانده می‌شود. جست‌وجوی `%` خالی است. `textScale` فقط ۰٫۸ تا ۲ است. سه تست دستگاه admin به‌خاطر UUID نامعتبر شکست خوردند | `authService.js`، `admin.integration.test.js`، `routes/index.js` | SOURCE_CONFIRMED |
| E-057 | Dockerfile پوشه `scripts` را کپی نمی‌کند در حالی که `classifier.js` آن را در import بالا دارد. `vectors.json` دو پرونده مصنوعی با پنجره ۱۵۰ و نرخ ۵۰ هرتز است. Gradle 9.3.1 و مخزن اول Aliyun است. رنگ خطر اپ از خطای فرم جداست | `Dockerfile`، `classifier.js`، `vectors.json`، `settings.gradle.kts`، `app_colors.dart`، `tokens.css` | SOURCE_CONFIRMED |
| E-058 | دکمه SOS وب در عرض زیر ۶۴۰ پیکسل ۱۱۲ می‌شود. توکن لمسی ۴۸ است و زبانه ناوبری ۴۰. فاصله حروف متن اپ صفر است. ترجمه تولیدشده با فایل arb یکی است | `web/css/app.css`، `tokens.css`، `app_typography.dart`، `app_localizations_fa.dart`، `app_fa.arb` | SOURCE_CONFIRMED |
| E-059 | شناسه iOS هم `com.example.safestep` است و هدف استقرار ۱۵٫۰ است. نسخه اپ `1.0.0+1` است. صفحه شروع iOS سفید و بدون متن است. تست `RunnerTests` خالی است | `project.pbxproj`، `pubspec.yaml`، `LaunchScreen.storyboard`، `RunnerTests.swift`، `launch_background.xml` | SOURCE_CONFIRMED |
