# فصل ۲۰ — چیت‌شیت، گلاساری و نقشه راه

> 🎯 **هدف این فصل:** مرجع یک‌صفحه‌ای و همیشگی کل دوره! مرور سریع چهار دنیای وردپرس (پنل مدیریت و WP-CLI، زیرساخت و فروشگاه، Headless با Next.js، و خطاهای کلاسیک + علاج فوری)، همراه با **فرهنگ اصطلاحات عامیانه (Dev Slang Glossary)** و نقشه راه بعد از فارغ‌التحصیلی!

---

## ۲۰.۱ — چیت‌شیت پنل وردپرس و WP-CLI

```text
# ─── مسیرهای کلیدی پنل (wp-admin) ───
Posts / Pages            ← نوشته‌های وبلاگ / برگه‌های ثابت (فصل ۴)
Appearance → Themes      ← نصب و فعال‌سازی تم (فصل ۵)
Appearance → Editor      ← Site Editor بلوکی: Header / Footer / Styles
Appearance → Menus       ← منوها و زیرمنو (مگامنو: تنظیمات تم / Elementor — فصل ۶)
Plugins → Add New        ← نصب پلاگین (حواست باشه: Install ≠ Activate! — فصل ۷)
Users → Profile          ← ساخت Application Password (پایین صفحه! — فصل ۱۴)
Settings → General       ← زبان (فارسی!)، Timezone (Tehran)، Site Icon
Settings → Permalinks    ← ⭐ Post name + زدن Save بعد از ساخت CPT (فصل ۹ و ۱۰)
Settings → Reading       ← صفحه اصلی / ⚠️ تیک Discourage فقط توی لوکال! روی هاست بردار
WooCommerce → Settings   ← تومان (IRT) / ارسال / درگاه پرداخت (فصل ۱۲)
WooCommerce → Orders     ← گردش سفارش: Pending → Processing → Completed
Marketing → Coupons      ← کوپن تخفیف
Yoast / Rank Math        ← SEO Title + متا + sitemap_index.xml (فصل ۸)
UpdraftPlus / Wordfence  ← بکاپ ۳-۲-۱ / فایروال و اسکن (فصل ۱۳)

# ─── دستورات طلایی WP-CLI (در Local → Open Site Shell) ───
wp core version
wp plugin list / install x --activate / update --all / delete x
wp theme list / activate x
wp scaffold child-theme x-child --parent=x
wp post list --post-type=project --fields=ID,post_title
wp db export backup.sql / wp db import backup.sql    # بکاپ و بازیابی دستی
wp search-replace "http://old" "https://new"         # مهاجرت دامنه (فصل ۱۸)
wp maintenance-mode activate / deactivate            # حالت تعمیر (فصل ۱۳)
wp user create boss boss@x.ir --role=editor          # ساخت کاربر مشتری (فصل ۹)

# ─── جعبه نجات فوری ───
Local Snapshot            ← عکس فوری قبل از هر تغییر خطرناک (فصل ۳)
Revisions                 ← ماشین زمان محتوا توی ویرایشگر نوشته (فصل ۴)
wp plugin deactivate --all ← صفحه سفید شد (WSOD)؟ همه پلاگین‌ها رو خاموش کن!
تغییر نام پوشه پلاگین      ← آخرین سنگر: توی File Manager اسم پوشه پلاگین مقصر رو عوض کن
```

---

## ۲۰.۲ — چیت‌شیت زیرساخت، مهاجرت و فروشگاه ایران

```text
# ─── نقشه مهاجرت لوکال → هاست (فصل ۱۸) ───
۱. بکاپ کامل لوکال (فصل ۱۳)                 ← بدون این هیچ قدمی برندار!
۲. دامنه: ثبت NSهای هاست توی پنل دامنه (ایرنیک)
۳. نصب وردپرس روی هاست: Softaculous یک‌کلیکی / دستی (zip + DB + wp-config)
۴. انتقال: All-in-One WP Migration / Duplicator یا دستی:
   zip پوشه wp-content + wp db export + Better Search Replace دامنه
۵. بعد مهاجرت: AutoSSL → برداشتن تیک سئو (گوگل ایندکس کنه!)
   → Permalinks Save → تست فرم/درگاه/API → ثبت در GSC → بکاپ دوباره

# ─── ابزارهای سی‌پنل (فصل ۲ و ۱۸) ───
File Manager              ← مدیریت فایل‌های سرور، آپلود و Extract
MySQL Databases           ← ساخت دیتابیس + کاربر + اتصال هر دو با دسترسی کامل
phpMyAdmin                ← Import/Export دیتابیس؛ جدول‌های wp_posts و wp_postmeta
SSL/TLS Status            ← Run AutoSSL (گواهی رایگان Let's Encrypt)
Softaculous               ← نصب یک‌کلیکی وردپرس

# ─── ستون‌های ایران‌سازی (فصل ۱۲ و ۱۸) ───
تومان + تقویم شمسی        ← پلاگین فارسی‌ساز (WP-Parsi و...)
درگاه پرداخت              ← زرین‌پال / زیبال / پی‌پینگ (واسط)؛ مستقیم بانکی = انماد لازم
انماد (enamad.ir)         ← نماد اعتماد الکترونیکی؛ قرار دادن اسکریپت در فوتر
پنل SMS (کاوه‌نگار/ملی)   ← اطلاع‌رسانی خودکار سفارش و کد تایید (OTP)
نقشه محلی                 ← Google Business + نشان + بلد با NAP یکسان (فصل ۸)
```

---

## ۲۰.۳ — چیت‌شیت Headless (GraphQL + REST + Next.js)

```graphql
# ─── WPGraphQL (فصل ۱۵) ───
query GetPosts($first: Int!) {
  posts(first: $first) {
    pageInfo { hasNextPage endCursor }
    nodes {
      id slug title date excerpt
      featuredImage { node { sourceUrl altText } }
      categories { nodes { name slug } }
    }
  }
}

query GetPost($slug: ID!) {
  post(id: $slug, idType: SLUG) {
    title content date
    author { node { name } }
    featuredImage { node { sourceUrl } }
  }
}

query GetProjects {
  projects(first: 20) {
    nodes {
      slug title
      featuredImage { node { sourceUrl } }
      projectFields { year demoUrl technologies }   # نیازمند WPGraphQL for ACF
      techStack { nodes { name } }                  # Taxonomy
    }
  }
}
```

```ts
// ─── الگوهای طلایی Next.js (فصل ۱۶ و ۱۷) ───
export const revalidate = 60;                        // ISR — محتوا تازه بدون بیلد مجدد
export async function generateStaticParams() { ... } // پیش‌ساخت مسیرهای SSG
const { slug } = await params;                       // params توی Next 15+ یک Promise است!
if (!post) notFound();                               // 404 تمیز
dangerouslySetInnerHTML={{ __html: post.content }}   // HTML امنِ تولیدشده توی پنل خودت
(await draftMode()).enable();                        // فعال‌سازی Draft Preview
const isDraft = (await draftMode()).isEnabled;       // بررسی حالت پیش‌نویس
revalidatePath("/blog");                             // باطل کردن فوری کش با Webhook
```

```bash
# ─── WP REST API سریع (فصل ۱۴) ───
GET  /wp-json/wp/v2/posts?slug=xxx&per_page=10
GET  /wp-json/wp/v2/projects                         # نیازمند show_in_rest => true
POST /wp-json/wp/v2/messages -u "user:app-pass"      # ثبت فرم تماس در CPT پیام‌ها
هدر X-WP-Total                                       # تعداد کل رکوردها برای Pagination
```

---

## ۲۰.۴ — گلاساری فارسی–انگلیسی

<div class="longtable" markdown="1">

| انگلیسی | فارسی | تعریف یک‌جمله‌ای |
|---|---|---|
| CMS | سامانه مدیریت محتوا | پنل آماده‌ای که مشتری بدون کد زدن باهاش محتوا می‌ذاره |
| Domain / TLD | دامنه / پسوند | آدرس سایت — `.ir` از ایرنیک، `.com` جهانی |
| Hosting | هاست | کامپیوتر میزبان فایل‌ها و دیتابیس سایت |
| DNS / Nameserver | دی‌ان‌اس / سرور نام | دفتر تلفن اینترنت: رکوردهای `A`، `CNAME`، `MX`، `NS`، `TXT` |
| SSL / HTTPS | گواهی امنیتی | رمزنگاری مسیر کاربر تا سرور — رایگان با Let's Encrypt |
| cPanel / File Manager | سی‌پنل | کنترل‌پنل گرافیکی هاست برای فایل‌ها، دیتابیس و SSL |
| Post / Page | نوشته / برگه | محتوای زمان‌دار وبلاگی / صفحه ثابت سایت |
| Gutenberg / Block | گوتنبرگ / بلوک | ادیتور مدرن وردپرس بر پایه بلوک‌های Reactی |
| Theme (Block/Classic) | تم بلوکی / کلاسیک | ظاهر سایت — نسل جدید با Site Editor |
| Child Theme | تم فرزند | لایه امن تغییرات کد تو، جدا از آپدیت‌های تم مادر |
| Plugin | افزونه | بسته افزودن قابلیت جدید (مثل پکیج `npm`) |
| Page Builder | صفحه‌ساز | ابزار بصری مثل Elementor برای طراحی با سطر و ستون |
| Mega Menu | مگامنو | زیرمنوی پهن چندستونه برای سایت‌های پرمحتوا |
| Favicon / Site Icon | آیکون سایت | لوگوی کوچک کنار تب مرورگر |
| SEO / Meta Title | سئو / عنوان متا | دیده‌شدن توی گوگل؛ مهم‌ترین تگ نتیجه جستجو |
| Sitemap | نقشه سایت | فهرست XML همه صفحات برای ربات‌های گوگل |
| Search Console | سرچ کنسول | پنل رایگان گوگل برای ایندکس و گزارش خطاها |
| WooCommerce | ووکامرس | پلاگین فروشگاه کامل: محصول، سبد، ارسال و سفارش |
| Variable Product | محصول متغیر | محصول دارای گزینه‌هایی مثل رنگ و سایز با قیمت جدا |
| Payment Gateway | درگاه پرداخت | درگاه واسط (زرین‌پال، زیبال، پی‌پینگ) یا مستقیم بانکی |
| Enamad | انماد | نماد اعتماد الکترونیکی — پیش‌نیاز درگاه مستقیم |
| SMS Panel | پنل پیامک | ارسال پیامک خودکار سفارش و کد تایید |
| Role | نقش کاربری | سطح دسترسی: Subscriber تا Administrator — مشتری = `Editor` |
| Slug | نامک | بخش آخر و تمیز آدرس URL — کلید Routing توی Next.js |
| CPT (Custom Post Type) | نوع پست سفارشی | موجودیت جدید مثل «پروژه» یا «محصول» در کنار پست و برگه |
| Custom Field / ACF | فیلد سفارشی | فیلدهای دقیق ساخت‌یافته (سال، لینک دمو، گالری...) |
| Taxonomy | طبقه‌بندی | دسته‌بندی یا برچسب سفارشی برای فیلتر کردن CPTها |
| WP-CLI | خط فرمان وردپرس | مدیریت سریع سایت، دیتابیس و مهاجرت از ترمینال |
| Hook (Action / Filter) | قلاب | نقاط اتصال کد تو به چرخه اجرای هسته بدون تغییر Core |
| WP REST API | — | خروجی JSON پیش‌فرض در `/wp-json/wp/v2/...` |
| Application Password | رمز برنامه | توکن امن و قابل‌لغو برای احراز هویت API (مثل PAT) |
| WPGraphQL / GraphiQL | — | سرور GraphQL وردپرس و محیط تست کوئری‌ها |
| Headless | بدون سر (فرانت جدا) | وردپرس = بک‌اند و پنل؛ فرانت = اپ Next.js |
| ISR / revalidate | بازاعتبارسنجی تدریجی | تازه کردن صفحات کش‌شده بدون بیلد و دپلوی مجدد |
| Draft Mode | حالت پیش‌نویس | نمایش نوشته‌های منتشرنشده توی فرانت Next.js برای کارفرما |
| Maintenance Mode | حالت تعمیر | صفحه موقت `503` حین تعمیرات یا مهاجرت |
| Staging | محیط تست | کپی ایزوله سایت برای تست آپدیت‌ها قبل از انتشار روی Live |
| CDN | شبکه توزیع محتوا | کش لبه و لایه دفاعی (مثل Cloudflare) |
| SMTP | — | سرور واقعی ارسال ایمیل (تنظیم با WP Mail SMTP) |
| Retainer | قرارداد نگهداری | اشتراک ماهانه آپدیت، بکاپ، امنیت و گزارش |

</div>

---

## ۲۰.۵ — فرهنگ اصطلاحات عامیانه WordPress و Headless (Dev Slang Glossary) 😎

این اصطلاحاتی که توی چت‌های دولوپرها، شرکت‌ها و فروم‌های وردپرسی می‌شنوی، معنی واقعی‌شون به زبان خودمانی اینه:

| اصطلاح (Slang) | ترجمه و حس‌وحالش | کِی می‌شنویش؟ |
|---|---|---|
| **WSOD (White Screen of Death)** | صفحه سفید مرگ! 💀 | یه خطای PHP یا پلاگین خراب کل سایت رو سفید خالی نشون می‌ده |
| **Nulled Plugin / Theme** | افزونه کرک‌شده و مشکوک ☠️ | نسخه پولی که یکی کرکش کرده — ۹۰٪ مواقع توش تروجان و درِ پشتی قایم شده! |
| **Plugin Bloat** | ورم پلاگینی! | سایتی که ۴۰ تا پلاگین روش نصبه و مثل لاک‌پشت باز می‌شه |
| **Flush Permalinks** | رفرش کردن آدرس‌ها | وقتی CPT جدید ۴۰۴ می‌ده و با یه بار Save توی Permalinks معجزه‌آسا درست می‌شه! |
| **Don't hack Core!** | به هسته دست نزن! | قانون مقدس وردپرس: هر تغییری فقط توی Child Theme یا Plugin با Hook |
| **Staging** | اتاق پرو قبل از مهمونی | کپی آزمایشی سایت که آپدیت‌های گنده رو اول اونجا تست می‌کنی |
| **Child Theme** | طلق محافظ روی کتاب | پوسته‌ای که کد خودت رو توش می‌نویسی تا آپدیت تم مادر نپروندش |
| **Serialized Data** | داده بسته‌بندی‌شده PHP | فرمتی که Search-Replace معمولی خرابش می‌کنه؛ پس ابزار درست (WP-CLI / Better Search Replace) لازمه! |
| **On-Demand Revalidate** | بیدار کردن فوری کش ⚡ | به جای ۶۰ ثانیه صبر برای ISR، Webhook همون ثانیه انتشار کش رو تازه می‌کنه |
| **Ship & Maintain** | تحویل بده و نگهش دار 💰 | تحویل پروژه پایان کار نیست؛ درآمد واقعی از Retainer ماهانه میاد |

---

## ۲۰.۶ — گیرهای کلاسیک و علاج فوری

| مشکل رایج | علاج قطعی |
|---|---|
| CPT توی پنل یا آدرس نیامد | کد ثبت رو چک کن ← `Settings → Permalinks → Save` |
| CPT توی REST API خطای `404` داد | `'show_in_rest' => true` یادت رفته! (فصل ۱۰) |
| فیلدهای ACF توی GraphQL نیستن | پلاگین **WPGraphQL for ACF** نصب و فعال + تیک `Show in GraphQL` توی Field Group روشن شه (فصل ۱۵) |
| عکس توی `next/image` لود نشد | `remotePatterns` (و `dangerouslyAllowLocalIP` توی توسعه لوکال) در `next.config.ts` (فصل ۱۷) |
| محتوای جدید توی Next.js ظاهر نمی‌شه | مقدار `revalidate` رو چک کن یا توی Production با `npm run build` / Webhook تست بگیر |
| Draft Preview خالیه یا `401` می‌ده | `PREVIEW_SECRET` دو طرف یکیه؟ `WP_USER` و `WP_APP_PASSWORD` درستن؟ |
| صفحه سفید شد (**WSOD**) | `wp plugin deactivate --all` ← روشن کردن `WP_DEBUG` یا برگردوندن Snapshot |
| بعد از مهاجرت عکس‌ها و لینک‌ها شکستن | **Better Search Replace** (یا `wp search-replace`) روی تمام جدول‌ها اجرا نشده (فصل ۱۸) |
| بعد از مهاجرت همه صفحات داخلی `404` شدن | `Settings → Permalinks → Save` برای بازنویسی `.htaccess` |
| ایمیل‌های سفارش یا فرم نمی‌رسن | تنظیم **WP Mail SMTP** با ایمیل واقعی هاست و گرفتن تیک سبز Email Test (فصل ۱۳) |
| درگاه پرداخت سفارش رو تایید نمی‌کنه | SSL فعاله؟ Merchant ID درسته؟ دامنه ثبت‌شده توی درگاه با دامنه سایت یکیه؟ |
| محصول متغیر گزینه انتخاب نداره | توی Attributes تیک `Used for variations` رو بزن، Save کن، بعد تب Variations ← Generate ⭐ |
| سایت هک شد / ریدایرکت اسپم گرفت | اسکن Wordfence یا ریستور آخرین بکاپ تمیز + عوض کردن **همه** رمزها (فصل ۱۳) |

---

## ۲۰.۷ — نقشه راه تو بعد از این دوره

```mermaid
flowchart LR
    A["الان: وردپرس کامل + Headless ✅"] --> B["۳ نمونه‌کار آنلاین:<br/>شرکتی / فروشگاه / Headless"]
    B --> C["اولین مشتری:<br/>فروش بسته + قرارداد نگهداری"]
    C --> D["ارتقای فنی:<br/>GraphQL Codegen + WooGraphQL"]
    D --> E["بازار جهانی:<br/>پروژه‌های ریموت دلاری Headless 🚀"]
    style A fill:#2271b1,color:#fff
    style E fill:#22c55e,color:#fff
```

**سه توصیه پایانی از مربی:**
1. **پروژه Headless خودت رو آنلاین کن:** دپلوی واقعی `wp-headless` روی Vercel با داده‌های واقعی + لینک بالاتوی رزومه و یه Case Study انگلیسی — توی بازار ایران این ترکیب کمیاب و فوق‌العاده پول‌سازه!
2. **انضباط نگهداری رو جدی بگیر:** آپدیت، بکاپ ۳-۲-۱، رمز قوی، Wordfence و پلاگین کم — ۹۰٪ آرامش خیال تو و مشتری همین‌هاست.
3. **مستندات رسمی رو دم دست بذار:** `developer.wordpress.org`، `wpgraphql.com/docs` و داکیومنت WooCommerce با دانشی که الان داری کاملاً برات خوانا شدن.

---

## ✅ جمع‌بندی فصل

- چیت‌شیت دستورات WP-CLI، REST، GraphQL و Next.js همیشه کنار مانیتورت باشه — قرار نیست همه‌چیز رو حفظ کنی، کافیه بدونی کجا دنبالش بگردی!
- فرهنگ اصطلاحات فنی (Dev Slang) و جدول خطاهای کلاسیک، توی مصاحبه و وسط بحران پروژه مثل نقشه نجات عمل می‌کنن.

## 📝 تمرین پایانی (چالش فارغ‌التحصیلی 🎓)

1. توی **۳۰ روز آینده** این سه تا ماموریت رو واقعی ببند:
   - هر ۳ نمونه‌کار دوره (**سایت شرکتی «برق‌آسا»**، **فروشگاه ووکامرس** و **اپ Headless `wp-headless`**) رو کامل و ترجیحاً آنلاین کن.
   - یک بار چرخه کامل مهاجرت و بازیابی بکاپ UpdraftPlus رو توی Local شبیه‌سازی کن تا ترست برای همیشه بریزه.
   - منوی سه بسته خدماتی + پیش‌فاکتور نمونه فصل ۱۹ رو آماده کن و برای اولین پروژه واقعی پیشنهاد بفرست!

<details><summary>جواب‌ها</summary>

- معیار فارغ‌التحصیلی تو خیلی ساده‌ست: هر وقت تونستی بدون ترس به مشتری بگی «پنل محتوا دست خودت با راحتی وردپرس، و سرعت و طراحی سایتت با استاندارد Next.js»، یا یه فروشگاه کامل ایرانی با درگاه و پیامک و انماد رو ظرف چند روز تحویل بدی — تو دیگه فقط یه کدنویس نیستی؛ یه مهندس آماده بازار کاری!

</details>

دمت گرم که تا آخر فصل ۲۰ اومدی! سفر پنج‌گانه‌ات کامل شد: PostgreSQL+Prisma ✅ → Git/GitHub ✅ → CLI ✅ → Docker ✅ → WordPress کامل + Headless ✅. برو بازار رو بترکون! 🎉🚀
