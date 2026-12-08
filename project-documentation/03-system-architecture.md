# معماری

تصمیم‌ها از کد همین SHA خوانده شده‌اند. فایل ADR جدا در مخزن نیست. جمله‌های «استنباط از وضعیت فعلی» علت کسب‌وکار ثبت‌شده‌ای غیر از کامنت کد ندارند.

نمودارها در [`diagrams/`](diagrams/). رندر تصویری Mermaid در ساخت Markdown انجام نشده است. PDF، اگر ساخته شود، شکل چاپی همان رابطه‌ها را دارد.

## زمینه

```mermaid
flowchart LR
  person["کاربر اصلی"]
  guardian["مراقب"]
  admin["مدیر"]
  api["SafeStep API"]
  db["PostgreSQL یا PGlite"]
  person --> api
  guardian --> api
  admin --> api
  api --> db
```

عنوان: زمینه. محدوده: `main` در `08afb0ac`. جهت پیکان از کنشگر به سیستم است.

## ظرف اجرا

`server.js` راز تولید را چک می‌کند، به پایگاه وصل می‌شود، مهاجرت را اجرا می‌کند، HTTP و Socket.IO را بالا می‌آورد، سپس صف اعلان و watchdog سقوط را شروع می‌کند. `createApp` در `app.js` جداست تا تست بدون شنیدن پورت، همان اپ را صدا بزند.

کاشی نقشه از سرور پروکسی می‌شود تا مرورگر مستقیم به سرور کاشی وابسته نباشد. CSP تصویر را به `'self'` و `data:` محدود کرده است.

## اجزا

| جزء | مسیر | کار |
| --- | --- | --- |
| مسیرها | `backend/src/routes/index.js` | ثبت endpoint، Zod، rate limit، auth |
| محدوده | `services/geofenceEngine.js` | هیسترزیس و debounce |
| سقوط | `services/fallDetection/classifier.js` | SVM و KNN روی `model.json` |
| اعلان | `services/notificationOutbox.js` و `notificationAdapter.js` | صف و FCM یا حالت داخلی |
| SMS | `services/smsAdapter.js` | پیش‌فرض `console` |
| وب | `web/js/app.js` | تب‌ها بر اساس نقش |
| اپ | `mobile/lib/app/router.dart` | redirect یک‌جا بر اساس ورود و نقش |

## جریان موقعیت

1. اپ با Bearer توکن `POST /api/v1/locations/ping` یا `/locations/batch` را می‌زند.
2. `requireAuth` و `requireVerified` اعمال می‌شود.
3. نقطه ذخیره می‌شود و موتور محدوده و توقف روی آن کار می‌کنند.
4. اگر رابطه و مجوز اجازه دهد، رویداد `location:update` از Socket.IO به مراقب می‌رود.

دسته آفلاین حداکثر ۲۰۰ نقطه در هر درخواست است. سقف JSON اپ `8mb` است. کامنت بالای route از سقف ۲۵۶ کیلوبایت حرف می‌زند؛ مقدار اعمال‌شده در `express.json` همان `8mb` است.

## شکست

| وضعیت | رفتار |
| --- | --- |
| پایگاه در `/health` ناسالم | `503` و کد `DB_UNAVAILABLE`. جزئیات خطا فقط خارج از production |
| مبدأ CORS نامجاز | خطای CORS از تابع origin |
| حساب معلق | `403` |
| حساب حذف‌شده | `401` |
| مدرک تأیید نشده روی مسیر gated | `403` با متن تأیید مدارک |
| کاشی نامعتبر | `400`. خطای بالادست کاشی `502` |
| راز `dev-only-` در production | فرایند پیش از listen پرتاب می‌کند |

## استقرار

یک فرایند Node هم API است و هم میزبان فایل‌های وب. اپ موبایل جدا نصب می‌شود و به همان مبدأ وصل می‌شود. Dockerfile فقط `package.json` و `src` را کپی می‌کند، `NODE_ENV=production` و `PORT=4000` می‌گذارد، و با کاربر `node` و `tini` اجرا می‌شود. پوشه `web` در این Dockerfile کپی نشده است. راهنمای `docs/deployment-postgres.md` پورت `4080` را نوشته است.
