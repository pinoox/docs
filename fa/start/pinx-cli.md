# Pinx CLI (پروژه‌های تک‌اپ)

[← بازگشت به فهرست](../README.md)

**[Pinx CLI](https://github.com/pinoox/pinx-cli)** ابزار خط فرمان توسعه‌دهنده برای پروژه‌های **تک‌اپ (single-app)** پینوکس است — ساخت اسکلت، اجرا، مایگریشن، بیلد و انتشار پکیج‌های `.pinx` بدون نیاز به منیجر چنداپه.

این ابزار روی `pinoox/pincore` و قالب `pinoox/app` ساخته شده است. ریشه پروژه شما **خودِ اپ** است: یک `app.php`، یک پکیج، یک گردش کار.

> برای نصب کلاسیک پلتفرم چنداپه، از [`php pinoox`](./cli-reference.md) استفاده کنید.

---

## شروع سریع

یک بار Pinx را نصب کنید، اپ جدید بسازید و اجرا کنید:

```bash
composer global require pinoox/pinx-cli

pinx new my-shop              # پیشنهاد com_my_shop — در ویزارد تایید یا ویرایش کنید
cd my-shop
cp .env.example .env          # اگر دیتابیس دارید DB_* را تنظیم کنید
pinx setup                    # مایگریشن platform + اپ، اجرای seeder ها
pinx dev                      # http://127.0.0.1:8000
```

اگر دستور `pinx` پیدا نشد، مسیر `bin` گلوبال Composer را به `PATH` اضافه کنید:

- لینوکس / مک: `~/.composer/vendor/bin` یا `~/.config/composer/vendor/bin`
- ویندوز: `%APPDATA%\Composer\vendor\bin`

| مرحله | کاری که انجام می‌دهد |
|-------|----------------------|
| `composer global require` | دستور `pinx` را روی سیستم شما نصب می‌کند |
| `pinx new my-shop` | اسکلت از `pinoox/app`؛ ویزارد یک پکیج سه‌بخشی پیشنهاد می‌دهد (مثل `com_my_shop`) |
| `.env` | دیتابیس و مسیرهای پروژه — از `.env.example` کپی کنید |
| `pinx setup` | یک‌جا: مایگریشن platform ← مایگریشن اپ ← seeder ها |
| `pinx dev` | PHP serve + Vite HMR وقتی استک فرانت‌اند تنظیم باشد؛ **URL PHP** چاپ‌شده در ترمینال را باز کنید |

نام پکیج‌ها از الگوی `com_{vendor}_{name}` پیروی می‌کند — مثلاً `com_acme_shop`، `ir_yekdo_app`. اگر داخل یک پوشه خالی هستید، به‌جای `pinx new` از `pinx init` استفاده کنید.

**بررسی اختیاری قبل از `setup`:** دستور `pinx doctor` وضعیت PHP، ساختار، env، دیتابیس و آمادگی build را گزارش می‌دهد.

---

## روش جایگزین: `composer create-project`

بدون نصب گلوبال — قالب، `bin/pinx` را داخل خود پروژه دارد:

```bash
composer create-project pinoox/app my-shop
cd my-shop
cp .env.example .env
pinx setup
pinx dev
```

---

## تفاوت تک‌اپ با حالت کلاسیک

نصب کلاسیک پینوکس چند اپ را زیر `apps/` نگه می‌دارد و در runtime یکی را انتخاب می‌کند. حالت **تک‌اپ** این ساختار را مسطح می‌کند:

- `app.php` در ریشه پروژه هویت پکیج و تنظیمات pinx را نگه می‌دارد
- `Controller/`، `Model/`، `routes/` و `theme/` در ریشه هستند — نه داخل `apps/{package}/`
- `platform/` تنظیمات روتینگ لوکال و launcher را نگه می‌دارد (از build های `.pinx` حذف می‌شود)
- Pinx همیشه **اپ خود شما** را هدف می‌گیرد — بدون انتخاب‌گر پکیج و بدون UI منیجر

```
my-shop/                    ← ریشه پروژه = ریشه اپ
├── app.php                 ← package، version، pinx.sign، frontend.stack
├── Controller/ Model/ routes/ theme/
├── platform/               ← لایه dev host و deploy (فقط لوکال)
├── bin/pinx                ← ورودی CLI داخل پروژه
└── vendor/pinoox/pincore   ← فریمورک
```

---

## روش‌های نصب

| محل | روش | چه زمانی |
|-----|-----|----------|
| **گلوبال** | `composer global require pinoox/pinx-cli` | پیشنهادی — `pinx new` و `pinx init` از هر جا |
| **داخل پروژه** | به‌صورت `bin/pinx` در `pinoox/app` | بعد از `composer create-project` — بدون نیاز به نصب گلوبال |

```bash
pinx -v          # نسخه CLI (مثلاً pinx-cli 1.1.7)
pinx list        # فهرست گروه‌بندی‌شده دستورها
pinx help setup  # جزئیات یک دستور
```

---

## گردش کار روزانه

```bash
pinx dev                    # PHP + Vite HMR (فوروارد به pincore dev)
pinx dev --network          # bind PHP + Vite روی LAN
pinx dev --no-frontend      # فقط PHP serve — دارایی manifest (بدون HMR)
pinx dev --open             # باز کردن مرورگر (فقط با --no-frontend)

pinx migrate                # اجرای مایگریشن‌های اپ (--platform اول platform را اجرا می‌کند)
pinx migrate:st             # وضعیت مایگریشن
pinx migrate:cr add_email_to_users

pinx make controller ProductController
pinx make model ProductModel
pinx make migration add_email_to_users
pinx make portal ShopService

pinx routes                 # لیست اکشن‌های نام‌دار (--validate, --json)
pinx test                   # اجرای تست‌های اپ (Pest)
```

**فرانت‌اند** (وقتی `theme/` از Vue/React + Vite استفاده می‌کند):

```bash
pinx fe:info                # استک، اسکریپت‌های npm، مسیرها
pinx fe:i                   # npm install
pinx fe:d                   # PHP + Vite HMR (همان pinx dev با استک فرانت‌اند)
pinx fe:w                   # watch — rebuild دارایی production با ذخیره
pinx fe:b                   # بیلد production
pinx fe:sc --stack=vue      # ساخت فایل‌های شروع
```

**URL PHP** چاپ‌شده توسط `pinx dev` یا `pinx fe:d` را باز کنید — نه port Vite. [فرانت‌اند و Vite](../basic/frontend-vite.md) و [@pinooxhq/vite-plugin](../basic/vite-plugin.md) را ببینید.

برای اجرای Vite HMR با **bun** به‌جای npm: `PINOOX_JS_PACKAGE_MANAGER=bun` را در `.env` پروژه بگذارید ([package manager](../basic/frontend-vite.md)).

**وابستگی‌ها:**

```bash
pinx deps:st                # وضعیت Composer + npm
pinx deps:i                 # نصب همه
pinx deps:up                # به‌روزرسانی همه
```

Scopeها، گزینه‌ها (`--composer-only`، `--all-themes`، `--plain`، …) و عیب‌یابی: [CLI وابستگی‌ها (`deps`)](./deps-cli.md).

الزامات بین‌اپی (`depends` / `use_app()`) جداست — [وابستگی اپ‌ها](./app-depends.md). نصب Pinx قبل از extract، `depends` الزامی را اعتبارسنجی می‌کند.
**Pinker** (کش بیلد):

```bash
pinx pinker:st              # مقایسه کش با سورس
pinx pinker:rb              # بازسازی
pinx pinker:df              # تفاوت‌ها
```

---

## یکپارچه‌سازی بدون تنظیمات با اپ‌های خارجی و پلتفرم (Zero-Config Linking)

هنگام توسعه ماژول‌های اکوسیستم چنداپه (مانند درگاه پیامک `com_pinoox_sms`، درگاه‌های پرداخت، یا ارائه‌دهندگان هویت) در کنار یک اپلیکیشن تک‌اپ (مانند `com_pinoox_panda`)، می‌توانید اپ‌های خارجی را بدون نیاز به نصب مجدد، مستقیماً به محیط محلی خود لینک کنید:

```bash
# ایجاد لینک به اپ از مسیر پلتفرم یا هر پوشه محلی
pinx app:link /path/to/platform/apps/com_pinoox_sms --route=/sms

# یا با نام مستعار کوتاه:
pinx link ../platform/apps/com_pinoox_sms
```

### قابلیت‌های خودکار `pinx app:link`:
1. ساخت یک سیم‌لینک در مسیر `apps/{package}` با اشاره به سورس اصلی پروژه در حال توسعه شما.
2. ثبت خودکار پکیج در فایل کانفیگ دیپلوی `platform/apps.config.php`.
3. فعال‌سازی آنی **اتولودینگ PSR-4** کلاس‌ها (`App\{package}\...`) از طریق `AppEngine` پینوکس.
4. امکان اتصال پیشوند روت در `platform/app-router.config.php` در صورت ارسال فلگ `--route=/path`.
5. بازنشانی خودکار حافظه موقت کش پینکر (Pinker Cache).

### ایزولاسیون دیتابیس (اتصال مستقیم به دیتابیس پلتفرم):
اگر اپلیکیشن مهمان لینک‌شده از قبل جداول خود را در دیتابیس پلتفرم (مثلاً `pinoox_platform`) دارد، **نیازی نیست** مایگریشن‌های آن روی دیتابیس اپ میزبان اجرا شوند یا جداول تکراری ساخته شوند.

کافی است یک فایل `.env` داخل پوشه همان اپ (`apps/{package}/.env`) قرار دهید:
```env
DB_DRIVER=mysql
DB_HOST=127.0.0.1
DB_PORT=8889
DB_DATABASE=pinoox_platform
DB_USERNAME=root
DB_PASSWORD=root
DB_PREFIX=sms_
```

پینوکس از طریق `AppEnvBridge` و `AppDatabaseResolver` به صورت خودکار تمام کوئری‌های اپلیکیشن مهمان را به دیتابیس اختصاصی خودش هدایت می‌کند و دیتابیس اصلی پروژه میزبان کاملاً تمیز می‌ماند.

### اجرای مایگریشن برای پکیج‌های مهمان:
در صورتی که بخواهید مایگریشن‌های یک اپ مهمان را در دیتابیس محلی اجرا یا بررسی کنید:
```bash
pinx migrate:status com_pinoox_sms
pinx migrate com_pinoox_sms
pinx migrate:rollback com_pinoox_sms
```

### لغو لینک اپلیکیشن:
```bash
pinx app:unlink com_pinoox_sms
```

---

## کشف خودکار سرویس‌ها در توسعه چنداَپه (Service Discovery on `pinx dev`)

در پروژه‌های چنداَپه و میکروسرویس یا زمانی که چند اپلیکیشن تک‌اپ پینوکس (مانند اپ فروشگاه `com_pinoox_panda` و اپ پرداخت `com_pinoox_pay`) در پوشه‌های مستقل توسعه داده می‌شوند، **هیچ نیازی به تنظیم فایل `apps.config.php` یا لینک فیزیکی دستی نیست**.

کافی است هر اپلیکیشن را در ترمینال خودش با `pinx dev` روی پورت‌های مدنظر اجرا کنید:

```bash
# در پوشه پرداخت (پورت 8001)
cd /path/to/pay
pinx dev --port=8001

# در پوشه فروشگاه (پورت 8002)
cd /path/to/panda
pinx dev --port=8002
```

### نحوه عملکرد و ویژگی‌ها:
1. **رجیستری سراسری سیستم (`AppDevRegistry`):** با اجرای هر سرور توسعه، اطلاعات اپ (پکیج، پورت، URL و مسیر پوشه پروژه روی دیسک) به صورت خودکار در رجیستری مشترک کاربری (`~/.pinoox/dev_apps.json`) ثبت می‌شود.
2. **ثبت موقت و داینامیک در حافظه (`AppEngine`):** هرگاه اپلیکیشنی بخواهد از متدهای هسته مانند `App::exists('com_pinoox_pay')`، `App::meeting('com_pinoox_pay', ...)` یا `AppEngine::path('com_pinoox_pay')` استفاده کند، پینوکس به صورت خودکار سرور توسعه فعال را در حافظه ثبت می‌کند بدون اینکه فایل کانفیگی دستکاری شود.
3. **لینک‌سازی هوشمند با `url()`:** در کنترلرها یا قالب‌های اپ فروشگاه، فراخوانی `url('@com_pinoox_pay/checkout')` به صورت خودکار به `http://127.0.0.1:8001/checkout` تبدیل می‌شود.
4. **اولویت با سورس‌های محلی («اگه بود هیچ کاری نکنه»):** در صورتی که پکیجی به صورت محلی در پوشه `apps/` یا در `apps.config.php` وجود داشته باشد، منابع محلی اولویت داشته و بازنویسی نمی‌شوند.
5. **عدم ثبت اپ جاری («اگه پکیج خودش بود هیچ کاری نکنه»):** اپلیکیشن در حال اجرا هرگز خود را به عنوان سرویس خارجی به ثبت نمی‌رساند.
6. **پاک‌سازی خودکار:** به محض متوقف شدن سرور با `Ctrl+C`، مشخصات اپلیکیشن از رجیستری حذف می‌شود.

---

## دستورات Workspace چنداپه (`pinx ws:*`)

وقتی چند اپلیکیشن پینوکس کنار هم در یک پوشه قرار دارند (یا داخل پوشه `apps/` یک پلتفرم)، `pinx` به‌طور خودکار Workspace را تشخیص می‌دهد و امکان بررسی و اجرای دستورات به ترتیب توپولوژیک `depends` را فراهم می‌کند:

```bash
# لیست اپ‌های Workspace همراه با نسخه، استک فرانت‌اند، depends و transport
pinx ws:ls
pinx workspace:list --json

# بررسی گراف وابستگی‌ها، ترتیب اجرا، وابستگی‌های گمشده یا چرخه‌ای و لینک‌های transport
pinx ws:deps
pinx workspace:deps --json

# اجرای یک دستور روی همه (یا زیرمجموعه‌ای از) اپ‌ها به ترتیب وابستگی
pinx ws:run test
pinx ws:run --dry-run migrate
pinx ws:run --apps=com_app_a,com_app_b --reverse --shell -- git status -s
pinx ws:run --shell --theme -- pnpm build

# همگام‌سازی ساختار Single-App، لینک اپ‌های هم‌جوار، تنظیمات مشترک env و ران‌تایم gateway
pinx ws:sync

# اجرای همزمان چند اپ مرتبط روی لوکال
pinx ws:dev
pinx ws:dev --apps=com_acme_account,com_acme_developer,com_acme_market
pinx ws:dev --apps=com_acme_account,com_acme_developer,com_acme_market --install
pinx ws:dev --mode=ports --apps=com_acme_account,com_acme_market
pinx ws:dev --no-frontend
pinx ws:dev --verbose-vite
```

با قرار دادن یک فایل مرکزی **`pinx.workspace.json`** در ریشه Workspace می‌توانید ساختار کل اکوسیستم، مسیر (`route`) و پورت اختصاصی هر اپ و تنظیمات مشترک لوکال را تعریف کنید:

```json
{
  "name": "my-ecosystem",
  "mode": "gateway",
  "host": "127.0.0.1",
  "port": 8000,
  "shared_env": {
    "APP_ENV": "development",
    "DB_CONNECTION": "devdb"
  },
  "apps": {
    "com_acme_hub": { "path": "com_acme_hub", "route": "/", "port": 8001, "vite_port": 5171 },
    "com_acme_account": { "path": "com_acme_account", "route": "/account", "port": 8002, "vite_port": 5172 },
    "com_acme_market": { "path": "com_acme_market", "route": "/market", "port": 8003, "vite_port": 5173 }
  }
}
```

- **حالت `gateway` (پیشنهادی برای اپ‌های دارای احراز هویت مشترک):** یک سرور PHP واحد روی `http://127.0.0.1:8000` بالا می‌آورد که هر اپ را روی `route` خودش (`/`, `/account`, `/market`) سرو می‌کند و همزمان Vite HMR را برای اپ‌های انتخابی اجرا می‌کند — کوکی‌ها، `localStorage` و آدرس‌های نسبی مثل `/account/login` بدون نیاز به تنظیم CORS کار می‌کنند.
- **حالت `ports` (`--mode=ports`):** هر اپ انتخابی را روی پورت اختصاصی خودش (`8001`, `8002`, `8003`) همراه با `AppDevRegistry` اجرا می‌کند.

میانبرهای رایج `pinx` (`pinx migrate:st`، `pinx fe:b`، `pinx fe:i`، `pinx fe:dev:apps`، `pinx dr`، `pinx app:deps`) در محیط پلتفرم نیز به‌طور خودکار به دستور معادل `php pinoox` تبدیل و فوروارد می‌شوند.

---

## انتشار برای production

پکیج `.pinx` بسازید و روی هاست **پلتفرم پینوکس** نصب کنید.

**دستی:** `pinx build` → آپلود در Manager → Applications.

**Pinroll (پیشنهادی):** فقط `.pinx` **همین اپ** می‌رود — نه کل پروژه. ببینید: [دیپلوی اپ Pinx](../deploy/pinx.md).

```bash
composer require --dev pinoox/pinroll
pinx pinroll:init
pinx connect --via=ftp      # یا: pinx kit
pinx deploy                 # fe:build + pinx:build → آپلود → نصب/آپدیت apps/{package}/
```

برای آپدیت روزمره اپ از `pinx deploy --full` استفاده **نکنید** (zip پلتفرم هم می‌فرستد).

```bash
pinx build                  # → export/*.pinx (فقط لوکال)
pinx build -o /tmp/shop.pinx
pinx release --bump=patch   # افزایش نسخه در app.php + بیلد
pinx release --sign         # امضا وقتی کلید در app.php → pinx.sign تنظیم شده باشد
```

`pinx build` پیش‌فرض‌های منطقی اعمال می‌کند (حذف `vendor/`، `bin/`، `.env`، `platform/` و ابزارهای dev). فقط در صورت نیاز در `app.php` بازنویسی کنید:

```php
'build' => [
    'exclude' => ['my-private-notes/'],
    'composer' => false,
],
'pinx' => [
    'sign' => [
        'enabled' => false,
        'key' => null,
        'key_id' => null,
    ],
],
```

---

## `pinx doctor`

این دستور یک بررسی ساختاریافته اجرا می‌کند و در صورت خطا، دستور رفع مشکل پیشنهاد می‌دهد:

| گروه | بررسی‌ها |
|------|----------|
| **Project** | `app.php`، هویت پکیج، ساختار `platform/` |
| **Runtime** | نسخه PHP (≥ 8.2)، اکستنشن‌ها، مسیرهای قابل نوشتن |
| **Dependencies** | vendor کامپوزر، Node/npm اختیاری |
| **Environment** | وجود `.env` و متغیرهای کلیدی |
| **Database** | اتصال (با `--skip-db` قابل رد شدن) |
| **Frontend** | استک تم، `package.json` (با `--skip-frontend` قابل رد شدن) |
| **Build** | آمادگی export، آیکون، فیلدهای نسخه |

```bash
pinx doctor
pinx doctor --skip-db
pinx doctor --json          # گزارش مناسب CI
pinx doctor --no-fixes      # عدم نمایش دستورهای پیشنهادی
```

---

## مرجع دستورها

برای فهرست گروه‌بندی‌شده، `pinx list` را اجرا کنید. نام‌های کوتاه (alias) داخل جدول آمده‌اند.

### پروژه

| دستور | Alias | توضیح |
|-------|-------|-------|
| `new` | — | اسکلت از `pinoox/app` (ویزارد یا فلگ) |
| `init` | — | راه‌اندازی پوشه جاری (`--force` برای بازنویسی) |
| `setup` | — | دیتابیس: مایگریشن platform + اپ، سپس seed |
| `doctor` | `dr` | بررسی سلامت — `--json`، `--skip-db`، `--skip-frontend` |
| `info` | `inf` | نمایش متادیتای `app.php` |
| `app:link <source> [package]` | `link` | ایجاد سیم‌لینک و ثبت اپ خارجی برای توسعه لوکال (`--route`، `--force`) |
| `app:unlink <package>` | `unlink` | لغو لینک و حذف ثبت اپ خارجی (`--keep-routes`) |

### توسعه

| دستور | توضیح |
|-------|-------|
| `dev` | PHP + Vite HMR وقتی `frontend.stack` برابر vue/react/vite باشد؛ `--no-frontend` برای serve فقط با manifest |

### دیتابیس

| دستور | Alias | توضیح |
|-------|-------|-------|
| `migrate:run [package]` | `migrate` | اجرای مایگریشن‌ها برای پکیج جاری یا پکیج لینک‌شده مهمان (`--platform`، `--fresh`، `--refresh`، `--reset`، `--devdb`) |
| `migrate:status [package]` | `migrate:st` | وضعیت مایگریشن برای پکیج جاری یا پکیج مهمان |
| `migrate:rollback [package]` | `migrate:rb` | بازگشت آخرین batch برای پکیج جاری یا مهمان (`--step`، `--all`، `--ignore-fk`) |
| `migrate:create <name>` | `migrate:cr` | ساخت فایل مایگریشن (`--create`، `--table`) |
| `migrate:platform` | `migrate:pl` | فقط مایگریشن‌های platform |
| `seeder:run` | `seed` | اجرای seeder ها (`-c` نام فایل) |

### پچ‌ها

| دستور | Alias | توضیح |
|-------|-------|-------|
| `patch:run` | `patch` | اجرای پچ‌های در انتظار |
| `patch:status` | `patch:st` | وضعیت پچ |
| `patch:rollback` | `patch:rb` | بازگشت آخرین batch پچ |

### بیلد و انتشار

| دستور | Alias | توضیح |
|-------|-------|-------|
| `build` | `bld` | ساخت پکیج `.pinx` |
| `release` | `rel` | افزایش نسخه + بیلد (`--bump`، `--sign`) |
| `pinroll:init` | — | استاب `.pinoox/pinroll.config.php` |
| `connect` | `pinroll:connect` | اتصال هاست / PinGate |
| `kit` | `pinroll:kit` | zip PinGate برای File Manager |
| `pinroll:check` | `deploy:check` | بررسی هاست + PinGate |
| `deploy` | `pinroll:deploy` | ساخت `.pinx` همین اپ، آپلود، نصب/آپدیت |
| `provision` | `pinroll:provision` | نصب پلتفرم روی هاست خالی (یک‌بار) |
| `logs` | `pinroll:logs`, `log` | دریافت یا مشاهده لاگ‌های سرور یا لوکال (`--json` برای Agent، `-f`، `-l`) |

### اسکلت‌سازی

| دستور | Alias | توضیح |
|-------|-------|-------|
| `make <type> <name>` | `mk` | controller، model، migration، patch، portal، form-request، seeder، test |

### روت‌ها

| دستور | توضیح |
|-------|-------|
| `route:actions` / `routes` | لیست اکشن‌های نام‌دار (`--validate`، `--json`) |

### وابستگی‌ها

| دستور | Alias | توضیح |
|-------|-------|-------|
| `deps:status` | `deps:st` | وضعیت Composer + npm |
| `deps:install` | `deps:i` | نصب وابستگی‌ها |
| `deps:update` | `deps:up` | به‌روزرسانی وابستگی‌ها |

### فرانت‌اند

| دستور | Alias | توضیح |
|-------|-------|-------|
| `fe:info` | `fe:inf` | استک تم و اسکریپت‌های npm |
| `fe:install` | `fe:i` | npm install |
| `fe:build` | `fe:b` | بیلد production |
| `fe:dev` | `fe:d` | PHP + Vite HMR |
| `fe:watch` | `fe:w` | rebuild با ذخیره (بدون HMR) |
| `fe:scaffold` | `fe:sc` | فایل‌های شروع (`--stack=vue\|react\|twig`) |

### زمان‌بندی

| دستور | Alias | توضیح |
|-------|-------|-------|
| `schedule:list` | `sched:ls` | لیست تسک‌های cron از `schedule.php` |
| `schedule:run` | `sched:run` | اجرای تسک‌های موعددار (`--dry-run`) |

### Pinion (آپلود تکه‌ای)

| دستور | توضیح |
|-------|-------|
| `pinion:list` | لیست sessionها (`--status`, `--json`) |
| `pinion:info {upload_id}` | جزئیات session |
| `pinion:clean` | پاکسازی منقضی‌ها (`--abort={id}`) |

### Pinker

| دستور | Alias | توضیح |
|-------|-------|-------|
| `pinker:status` | `pinker:st` | مقایسه کش با سورس |
| `pinker:rebuild` | `pinker:rb` | بازسازی کش |
| `pinker:diff` | `pinker:df` | نمایش تفاوت‌ها |
| `pinker:clear` | `pinker:cl` | پاک کردن کش |
| `pinker:overrides` | `pinker:ov` | لیست override ها |

### کیفیت و مستندات

| دستور | توضیح |
|-------|-------|
| `test` / `pest` | اجرای تست‌های اپ (`--unit`، `--feature`) |
| `api:docs` | مستندات REST API |
| `graphql:docs` | مستندات اسکیمای GraphQL |

### متا

| دستور | Alias | توضیح |
|-------|-------|-------|
| `list` | — | فهرست گروه‌بندی‌شده دستورها |
| `version` | `ver` | نسخه CLI |

---

## تشخیص اپ

Pinx از پوشه جاری به سمت بالا حرکت می‌کند تا یک پروژه تک‌اپ معتبر پیدا کند:

1. `app.php` وجود داشته باشد و آرایه‌ای با کلید غیرخالی `package` برگرداند
2. `pinoox/pincore` در `composer.json` لازم باشد یا `vendor/pinoox/pincore` موجود باشد

پکیج تشخیص‌داده‌شده را با متغیرهای محیطی می‌توان override کرد:

| متغیر | کاربرد |
|-------|--------|
| `PINX_PACKAGE` | تعیین اجباری پکیج هدف CLI |
| `PINOOX_DEV_APP` | معادل `PINX_PACKAGE` |
| `PINX_DEV=1` | حالت dev (هنگام واگذاری به pincore به‌طور خودکار تنظیم می‌شود) |

---

## پیش‌نیازها

- **PHP** ≥ 8.2 با اکستنشن‌های لازم برای `pinoox/pincore`
- **Composer** 2.x
- **Node.js** + npm — فقط هنگام استفاده از فرانت‌اند Vite/Vue/React
- **دیتابیس** — MySQL/MariaDB یا هر چیزی که در `.env` تنظیم کنید (برای اپ‌های استاتیک/Twig اختیاری)

---

## مستندات مرتبط

- [دیپلوی اپ Pinx](../deploy/pinx.md)
- [Pinroll — انتشار و دیپلوی](../deploy/pinroll.md)
- [فرانت‌اند و Vite](../basic/frontend-vite.md)
- [@pinooxhq/vite-plugin](../basic/vite-plugin.md)
- [نصب و راه‌اندازی](./installing-pinoox.md)
- [مرجع CLI پینوکس (چنداپه)](./cli-reference.md)
- [ساخت اولین اپلیکیشن](./your-first-app.md)
- [مرجع app.php](./app-manifest.md)

---

[← بازگشت به فهرست](../README.md)
