# فصل ۱۵ — WPGraphQL: کوئری دقیق از وردپرس ⭐

> 🎯 **هدف این فصل:** پلاگین **WPGraphQL** رو نصب می‌کنیم تا وردپرس تبدیل بشه به یه سرور **GraphQL** کامل و سریع. توی محیط **GraphiQL** یاد می‌گیری با یک کوئری تمیز: لیست پست‌ها + عکس شاخص، **CPT** + فیلدهای **ACF** و حتی منوهای سایت رو توی یه سینی واحد بگیری — این فصل ستون فقرات پروژه Next.js فصل ۱۶ هست!

---

## ۱۵.۱ — GraphQL در ۶۰ ثانیه (سفارش دقیق به جای بوفه شلوغ!)

توی فصل ۱۴ دیدی که REST API مثل بوفه است — یا کلی داده اضافه میده یا مجبورت می‌کنه چند بار برگردی برای عکس‌ها (**N+1**). اما توی **GraphQL**، تو دقیقاً یه لیست سفارش می‌نویسی و سرور همون شکل رو روی **یک سینی** تحویلت می‌ده:

```text
تو می‌پرسی (شکل دلخواه):                  سرور جواب می‌ده (دقیقاً همون شکل):
{                                          {
  posts {                                    "posts": {
    nodes {                                    "nodes": [
      title                                      { "title": "..." },
      featuredImage { node { sourceUrl } }       { "featuredImage": { ... } }
    }                                          ]
  }                                          }
}                                          }
```

```mermaid
flowchart LR
    R["REST (فصل ۱۴)<br/>درخواست پست‌ها + ۱۲ درخواست جدا برای عکس‌ها<br/>+ دریافت کل متن اضافه"] -.->|"مشکل Over-fetch و N+1"| WP["بک‌اند وردپرس"]
    G["WPGraphQL (فصل ۱۵)<br/>یک کوئری دقیق به /graphql"] -->|"پست + عکس + دسته + ACF در یک پاسخ ✅"| WP
    style G fill:#22c55e,color:#fff
    style WP fill:#2271b1,color:#fff
```

---

## ۱۵.۲ — نصب WPGraphQL و کار با GraphiQL IDE

1. توی پنل برو به **افزونه‌ها ← افزودن** ← **`WPGraphQL`** رو نصب و **Activate** کن.
2. توی منوی پنل یه بخش جدید اضافه می‌شه به اسم **GraphQL ← GraphiQL IDE** (پلی‌گراند تعاملی کوئری — همون Postman/Swagger اختصاصی GraphQL، با مستندات زنده کنار صفحه!).

اولین کوئری‌ات رو توش بزن و `Ctrl + Enter` (یا دکمه Play) رو فشار بده:

```graphql
{
  posts(first: 3) {
    nodes {
      id
      slug
      title
      date
    }
  }
}
```

همون لحظه خروجی تمیز JSON رو می‌بینی! نوار **Docs** سمت راست/چپ GraphiQL هم مثل نقشه گنج کل **Schema** (ساختار داده‌های سایتت) رو نشون می‌ده.

---

## ۱۵.۳ — کوئری لیست: پست + عکس شاخص + دسته‌ها در یک درخواست

همون کاری که توی REST باعث دردسر N+1 می‌شد، اینجا توی یه کوئری قشنگ جمع می‌شه:

```graphql
{
  posts(first: 6) {
    pageInfo {
      hasNextPage
      endCursor
    }
    nodes {
      id
      slug
      title
      date
      excerpt
      featuredImage {
        node {
          sourceUrl
          altText
          mediaDetails { width height }
        }
      }
      categories {
        nodes { name slug }
      }
    }
  }
}
```

همه‌چیز — عنوان، عکس شاخص با عرض و ارتفاع، و دسته‌بندی — توی **یه درخواست** اومد! (`pageInfo` و `endCursor` هم برای Pagination صفحه‌بندی Cursor-based توی Next.js هستن.)

---

## ۱۵.۴ — کوئری تک‌پست با Slug (برای صفحه جزئیات)

```graphql
{
  post(id: "my-first-post", idType: SLUG) {
    id
    slug
    title
    date
    content            # HTML آماده بلوک‌های گوتنبرگ
    author {
      node { name }
    }
    featuredImage { node { sourceUrl altText } }
  }
}
```

پارامتر `idType: SLUG` یعنی با همون کلیدی که از آدرس URL توی Next.js می‌گیریم پیداش کن!

---

## ۱۵.۵ — CPT و فیلدهای ACF در GraphQL ⭐

CPT پروژه‌ها (فصل ۱۰) اگه `show_in_graphql` یا پیش‌فرض‌های WPGraphQL براش ست باشه (یا توی تنظیمات CPT UI / کد ثبت شه، مثل `'show_in_graphql' => true, 'graphql_single_name' => 'project', 'graphql_plural_name' => 'projects'`) توی Schema ظاهر می‌شه.

و یه نکته بسیار مهم فنی درباره **ACF**: توجه کن که نسخه‌های جدید **ACF** پشتیبانی از **REST API** (`Show in REST API`) رو به‌صورت پیش‌فرض و داخلی دارن، اما برای اکسپوز شدن فیلدهای ACF توی **GraphQL** همچنان نصب و فعال‌سازی پلاگین **WPGraphQL for ACF** ضروریه (و بعدش توی ویرایش Field Group گزینه **Show in GraphQL** رو روشن می‌کنی).

کوئری واقعی پروژه‌ها همراه با فیلدهای ACF و Taxonomy:

```graphql
{
  projects(first: 10) {
    nodes {
      id
      slug
      title
      date
      featuredImage { node { sourceUrl altText } }
      projectFields {            # گروه فیلدهای ACF تو
        year
        demoUrl
        technologies
        gallery {
          nodes { sourceUrl altText }
        }
      }
      techStack {                # Taxonomy اختصاصی فصل ۱۰
        nodes { name slug }
      }
    }
  }
}
```

ببین JSON خروجی دقیقاً همون شکلیه که توی کامپوننت TypeScript / React می‌خوای — بدون هیچ کد تبدیل اضافه‌ای!

---

## ۱۵.۶ — گرفتن منوها و برگه‌ها در یک درخواست

```graphql
{
  menus(where: { location: PRIMARY }) {   # یا: menus(first: 5) { nodes { name ... } }
    nodes {
      name
      menuItems {
        nodes { label url parentId }
      }
    }
  }
  pages(first: 20) {
    nodes { slug title }
  }
}
```

---

## ۱۵.۷ — نکته‌های طلایی WPGraphQL در عمل

| نکته | چرا مهمه؟ |
|---|---|
| آدرس **Endpoint** | نقطه اتصال سایت تو `http://wp-course.local/graphql` هست — دقیقاً همینو می‌دیم به Next.js |
| خواندن پیش‌نویس‌ها | WPGraphQL با **Application Password** (فصل ۱۴) هم کار می‌کنه — برای Preview Mode فصل ۱۷ |
| `first: N` | به جای `per_page` در REST، از Pagination با `first` و `after: endCursor` استفاده می‌کنه |
| کش در Production | پلاگین **WPGraphQL Smart Cache** توی سایت زنده سرعت کوئری‌ها رو فوق‌العاده بالا می‌بره |

---

## ✅ جمع‌بندی فصل

- **WPGraphQL** وردپرس رو می‌کنه یه سرور GraphQL توی آدرس `/graphql`؛ **GraphiQL IDE** محیط تست و مستندات زنده توئه.
- لیست نوشته‌ها همراه با `featuredImage` و `categories` توی یه کوئری میاد؛ تک‌پست با `idType: SLUG`.
- برای دیدن فیلدهای ACF در GraphQL، علاوه‌بر خود WPGraphQL حتماً **WPGraphQL for ACF** رو نصب و `Show in GraphQL` رو فعال کن.
- اگه CPT با کد ثبت کردی، حواست به `'show_in_graphql' => true` و اسم‌های مفرد/جمع GraphQL هم باشه.

## 📝 تمرین فصل ۱۵ (کوئری‌های مستقیم برای فصل ۱۶!)

1. **WPGraphQL** رو نصب و فعال کن و توی **GraphiQL IDE** کوئری ۳ پست اول رو اجرا کن.
2. کوئری لیست پست‌ها رو همراه با `featuredImage` (`sourceUrl`, `altText`) و `categories` تست کن.
3. کوئری تک‌پست رو با `idType: SLUG` برای پست `my-first-post` بزن.
4. **WPGraphQL for ACF** رو نصب و فعال کن، توی Field Group پروژه گزینه `Show in GraphQL` رو روشن کن (اگه CPT با کد ساختی `'show_in_graphql' => true` رو هم به `register_post_type` اضافه کن) و کوئری `projects` با `projectFields` رو بزن!
5. کوئری `menus` رو بزن و خروجی آیتم‌های منوت رو ببین.
6. (کشف آزاد) توی پنل **Docs** سمت راست GraphiQL، فیلد `mediaItems` رو پیدا کن و ببین چطور کل کتابخانه رسانه رو یک‌جا می‌گیری.

<details><summary>جواب‌ها</summary>

- پلاگین **WPGraphQL for ACF** رو نصب و فعال کن، سپس توی ویرایش Field Group گزینه `Show in GraphQL` رو روشن کن (یادت باشه تنظیم داخلی ACF یعنی `Show in REST API` فقط برای RESTه و GraphQL بدون WPGraphQL for ACF فیلدها رو نشون نمی‌ده!).
- یادآوری مهم برای CPT کدنویسی‌شده در فصل ۱۰: توی آرایه `register_post_type('project', [...])` حتماً این سه خط رو اضافه کن تا توی GraphQL ظاهر بشه:
```php
'show_in_graphql'     => true,
'graphql_single_name' => 'project',
'graphql_plural_name' => 'projects',
```
- بعدش توی GraphiQL صفحه رو رفرش کن تا Schema تازه بشه و با `Ctrl + Space` autocomplete فیلدها رو ببینی!

</details>

➡️ **فصل بعد:** [فصل ۱۶ — Next.js + وردپرس: پروژه Headless کامل](./16-nextjs-headless.md) — لحظه موعود رسید! اپ Next.js رو به وردپرس لوکالت وصل می‌کنیم!
