# فصل ۱۱ — PHP برای دولوپر JS: خواندن کد وردپرس و اولین پلاگین

> 🎯 **هدف این فصل:** قرار نیست متخصص PHP بشی! قراره دقیقاً همون‌قدری PHP یاد بگیری که (۱) کد تم‌ها و پلاگین‌های وردپرس رو راحت *بخونی*، (۲) فلسفه **Hooks** (قلاب‌ها) رو عمیق بفهمی، و (۳) **اولین پلاگین واقعی و کاربردی خودت** رو بنویسی. با ذهنیت JS/TS که داری، خیلی سریع‌تر از چیزی که فکرش رو می‌کنی می‌گیریش!

---

## ۱۱.۱ — PHP در ۵ دقیقه (مقایسه مستقیم با JavaScript)

PHP در عمل خیلی شبیه JavaScriptه، فقط متغیرهاش کلاه `$` سرشونه و رشته‌هاش با نقطه `.` به هم می‌چسبن:

| مفهوم | توی JavaScript | توی PHP |
|---|---|---|
| تعریف متغیر | `let x = 1;` | `$x = 1;` ← همیشه با `$` |
| چسباندن رشته | `'a' + b` | `"a" . $b` ← نقطه جای `+` |
| آرایه ساده | `[1, 2]` | `[1, 2]` |
| آبجکت / دیکشنری | `{ a: 1 }` | `['a' => 1]` ← آرایه انجمنی با `=>` |
| تابع | `function f(a) {}` | `function f($a) {}` |
| چاپ خروجی | `console.log(...)` | `echo` / `print_r` |
| شرط و حلقه | `if / for / foreach` | عین هم! |
| Template String | `` `hi ${name}` `` | `"hi $name"` (فقط توی دابل‌کوتیشن) |

```php
$projects = ['shop', 'blog'];
foreach ($projects as $p) {
  echo "پروژه: $p <br>";
}

$user = ['name' => 'Ali', 'role' => 'editor'];
echo $user['name'];       // Ali
```

باقی جزئیات وسط کار خودشون جا می‌افتن — بریم سراغ جاهایی که قلب وردپرس توشن!

---

## ۱۱.۲ — Template Hierarchy: وردپرس چطور می‌فهمه کدوم فایل رو نشون بده؟

وقتی کاربری یه آدرس رو باز می‌کنه، وردپرس مثل کسی که لباس مهمونی انتخاب می‌کنه، از **مخصوص‌ترین** فایل شروع می‌کنه و اگه پیداش نکرد می‌ره سراغ **عمومی‌ترها** (تا برسه به لباس روزمره یعنی `index.php`!):

```mermaid
flowchart LR
    U["URL: /projects/my-app/"] --> Q["تک‌مطلب از CPT project"] --> F1["single-project.php<br/>(اختصاصی CPT)"]
    Q -->|"نبود"| F2["single.php<br/>(عمومی پست‌ها)"] -->|"نبود"| F3["index.php<br/>(آخرین پناه — همیشه هست)"]
    H["URL: /projects/ (آرشیو)"] --> G1["archive-project.php"] -->|"نبود"| G2["archive.php"] --> G3["index.php"]
    style F1 fill:#22c55e,color:#fff
    style F3 fill:#64748b,color:#fff
```

قاعده خیلی ساده‌ست: `single-{posttype}.php` برای صفحه تک‌مطلب و `archive-{posttype}.php` برای صفحه لیست آرشیو. (توی تم‌های بلوکی هم همین اسم‌ها توی Site Editor هستن.)

---

## ۱۱.۳ — The Loop (حلقه): قلب نمایش لیست در تم‌های PHP

توی تم‌های کلاسیک برای نشون دادن لیست پست‌ها، این الگوی معروف رو همه‌جا می‌بینی:

```php
<?php if (have_posts()) : ?>
  <?php while (have_posts()) : the_post(); ?>
    <h2><a href="<?php the_permalink(); ?>"><?php the_title(); ?></a></h2>
    <div><?php the_excerpt(); ?></div>
  <?php endwhile; ?>
<?php else : ?>
  <p>چیزی یافت نشد</p>
<?php endif; ?>
```

معادل دقیقش توی ذهن JS تو:

```ts
if (posts.length) {
  for (const post of posts) {
    console.log(post.title, post.permalink);
  }
} else {
  console.log("چیزی یافت نشد");
}
```

فقط همین بود! یه حلقه `posts.map` که توابع آماده وردپرس (`the_title()`، `the_permalink()`) رو صدا می‌زنه.

---

## ۱۱.۴ — Hooks: سیستم رویداد وردپرس ⭐ (مهم‌ترین مفهوم این فصل)

تصور کن یه خط مونتاژ کارخانه ماشین‌سازی داره حرکت می‌کنه. تو حق نداری خط اصلی کارخانه رو بشکونی، ولی مهندس کارخانه هزار تا **قلاب** روی خط گذاشته که بتونی ابزار خودت رو آویزون کنی!

**Hook / Action / Filter** (قلاب‌های وردپرس — نقاطی که کدت رو آویزون می‌کنی به چرخه اجرا، بدون اینکه یک خط به هسته وردپرس دست بزنی!):

| نوع قلاب | کی صدا زده می‌شه؟ | چیزی برمی‌گردونه؟ | معادل توی ذهن تو |
|---|---|---|---|
| **Action** (اکشن / اقدام) | «وقتی اتفاق X افتاد، این کار رو هم انجام بده» | نه — فقط اجرا می‌کنه | `addEventListener` / Event Handler |
| **Filter** (فیلتر / پالایش) | «این مقدار داره از این در رد می‌شه؛ بگیر، تغییرش بده و پس بده» | **حتماً بله!** (`return`) | Middleware / Pipe |

```php
// Action: وقتی وردپرس مقداردهی اولیه شد، CPT من رو هم ثبت کن
add_action('init', function () {
  register_post_type('project', [ /* ... فصل ۱۰ ... */ ]);
});

// Filter: آخر عنوان پروژه‌ها موقع نمایش یه ایموجی بچسبون
add_filter('the_title', function ($title, $id) {
  if (get_post_type($id) === 'project') {
    return $title . ' 🚀';
  }
  return $title;   // ⚠️ توی Filter همیشه مقدار رو return کن، وگرنه همه‌چی غیب می‌شه!
}, 10, 2);         // 10 = اولویت اجرا | 2 = تعداد آرگومان‌هایی که می‌گیریم
```

با همین دو تا تابع (`add_action` و `add_filter`) کل وردپرس باز و توسعه‌پذیره!

---

## ۱۱.۵ — ساخت اولین پلاگین واقعی تو: «تکمیل خودکار سال پروژه»

توی فصل ۷ دیدی پلاگین فقط یه فایل PHP با هدر مشخصه. حالا یکی بسازیم که کار واقعی انجام بده: هر وقت یه پروژه جدید منتشر شد و فیلد `year` توش خالی بود، خودکار سال جاری رو بذاره توش!

مسیر `wp-content/plugins/my-tools/my-tools.php` رو بساز:

```php
<?php
/**
 * Plugin Name: My Headless Tools
 * Description: ابزارهای اختصاصی پروژه Headless من
 * Version: 1.0.0
 */

// هر وقت پست از نوع project ذخیره شد، اگر فیلد سال خالی بود، سال جاری رو بذار
add_action('save_post_project', function ($post_id) {
  if (get_post_status($post_id) !== 'publish') return;
  if (!function_exists('get_field')) return;            // ایمنی: اگر ACF غیرفعال بود سایت نترکه!
  if (!empty(get_field('year', $post_id))) return;
  update_field('year', (int) date('Y'), $post_id);
});
```

برو پنل ← افزونه‌ها ← **My Headless Tools** رو **Activate** کن ← یه پروژه جدید بدون فیلد سال بساز و Publish بزن ← دوباره بازش کن: سال خودش پر شده! 🎉

> ⚠️ **سه قانون مهندسی پلاگین:** (۱) هرگز فایل‌های هسته وردپرس رو ویرایش نکن — همه‌چیز با Hook؛ (۲) کدهای پروژه‌ت رو ببر توی پلاگین اختصاصی یا تم فرزند؛ (۳) قبل از تست کد جدید توی Local یه **Snapshot** بگیر.

---

## ۱۱.۶ — ابزارهای دیباگ سریع (جایگزین `console.log`)

```php
// نمایش خوانای متغیر توی صفحه (موقت برای تست):
echo '<pre>'; print_r($data); exit;

// نوشتن امن توی فایل لاگ (wp-content/debug.log):
error_log(print_r($data, true));
```

برای اینکه فایل `debug.log` فعال بشه، این دو تا خط رو توی `wp-config.php` لوکال بذار:

```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
```

---

## ✅ جمع‌بندی فصل

- **PHP** برای تو یعنی JS با `$` اول متغیرها، `.` به جای `+` و `=>` توی آرایه انجمنی.
- **Template Hierarchy**: وردپرس از فایل اختصاصی (`single-project.php`) می‌ره سمت عمومی (`index.php`).
- **The Loop** همون `posts.map(...)` برای نمایش لیست نوشته‌هاست.
- **Hooks**: **`Action`** برای انجام یه کار سر یک رویداد؛ **`Filter`** برای دستکاری یه داده و برگردوندنش (`return`).
- اولین پلاگینت با قلاب `save_post_project` آماده است و به کارت توی Headless هم میاد!

## 📝 تمرین فصل ۱۱

1. توی پوشه یه تم کلاسیک، فایل `single.php` رو پیدا کن و بخش **The Loop** رو توش ببین و روی کاغذ به JS تبدیلش کن.
2. پلاگین `My Headless Tools` رو بساز، فعال کن و تست کن ببین فیلد `year` خالی واقعاً خودکار پر می‌شه؟
3. یه `add_filter` روی `the_content` بنویس که انتهای متن پروژه‌ها (توی نمایش سایت، نه API) عبارت «ساخته شده با ❤️» رو اضافه کنه.
4. (چالش) `WP_DEBUG_LOG` رو توی `wp-config.php` لوکال روشن کن و با یه Action روی `wp_insert_post` عنوان پست جدید رو توی `wp-content/debug.log` لاگ بگیر.

<details><summary>جواب‌ها</summary>

```php
// جواب تمرین ۳:
add_filter('the_content', function ($content) {
  if (get_post_type() === 'project' && is_singular('project')) {
    return $content . '<p>ساخته شده با ❤️</p>';
  }
  return $content;
});
```
- حواست باشه فیلتر `the_content` روی رندر صفحات سایت اعمال می‌شه و اگه `return $content;` رو برای بقیه پست‌ها یادت بره، کل متن سایت غیب می‌شه!

</details>

➡️ **فصل بعد:** [فصل ۱۲ — ووکامرس: فروشگاه کامل](./12-woocommerce.md) — بریم بزرگ‌ترین بازار کار وردپرس در ایران رو فتح کنیم: ساخت فروشگاه با درگاه پرداخت!
