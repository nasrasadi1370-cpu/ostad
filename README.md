# سامانه مرکز مشاوره آکادمی بهترین استاد (نسخه ۱۲ — آماده تست استیجینگ و استقرار)

این بسته شامل رابط کاربری بدون کد دمو و ضد XSS، سرور تولیدی **Node.js + Express + Socket.IO + PostgreSQL** با آداپتور پیامک ایرانی، اسکریپت‌های دیتابیس و اسکریپت تست است.

> **یادداشت شفاف درباره تست‌ها:**
> * فایل `tests/run_full_audit_tests.py` روی رانر محلی Python + SQLite (`backend-local-runner/server.py`) و بررسی ایستا روی فایل‌های Node.js/Frontend اجرا می‌شود و جایگزین تست روی محیط واقعی **Node.js + PostgreSQL** نیست.
> * برای تست واقعی کد تولیدی (`backend/src/server.js`) پس از استقرار روی سرور دارای Node.js 20+ و PostgreSQL 15+، حتماً دستور `npm test` (فایل `backend/tests/node_e2e.mjs`) را اجرا کنید.

---

## ۱. نقش‌های تعریف‌شده در سامانه (۵ نقش در دیتابیس)

در جدول `roles` دیتابیس پنج نقش تعریف شده است:
1. **`student` (دانش‌آموز):** مشاهده برنامه هفتگی، ثبت گزارش کار، چت بلادرنگ و ارسال فایل با مشاور، مشاهده قرارداد و پرداخت‌ها، ثبت تیکت پشتیبانی و ارزیابی مشاور.
2. **`counselor` (مشاور تخصصی):** مشاهده صرفاً دانش‌آموزان تخصیص‌یافته به خود، برنامه‌ریزی چندنسخه‌ای، بررسی گزارش کار، ثبت تماس و یادداشت محرمانه (بدون دسترسی به مبالغ مالی یا فیش بانکی).
3. **`sales` (مشاور فروش):** مدیریت سرنخ‌ها (CRM)، ثبت دانش‌آموز و قرارداد با سقف تخفیف مجاز، ثبت تراکنش و بارگذاری فیش (بدون دسترسی به تایید پرداخت یا داده‌های سایر فروشندگان).
4. **`support` (پشتیبانی):** رسیدگی و پاسخ‌دهی به تیکت‌های پشتیبانی دانش‌آموزان (`GET/PATCH /v1/tickets`) و مشاهده اطلاعات پایه پرونده بدون دسترسی مدیریتی یا مالی.
5. **`admin` (مدیر کل):** مدیریت کاربران و نقش‌ها، انتقال دانش‌آموزان، مدیریت طرح‌های پویا، تایید/رد/نیازمند اصلاح فیش‌ها، ثبت سند اصلاحی مالی، کارتابل هشدار ریزش، گزارش وقایع حساس (`audit_logs`) و پشتیبان‌گیری.

---

## ۲. ساختار پوشه‌های پروژه

```text
behtarinostad-v12-production-ready/
├── frontend/
│   └── index.html                        # رابط کاربری کامل بدون کد دمو، 100% Escape برای XSS، متصل به REST API و Socket.IO
├── backend/                              # سرور تولیدی (Production) — Node.js >=20 + Express + Socket.IO + PostgreSQL
│   ├── package.json                      # شامل multer ^2.0.0، socket.io ^4.8.0 و اسکریپت npm test
│   ├── .env.example                      # نمونه تنظیمات محیطی، TRUST_PROXY_HOPS و پنل پیامک ایرانی
│   ├── tests/
│   │   └── node_e2e.mjs                  # تست واقعی برای اجرای مستقیم روی Node.js + PostgreSQL
│   └── src/
│       ├── server.js                     # ۴۹ مسیر با asyncHandler (شامل تمدید قرارداد)، trust proxy، قفل اتمیک OTP، کنترل مالکیت چت و قطع فوری سوکت
│       ├── db.js                         # Pool اتصال PostgreSQL با منطقه زمانی Asia/Tehran
│       ├── middleware/rbac.js            # احراز هویت JWT با الگوریتم قفل‌شده HS256 و بررسی نشست user_sessions
│       └── utils/
│           ├── sms.js                    # آداپتور ارسال واقعی OTP (کاوه‌نگار، ملی‌پیامک، SMS.ir)
│           ├── security.js               # تولید کد ضدتداخل، Magic Bytes، اصلاح نام فایل فارسی و ضد Header Injection
│           └── jalali.js                 # محاسبات دقیق سال کبیسه و تاریخ شمسی
├── database/
│   └── migrations/                       # ۴ فایل SQL برای PostgreSQL 15+ (با تریگر منع حذف فیزیکی و قفل تراکنش تاییدشده)
├── backend-local-runner/
│   └── server.py                         # رانر محلی آزمایشی (فقط برای توسعه و پیش‌نمایش سریع بدون نصب Node/Postgres)
├── tests/
│   └── run_full_audit_tests.py           # ۵۶ تست خودکار روی رانر محلی + بررسی ایستا روی کد تولیدی
└── README.md
```

---

## ۳. نصب و استقرار نسخه تولیدی روی سرور لینوکس داخل ایران

### گام ۱: نصب پیش‌نیازها (Ubuntu 22.04+)
```bash
sudo apt update && sudo apt install -y postgresql postgresql-contrib nginx certbot python3-certbot-nginx
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
node -v   # باید 20 یا بالاتر باشد
```

### گام ۲: ایجاد پایگاه داده PostgreSQL و اجرای Migrationها
```bash
sudo -u postgres psql -c "CREATE USER behtarin_user WITH PASSWORD 'STRONG_DB_PASSWORD';"
sudo -u postgres psql -c "CREATE DATABASE behtarinostad OWNER behtarin_user;"

export PGPASSWORD="STRONG_DB_PASSWORD"
psql -U behtarin_user -h 127.0.0.1 -d behtarinostad -f database/migrations/001_init_core_rbac_sessions.sql
psql -U behtarin_user -h 127.0.0.1 -d behtarinostad -f database/migrations/002_students_plans_reports.sql
psql -U behtarin_user -h 127.0.0.1 -d behtarinostad -f database/migrations/003_crm_contracts_finance_sms.sql
psql -U behtarin_user -h 127.0.0.1 -d behtarinostad -f database/migrations/004_calls_chat_files_churn.sql
psql -U behtarin_user -h 127.0.0.1 -d behtarinostad -f database/migrations/005_competitive_club.sql
psql -U behtarin_user -h 127.0.0.1 -d behtarinostad -f database/migrations/006_auth_passwords_hierarchy.sql
```

ایجاد اولین حساب مدیر کل در دیتابیس (شماره موبایل واقعی خودتان را جایگزین کنید):
```bash
psql -U behtarin_user -h 127.0.0.1 -d behtarinostad -c   "INSERT INTO users (phone, full_name, role_code) VALUES ('09120000000', 'مدیر کل آکادمی', 'admin');"
```

### گام ۳: تنظیم `.env`، نصب وابستگی‌ها و اجرای بک‌اند Node.js
```bash
cd backend
cp .env.example .env
openssl rand -hex 32   # خروجی را در JWT_SECRET قرار دهید
```
مقادیر کلیدی `.env` را تنظیم کنید:
* `NODE_ENV=production`
* `TRUST_PROXY_HOPS=1` (هنگام قرارگیری پشت یک Nginx)
* `DATABASE_URL=postgresql://behtarin_user:STRONG_DB_PASSWORD@127.0.0.1:5432/behtarinostad`
* `CORS_ORIGIN=https://app.behtarinostad.ir`
* `SMS_PROVIDER=kavenegar` (یا `smsir` یا `mellipayamak`)، `SMS_API_KEY` و `SMS_OTP_TEMPLATE`

سپس نصب و اجرا با `pm2`:
```bash
npm install --omit=dev
sudo npm install -g pm2
pm2 start src/server.js --name behtarinostad-api
pm2 save && pm2 startup
```

### گام ۴: تنظیم Nginx (همراه با X-Forwarded-For و WebSocket برای چت بلادرنگ)
فایل `frontend/index.html` را در `/var/www/app.behtarinostad.ir/index.html` قرار دهید و در تنظیمات سایت Nginx بلوک‌های زیر را لحاظ کنید:
```nginx
server {
    listen 80;
    server_name app.behtarinostad.ir;
    root /var/www/app.behtarinostad.ir;
    index index.html;
    client_max_body_size 12M;

    location /v1/ {
        proxy_pass http://127.0.0.1:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /socket.io/ {
        proxy_pass http://127.0.0.1:4000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```
سپس گواهی SSL را فعال کنید:
```bash
sudo certbot --nginx -d app.behtarinostad.ir
```

### گام ۵: تست زنده روی سرور Node.js + PostgreSQL پیش از افتتاح عمومی
روی محیط Staging (با `NODE_ENV=test DEV_EXPOSE_OTP=1 SMS_PROVIDER=console`):
```bash
cd backend
TEST_ADMIN_PHONE=09120000000 npm test
```

---

## ۴. پشتیبان‌گیری خودکار (Backup) و بازیابی (Restore) دیتابیس PostgreSQL

### تهیه نسخه پشتیبان روزانه با Cronjob (ساعت ۰۳:۰۰ بامداد به وقت تهران)
ابتدا پوشه بکاپ بسازید و فایل رمز `~/.pgpass` را با سطح دسترسی `600` تنظیم کنید:
```bash
sudo mkdir -p /var/backups/behtarinostad
chmod 700 /var/backups/behtarinostad
# اضافه کردن خط زیر در crontab -e :
0 3 * * * TZ=Asia/Tehran pg_dump -U behtarin_user -h 127.0.0.1 -Fc behtarinostad > /var/backups/behtarinostad/db_$(date +\%Y\%m\%d_\%H\%M).dump && find /var/backups/behtarinostad -name "*.dump" -mtime +30 -delete
```
*(همچنین پوشه فایل‌های آپلودشده `backend/uploads/` را روزانه با `rsync` یا `tar` روی سرور دوم یا Object Storage داخلی بکاپ بگیرید.)*

### بازیابی نسخه پشتیبان (Restore)
```bash
# ابتدا سرویس API را موقت متوقف کنید:
pm2 stop behtarinostad-api
# بازیابی روی دیتابیس تمیز:
pg_restore -U behtarin_user -h 127.0.0.1 -d behtarinostad --clean --if-exists /var/backups/behtarinostad/db_YYYYMMDD_HHMM.dump
pm2 start behtarinostad-api
```

---

## ۵. اجرای تست‌های رانر محلی (صرفاً برای توسعه و پیش‌نمایش)
```bash
python3 tests/run_full_audit_tests.py
```

---

## ۶. چک‌لیست الزامی پیش از افتتاح عمومی روی سرور Staging

1. **اجرای تست زنده روی Node.js + PostgreSQL:** پس از اجرای Migrationها و ثبت مدیر کل، دستور `TEST_ADMIN_PHONE=0912... npm test` را در پوشه `backend/` اجرا کنید تا `node_e2e.mjs` روی دیتابیس واقعی PostgreSQL اجرا شود.
2. **تست واقعی درگاه پیامک:** آداپتورهای کاوه‌نگار، SMS.ir و ملی‌پیامک بر اساس مستندات عمومی نوشته شده‌اند و حتماً باید با **حساب و الگوی تاییدشده (Template/Pattern)** خودتان یک‌بار واقعی تست شوند (برای SMS.ir می‌توانید نام پارامتر الگو را با `SMS_OTP_PARAM_NAME` در `.env` تنظیم کنید).
3. **تست دستی مسیرهای حساس در مرورگر (۴ نقش + پشتیبانی):**
   * **فیش بانکی:** ثبت فیش توسط فروشنده -> مشاهده و تایید / رد / نیازمند اصلاح توسط مدیر -> تایید قفل‌شدن تراکنش تاییدشده.
   * **تمدید قرارداد:** تغییر وضعیت و ایجاد قرارداد تمدید در تب «تمدیدها»ی پنل فروش.
   * **تیکت پشتیبانی و هشدار ریزش:** ثبت تیکت توسط دانش‌آموز -> پاسخ و بستن توسط مدیر یا نقش `support`؛ ثبت هشدار ریزش دستی در داشبورد مدیر.


## تست واقعی ارسال پیامک با فراز اس‌ام‌اس (IPPanel Edge API)
آداپتور `backend/src/utils/sms.js` با مستندات رسمی «ارسال با الگو» هم‌خوان است: `POST {base_url}/api/send`، هدر `Authorization` با مقدار خام کلید API (بدون `Bearer`)، بدنه `sending_type: "pattern"`، یک گیرنده با فرمت E.164، و موفقیت یعنی `meta.status === true`.
۱) در پنل فراز یک الگو بسازید (مثلاً «کد ورود شما: %code%») و کد الگو، سرشماره فرستنده و کلید API را بردارید.
۲) پیش از اتصال به برنامه، با curl امتحان کنید:
```bash
curl --location 'https://edge.ippanel.com/v1/api/send' \
  --header 'Content-Type: application/json' --header 'Authorization: <API_KEY>' \
  --data '{"sending_type":"pattern","from_number":"+983000xxxx","code":"<PATTERN_CODE>","recipients":["+989120000000"],"params":{"code":"12345"}}'
```
پاسخ موفق: `{"meta":{"status":true,...}}`. کلید `params` باید دقیقاً با نام متغیر در الگو یکی باشد.
۳) سپس در `backend/.env`: `SMS_PROVIDER=ippanel`، `SMS_API_KEY`، `SMS_OTP_TEMPLATE`، `SMS_OTP_PARAM_NAME`، `SMS_SENDER_NUMBER` را پر کنید و روی staging یک OTP واقعی بفرستید.

---

## ۷. تغییرات نسخه ۱۵.۲ (ورود رمز/OTP، لینک‌های مجزا و ساختار سرگروه/زیرمجموعه)

جزئیات کامل در `docs/AUTH_HIERARCHY_V15.2.md` آمده است. نکات ضروری استقرار:
1. **اجرای مهاجرت `006_auth_passwords_hierarchy.sql`** روی PostgreSQL.
2. **تنظیم رمز عبور اولین مدیر کل** (چون ورود همکاران و مدیران فقط با رمز عبور است):
   ```bash
   cd backend
   HASH=$(node -e "import('bcryptjs').then(b=>console.log(b.default.hashSync('YOUR_STRONG_PASSWORD', 10)))")
   psql -U behtarin_user -h 127.0.0.1 -d behtarinostad -c \
     "UPDATE users SET password_hash = '$HASH' WHERE phone = '09120000000';"
   ```
3. **پشتیبانی لینک‌های `/student` و `/staff` در Nginx:** در بلوک `server` خط زیر را قرار دهید:
   ```nginx
   location / {
       try_files $uri /index.html;
   }
   ```
4. **اجرای تست زنده روی Staging:**
   ```bash
   TEST_ADMIN_PHONE=09120000000 TEST_ADMIN_PASSWORD=YOUR_STRONG_PASSWORD npm test
   ```
