# فصل ۱۴ — WP REST API: وردپرس به عنوان بک‌اند JSON

> 🎯 **هدف این فصل:** ورود رسمی به بخش سوم — دنیای **Headless**! وردپرس بدون نصب حتی یک پلاگین اضافه، یه **REST API** کامل و آماده توی آدرس `/wp-json` داره. توی این فصل یاد می‌گیری چطور **Endpoint**ها (درگاه‌های داده) رو با `curl` صدا بزنی، فیلتر و صفحه‌بندی کنی، و با **Application Password** با امنیت کامل محتوا بخونی یا بسازی. اینجا دقیقاً می‌فهمی چرا برای پروژه‌های مدرن به سمت **WPGraphQL** هم می‌ریم!

---

## ۱۴.۱ — پنجره Drive-Thru رایگان وردپرس: `/wp-json`

اگه سایت کلاسیک مثل نشستن توی رستوران باشه، **WP REST API** مثل یه **پنجره Drive-Thru** هست که بدون نیاز به ظاهر سایت، مستقیم بهت بسته‌های تمیز **JSON** تحویل می‌ده! از وردپرس ۴.۷ به بعد، این API به‌طور پیش‌فرض روشن و آماده است.

همین الان توی ترمینال (یا مرورگر) امتحانش کن:

```bash
# نقشه کل endpointهای موجود روی سایت:
$ curl "http://wp-course.local/wp-json"

# آرایه JSON همه پست‌های منتشرشده (همون‌هایی که فصل ۴ نوشتی):
$ curl "http://wp-course.local/wp-json/wp/v2/posts"

# خروجی CPT پروژه‌ها (که توی فصل ۱۰ با show_in_rest ساختی 🎉):
$ curl "http://wp-course.local/wp/v2/projects"
```

*(حواست باشه آدرس کامل همیشه `/wp-json/wp/v2/{resource}` هست!)*

```mermaid
flowchart LR
    C["کلاینت / سرور Next.js"] -->|"GET /wp-json/wp/v2/posts<br/>(عمومی - بدون رمز)"| WP["WordPress REST API"]
    C -->|"POST یا ?status=draft<br/>+ Application Password (Basic Auth)"| WP
    WP -->|"JSON + هدر X-WP-Total"| C
    style WP fill:#2271b1,color:#fff
```

**Endpoint**های اصلی که از همین روز اول می‌شناسی:

| Endpoint | چی برمی‌گردونه؟ | نکته |
|---|---|---|
| `/wp/v2/posts` | نوشته‌های وبلاگ | پر از پارامتر فیلتر و صفحه‌بندی |
| `/wp/v2/pages` | برگه‌های ثابت | مثلاً `/wp/v2/pages?slug=about` |
| `/wp/v2/projects` | CPT اختصاصی تو! | فقط وقتی `show_in_rest => true` باشه (فصل ۱۰) |
| `/wp/v2/categories` و `tags` | دسته‌بندی‌ها و برچسب‌ها | — |
| `/wp/v2/media` | فایل‌های رسانه و عکس‌ها | آدرس تصویرها برای `next/image` |
| `/wp/v2/users` | لیست نویسنده‌ها (اطلاعات عمومی) | — |

---

## ۱۴.۲ — آناتومی پاسخ JSON: دقیقاً چی دستت میاد؟

یه برش از پاسخ واقعی یک نوشته:

```json
{
  "id": 12,
  "date": "2026-09-13T10:00:00",
  "slug": "my-first-post",
  "status": "publish",
  "link": "http://wp-course.local/my-first-post/",
  "title": { "rendered": "عنوان پست" },
  "content": { "rendered": "<p>متن کامل با HTML...</p>" },
  "excerpt": { "rendered": "<p>خلاصه...</p>" },
  "featured_media": 34,
  "categories": [4],
  "_links": { "self": [...], "wp:featuredmedia": [...] }
}
```

سه تا نکته مهندسی مهم توی این خروجی:
- `slug`: کلید طلایی تو برای ساخت مسیر توی Next.js (`/blog/[slug]`) ⭐
- `title.rendered` و `content.rendered`: خروجی **HTML آماده** از بلوک‌های گوتنبرگ (که توی Next.js رندرش می‌کنی).
- `featured_media`: یه عدد (آی‌دی عکس) میده نه آدرس مستقیم URL عکس رو! برای گرفتن آدرس عکس یا باید یه درخواست دیگه به `/wp/v2/media/34` بزنی، یا از `?_embed` استفاده کنی، یا بیای توی فصل ۱۵ با **GraphQL** توی یک نفس بگیریش!

---

## ۱۴.۳ — فیلترها، جستجو و صفحه‌بندی

```bash
# گرفتن یک پست خاص با slug (برای صفحه جزئیات):
$ curl "http://wp-course.local/wp-json/wp/v2/posts?slug=my-first-post"

# صفحه‌بندی استاندارد:
$ curl "http://wp-course.local/wp-json/wp/v2/posts?per_page=5&page=1"
# ⭐ نکته: هدر X-WP-Total تعداد کل پست‌ها و X-WP-TotalPages تعداد کل صفحات رو برمی‌گردونه!

# جستجو و مرتب‌سازی روی CPT پروژه‌ها:
$ curl "http://wp-course.local/wp-json/wp/v2/projects?per_page=12&orderby=date&order=desc&search=react"
```

---

## ۱۴.۴ — احراز هویت با Application Passwords ⭐

خوندن نوشته‌های `publish` عمومیه؛ ولی اگه بخوای **پیش‌نویس‌ها (Drafts)** رو بخونی یا از بیرون **پست بسازی / فرم ثبت کنی**، وردپرس اجازه نمی‌ده با پسورد اصلی پنلت از API استفاده کنی. راه‌حل مدرن وردپرس: **Application Password** (رمز مخصوص برنامه — دقیقاً عین **PAT** یا **Personal Access Token** توی گیت‌هاب، مثل یه کلید پارکبان که فقط درِ صندوق رو باز می‌کنه و با یه کلیک لغو می‌شه!).

1. توی پنل برو به **کاربران ← شناسنامه (Users → Profile)**.
2. اسکرول کن پایین‌ترین بخش: **Application Passwords**.
3. یه اسم بذار (مثلاً `nextjs-headless`) و **Add New Application Password** رو بزن.
4. رمزی مثل `xxxx xxxx xxxx xxxx xxxx xxxx` بهت می‌ده — ⭐ همون لحظه کپیش کن چون دیگه نشونش نمی‌ده!

تستش کن با `Basic Auth` برای خوندن پیش‌نویس‌ها:

```bash
$ curl -u "admin:XXXX XXXX XXXX XXXX XXXX XXXX" \
  "http://wp-course.local/wp-json/wp/v2/posts?status=draft"
```

> 🔑 این توکن همیشه توی `.env.local` سرور Next.js می‌مونه و **هیچ‌وقت** سمت مرورگر کلاینت فرستاده نمی‌شه!

---

## ۱۴.۵ — ساختن محتوا از بیرون با متد POST

```bash
$ curl -X POST -u "admin:XXXX XXXX..." \
  -H "Content-Type: application/json" \
  -d '{"title":"پست ارسالی از ترمینال!","status":"draft"}' \
  "http://wp-course.local/wp-json/wp/v2/posts"
```

پنل وردپرس رو چک کن: یه پیش‌نویس جدید نشسته توی لیست نوشته‌ها! توی فصل ۱۷ دقیقاً با همین روش پیام‌های «فرم تماس با ما» رو از Next.js می‌فرستیم توی پنل وردپرس.

---

## ۱۴.۶ — محدودیت‌های REST API (و اینکه چرا فصل ۱۵ میاد!)

REST API عالیه و همه‌جا کار می‌کنه، ولی توی فرانت مدرن سه تا گیر داره:

| دردسر توی REST | یعنی چی؟ | نتیجه |
|---|---|---|
| **Over-fetch** (اضافه‌گیری) | برای یه لیست کارتی فقط `title` و عکس می‌خوای، ولی کل متن HTML مقاله هم میاد! | هدر رفتن پهنای باند و کندی |
| **مشکل N+1** | ۱۲ تا پست می‌گیری، بعد برای عکس شاخص هر کدوم باید ۱۲ تا درخواست جدا بزنی به `/media/ID` | شلوغی شبکه و زمان انتظار زیاد |
| `_embed` سنگین | راه‌حل `?_embed` خروجی JSON رو خیلی تو در تو و سنگین می‌کنه | تجربه برنامه‌نویسی (DX) ضعیف |

این دقیقاً مثل اینه که توی رستوران فقط دو برش پیتزا و یه نوشابه بخوای، ولی توی REST برات یه دیس کامل پیتزا بیارن و بعد برای نوشابه بفرستنت سر یخچال بعدی! توی **فصل ۱۵** با **WPGraphQL** سفارش رو دقیقاً به شکل دلخواه خودت و توی **یک سینی** می‌گیری.

---

## ✅ جمع‌بندی فصل

- **WP REST API** بدون نصب پلاگین توی آدرس `/wp-json/wp/v2/{type}` آماده است.
- `slug` برای Routing توی Next.js و `X-WP-Total` برای Pagination به کارت میان.
- برای نوشتن یا خوندن پیش‌نویس‌ها از **Application Password** استفاده کن (توی `.env` سرور، نه کلاینت).
- محدودیت‌های **Over-fetch** و **N+1** دلیل اصلی مهاجرت ما به **WPGraphQL** در فصل بعده.

## 📝 تمرین فصل ۱۴

1. توی مرورگر سه تا آدرس `/wp-json/wp/v2/posts`، `/wp-json/wp/v2/pages` و `/wp-json/wp/v2/projects` رو باز کن و ساختار JSONهاشون رو مقایسه کن.
2. با `curl` پست `my-first-post` رو با فیلتر `?slug=my-first-post` بگیر و `id` و `featured_media` رو توش پیدا کن.
3. هدرهای HTTP رو با `curl -sI "http://wp-course.local/wp-json/wp/v2/posts?per_page=5"` ببین — مقدار `X-WP-Total` چندتا نشون می‌ده؟
4. یه **Application Password** بساز و باهاش درخواست `?status=draft` بزن؛ ببین بدون رمز چه کدی برمی‌گرده؟ (`401 Unauthorized`!)
5. با دستور `POST` یک پیش‌نویس تستی بساز و توی پنل وردپرس پیداش کن.

<details><summary>جواب‌ها</summary>

```bash
# تمرین ۲ — فرمت زیبا در ترمینال:
curl -s "http://wp-course.local/wp-json/wp/v2/posts?slug=my-first-post" | python -m json.tool
```
- خروجی همیشه یه آرایه است (چون فیلتر `?slug=` ممکنه صفر یا یک مورد پیدا کنه)، پس توی کد JS همیشه عضو `[0]` آرایه رو می‌گیریم!
- اگه توی دستور `status=draft` بدون `-u "user:pass"` درخواست بزنی، وردپرس با کد `401` و پیام `rest_cannot_read` دسترسی رو می‌بنده.

</details>

➡️ **فصل بعد:** [فصل ۱۵ — WPGraphQL: کوئری دقیق از وردپرس](./15-wpgraphql.md) — وقتشه سینی سفارشی GraphQL رو بچینیم و همه داده‌ها رو با یک درخواست تمیز بگیریم!
