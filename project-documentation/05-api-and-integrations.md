# API و یکپارچه‌سازی

قرارداد HTTP این نسخه پیشوند `/api/v1` دارد. بدنه JSON است. سقف بدنه `8mb` است. مسیرهای زیر از `backend/src/routes/index.js` همین SHA استخراج شده‌اند. ثبت route ملاک اجراست.

مقایسه با `backend/src/docs/openapi.yaml` روی همین SHA: ۷۴ مسیر در کد و ۵۸ مسیر در OpenAPI. فقط در OpenAPI و نه در کد: `/locations/history/delete`. حذف تاریخچه در کد `DELETE /locations/history` است. فقط در کد و نه در OpenAPI: `/admin/alerts`، `/admin/documents` و approve/reject، `/admin/falls`، `/admin/families`، `/admin/support` و reply، `/documents`، `/documents/mine`، `/evaluation/reference`، `/evaluation/summary`، `/evaluation/sus`، `/safe-zones/preview`، `/simulator/status`، `/sos/config`، `/support/messages`.

احراز هویت، مگر جایی که «عمومی» نوشته شده: `Authorization: Bearer`.

خطای پیش‌بینی‌شده این شکل را دارد: `{ "error": { "code", "message", "details?" } }`. کدها شامل `BAD_REQUEST`، `UNAUTHORIZED`، `FORBIDDEN`، `NOT_FOUND`، `CONFLICT`، `TOO_MANY_REQUESTS` و `INTERNAL_ERROR` هستند. JSON نامعتبر `INVALID_JSON` با وضعیت ۴۰۰ است. خطای ۵۰۰ در production فیلد `debug` ندارد.

ورود برای شماره ناموجود و رمز نادرست یک پیام دارد و حتی در حالت ناموجود یک bcrypt ساختگی اجرا می‌شود. تازه‌سازی توکن، توکن قبلی را باطل می‌کند. اگر `jti` معتبر باشد ولی هش توکن نخورد، همه نشست‌های آن کاربر باطل می‌شوند.

## عمومی و نشست

| روش | مسیر | نکته |
| --- | --- | --- |
| POST | `/auth/register` | نقش `primary` یا `guardian`، rate limit ورود |
| POST | `/auth/login` | |
| POST | `/auth/refresh` | |
| POST | `/auth/logout` | |
| POST | `/auth/logout-all` | auth |
| GET | `/auth/me` | auth |
| POST | `/auth/otp/request` | purpose سه‌تایی |
| POST | `/auth/otp/verify` | کد ۴ تا ۸ نویسه |
| GET | `/config/public` | بدون auth |

## سرپرستی و موقعیت

| روش | مسیر | گیت اضافه |
| --- | --- | --- |
| POST, GET | `/guardianships/invites` | auth؛ POST نرخ دعوت |
| DELETE | `/guardianships/invites/:id` | auth |
| POST | `/guardianships/redeem` | auth و نرخ دعوت |
| GET | `/guardianships` | auth |
| PATCH | `/guardianships/:id` | فقط permissions |
| DELETE | `/guardianships/:id` | auth |
| POST | `/locations/ping` | auth، verified، rate عمومی |
| POST | `/locations/batch` | همان، حداکثر ۲۰۰ نقطه |
| GET | `/locations/status` و `/watching` و `/current` | auth |
| GET | `/locations/history` | auth؛ برای دیگری مجوز `emergency`؛ پیش‌فرض ۲۰۰۰ و سقف ۵۰۰۰ نقطه |
| GET | `/locations/history/days` | auth و `view_location`؛ مجوز `emergency` جداگانه چک نمی‌شود |
| DELETE | `/locations/history` | auth؛ فقط تاریخچه خود کاربر؛ `from` و `to` اختیاری |
| PUT | `/locations/sharing` | `{ enabled: boolean }` |

## محدوده، هشدار، SOS، تنظیمات، دستگاه

| روش | مسیر | گیت اضافه |
| --- | --- | --- |
| GET, POST | `/safe-zones` | POST نیاز به verified |
| POST | `/safe-zones/preview` | auth |
| PATCH, DELETE | `/safe-zones/:id` | auth |
| GET | `/alerts` | فیلتر نوع باید عضو `ALL_ALERT_TYPES` باشد |
| POST | `/alerts/:id/read` و `/alerts/read-all` و `/alerts/:id/resolve` | auth |
| POST | `/sos` | verified و sosLimiter |
| GET | `/sos/contacts` و `/sos/config` و `/sos/active` | auth |
| GET, PATCH | `/settings` | auth |
| GET | `/config/client` | auth |
| POST, GET | `/devices` | auth |
| DELETE | `/devices/:id` | auth |

## شبیه‌ساز، ارزیابی، سقوط

| روش | مسیر | گیت |
| --- | --- | --- |
| GET | `/simulator/routes` و `/simulator/status` | auth |
| POST | `/simulator/start` | verified |
| POST | `/simulator/stop` و `/simulator/fall` | auth |
| POST, GET | `/evaluation/reference` | auth |
| GET, POST | `/evaluation/sus` | POST دقیقاً ۱۰ عدد |
| GET | `/evaluation/summary` | admin |
| POST | `/falls/detect` | verified و fallLimiter و ۱۴ ویژگی |
| POST | `/falls/report-missed` | auth |
| POST | `/falls/:id/feedback` | بازخورد سه‌حالتی |
| GET | `/falls` | auth |

## مدارک، پشتیبانی، admin

همه مسیرهای `/admin/*` هم `requireAuth` دارند و هم `requireAdmin`.

`GET/POST /documents` و `GET /documents/mine` برای کاربر واردشده است. تأیید و رد مدرک admin است. `GET/POST /support/messages` برای کاربر است. inbox و reply برای admin است.

فهرست admin: overview، families، alerts، falls، documents، users و عملیات suspend، activate، delete، role، devices و revoke، logs/requests، logs/audit، logs/purge، metrics، notifications/outbox و retry.

## خارج از `/api/v1`

| روش | مسیر | نقش |
| --- | --- | --- |
| GET | `/health` | سلامت پایگاه، اعلان، SMS، telemetry، تعداد کاربر Socket |
| GET | `/tiles/:z/:x/:y.png` | پروکسی کاشی، کش یک روز |
| GET | `/api/docs` | Swagger UI محلی، قبل از helmet. اگر YAML نخواند `503` با کد `DOCS_UNAVAILABLE` |
| GET | `/api/docs/openapi.yaml` و `/openapi.json` | همان مشخصات، عمومی |
| GET | هر مسیر بدون پسوند به‌جز `api` | `index.html` وب |

## Socket.IO

رویدادهای نام‌گذاری‌شده در `WS_EVENTS`: `location:update`، `alert:new`، `alert:read`، `sharing:changed`، `zone:state`، `presence`، `simulator:status`، `device:state`، `fall:detected`، `fall:resolved`.

`attachSocket` توکن را از `handshake.auth.token` می‌خواند، نه از query. نقش روی سوکت از claim توکن است، نه از خواندن تازه پایگاه که HTTP انجام می‌دهد. هر اتصال به اتاق `user:<id>` می‌پیوندد. رویداد `subscribe` فقط `{ ok, subjectId }` برمی‌گرداند و عضویت اتاق را عوض نمی‌کند. ارسال در `hub` به اتاق همان شناسه‌هاست، نه broadcast سراسری.

`ingestPing` اگر اشتراک روشن باشد بینندگان دارای `view_location` را به `location:update` اضافه می‌کند و خود کاربر را همیشه در گیرندگان می‌گذارد. اگر اشتراک خاموش باشد فهرست بینندگان خالی است. استثنای ناظر اصلی برای دیدن موقعیت مخفی در `getCurrentLocation` و تاریخچه است، نه در همین پخش زنده.

## کلاینت موبایل

رشته‌ها در `mobile/lib/core/network/api_endpoints.dart` نسبی‌اند و پیشوند در `AppConfig.apiUrl` است. این فایل مسیرهای نشست، سرپرستی، موقعیت، هشدار، SOS، محدوده، سقوط، تنظیمات و دستگاه را دارد. مسیرهای admin، مدارک، پشتیبانی، ارزیابی و `/sos/config` در همین فایل نیستند، هرچند سرور برخی از آن‌ها را دارد. مسیر `/locations/tracking` در routeهای این SHA نیست.
