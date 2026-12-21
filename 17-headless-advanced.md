# فصل ۱۷ — Headless پیشرفته: Preview، فرم‌ها، SEO، تصاویر و دپلوی

> 🎯 **هدف این فصل:** اینجا دمو رو تبدیل می‌کنیم به **محصول واقعیِ قابل تحویل به مشتری**! چهار قابلیت حرفه‌ای که هر کارفرما توی Headless می‌خواد: **Draft Preview** (دیدن پیش‌نویس قبل از انتشار)، **فرم تماس** متصل به پنل وردپرس، **سئوی کامل با داده Yoast**، بهینه‌سازی عکس‌ها با **`next/image`** و دپلوی روی **Vercel** همراه با Webhook به‌روزرسانی آنی!

---

## ۱۷.۱ — Preview Mode: سرک کشیدن پشت پرده قبل از انتشار! ⭐

مشکل چیه؟ نوشته‌های در حالت **Draft** (پیش‌نویس) توی API عمومی نمیان تا بقیه نبیننشون. اما سردبیر یا مشتری قبل از زدن دکمه Publish می‌خواد ببینه مقاله‌اش توی ظاهر واقعی Next.js چطوری افتاده!

راه‌حل: **Draft Mode** (حالت پیش‌نویس — یه درِ پشتی با کلید مخفی که فقط نویسنده با لینک اختصاصی بتونه پیش‌نویس رو ببینه!).

**گام ۱ — Route Handler:** فایل `src/app/api/preview/route.ts`:

```ts
import { draftMode } from "next/headers";
import { redirect } from "next/navigation";
import { NextRequest } from "next/server";

export async function GET(req: NextRequest) {
  const secret = req.nextUrl.searchParams.get("secret");
  const slug = req.nextUrl.searchParams.get("slug") ?? "";

  // کلید مخفی رو چک کن تا هر کسی با لینک شانسی نتونه پیش‌نویس ببینه!
  if (secret !== process.env.PREVIEW_SECRET) {
    return new Response("Invalid secret", { status: 401 });
  }

  (await draftMode()).enable(); // فعال‌سازی Draft Mode در Next.js
  redirect(`/blog/${slug}`);
}
```

**گام ۲ — کوئری با احراز هویت در `src/lib/wp.ts`:**

```ts
export async function getPreviewPost(slug: string) {
  const auth = Buffer.from(
    `${process.env.WP_USER}:${process.env.WP_APP_PASSWORD}`
  ).toString("base64");

  const client = new GraphQLClient(process.env.WORDPRESS_API_URL!, {
    headers: { Authorization: `Basic ${auth}` },
  });

  const data = await client.request<{ post: any }>(
    `
    query($slug: ID!) {
      post(id: $slug, idType: SLUG, asPreview: true) {
        slug title content date
      }
    }
    `,
    { slug }
  );
  return data.post;
}
```

*(متغیر `WP_APP_PASSWORD` همون **Application Password** فصل ۱۴ هست توی `.env.local`!)*

**گام ۳ — چک کردن در صفحه `[slug]/page.tsx`:**

وقتی **`(await draftMode()).isEnabled`** برابر `true` بود، به جای `getPostBySlug(slug)` تابع `getPreviewPost(slug)` رو صدا بزن.

**گام ۴ — لینک پیش‌نمایش برای مشتری:**

```text
https://your-site.vercel.app/api/preview?secret=XXX&slug=my-draft
```

مشتری کلیک می‌کنه و پیش‌نویسش رو زنده توی طراحی Next.js می‌بینه بدون اینکه هنوز عمومی منتشر بشه!

---

## ۱۷.۲ — فرم تماس: انداختن نامه توی صندوق خصوصی مدیر ✉️

به جای نصب پلاگین‌های پیچیده فرم‌ساز توی Headless، تمیزترین الگو اینه: فرم React → **Server Action** در Next.js → درخواست `POST` به یک CPT اختصاصی (مثل `messages` / «پیام‌ها») در REST API وردپرس:

```ts
"use server";

export async function submitContact(formData: FormData) {
  const baseUrl = process.env.WORDPRESS_API_URL!.replace("/graphql", "");
  const auth = Buffer.from(
    `${process.env.WP_USER}:${process.env.WP_APP_PASSWORD}`
  ).toString("base64");

  const res = await fetch(`${baseUrl}/wp-json/wp/v2/messages`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Basic ${auth}`,
    },
    body: JSON.stringify({
      title: String(formData.get("subject")),
      status: "private", // پیام فقط داخل پنل برای مدیر دیده بشه!
      acf: {
        email: formData.get("email"),
        message: formData.get("message"),
      },
    }),
  });

  if (!res.ok) return { error: "ارسال نشد" };
  return { ok: true }; // مشتری راحت توی پنل وردپرس، منوی «پیام‌ها» رو می‌بینه!
}
```

> 🛡️ برای جلوگیری از اسپم ربات‌ها حتماً یه فیلد مخفی **Honeypot** یا Google reCAPTCHA سمت فرم بذار. و برای **کامنت‌ها** هم یا از `/wp-json/wp/v2/comments` استفاده کن یا سرویس‌های سبکی مثل Giscus.

---

## ۱۷.۳ — SEO در Next.js با داده‌های Yoast

مشتری عنوان سئو و توضیح متا رو توی باکس **Yoast** داخل وردپرس می‌نویسه، و تو توی `[slug]/page.tsx` با **`generateMetadata`** میاریشون توی `<head>` صفحه:

```ts
import type { Metadata } from "next";

export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>;
}): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPostBySlug(slug);
  return {
    title: post?.title,
    description: post?.excerpt?.replace(/<[^>]+>/g, "").slice(0, 150),
    openGraph: {
      title: post?.title,
      images: post?.featuredImage?.node?.sourceUrl
        ? [post.featuredImage.node.sourceUrl]
        : [],
    },
  };
}
```

*(اگه افزونه **WPGraphQL Yoast SEO** رو وصل کرده باشی، مستقیم `post.seo.title` و `post.seo.metaDesc` رو بهش می‌دی!)*  
در کنارش دو فایل `src/app/sitemap.ts` (لیست داینامیک همه Slugهای وردپرس) و `src/app/robots.ts` رو هم توی Next.js می‌سازی تا گوگل کامل ایندکس کنه.

---

## ۱۷.۴ — تصاویر بهینه با `next/image` و رفع گیر لوکال

تگ `<img>` معمولی بهینه‌سازی خودکار نداره؛ توی Next.js از کامپوننت `<Image />` استفاده کن تا سایز مناسب، Lazy Load و تبدیل خودکار به WebP بگیری. اما Next.js برای امنیت فقط دامنه‌های مجاز رو باز می‌کنه — پس توی **`next.config.ts`** باید دامنه وردپرس رو معرفی کنی:

```ts
// next.config.ts
const nextConfig = {
  images: {
    // ⚠️ در Next.js 15.3+/16 برای بارگذاری عکس از دامنه لوکال (.local یا IP خصوصی) در توسعه:
    dangerouslyAllowLocalIP: process.env.NODE_ENV === "development",
    remotePatterns: [
      { protocol: "http", hostname: "wp-course.local" },
      // بعد از آنلاین شدن، دامنه واقعی وردپرس رو با https اینجا اضافه کن
    ],
  },
};

export default nextConfig;
```

و توی کامپوننتت (اگه `mediaDetails.width/height` رو از فصل ۱۵ گرفتی بذار، CLS صفر می‌شه):

```tsx
<Image
  src={p.featuredImage.node.sourceUrl}
  alt={p.featuredImage.node.altText ?? ""}
  width={800}
  height={450}
  className="rounded-xl"
/>
```

---

## ۱۷.۵ — دپلوی روی Vercel + Webhook به‌روزرسانی فوری

معماری نهایی توی محیط واقعی (**Production**):

```mermaid
flowchart LR
    H["هاست وردپرس<br/>(عمومی + SSL روی api.site.ir)"] -->|"GraphQL HTTPS"| V["Vercel<br/>اپ Next.js تو (site.ir)"]
    C["مشتری (Editor)"] -->|"ورود و ویرایش محتوا"| H
    H -->|"Webhook روی save_post<br/>(revalidatePath آنی ⚡)"| V
    U["بازدیدکننده"] --> V
    style H fill:#2271b1,color:#fff
    style V fill:#000000,color:#fff
```

1. **وردپرس عمومی:** روی یه هاست لینوکسی با **SSL** بالا بیار (فصل ۱۸)، مثلاً روی `cms.yoursite.ir`.
2. **تست API:** مطمئن شو آدرس‌های `https://cms.yoursite.ir/wp-json` و `/graphql` از اینترنت آزادن (فایروال نبسته باشدشون!).
3. **Vercel:** مخزن گیت‌هاب Next.js رو وصل کن و توی **Environment Variables** متغیرهای `WORDPRESS_API_URL`، `WP_USER`، `WP_APP_PASSWORD` و `PREVIEW_SECRET` رو ست کن.
4. **به‌روزرسانی آنی (Webhook):** توی پلاگین PHP خودت (فصل ۱۱) روی رویداد `save_post` با `wp_remote_post` به یه Route Handler مثل `/api/revalidate?secret=...` درخواست بزن و توی Next.js با **`revalidatePath("/blog")`** کش رو همون ثانیه باطل کن!

---

## ۱۷.۶ — چک‌لیست نهایی تحویل پروژه Headless

- [ ] وردپرس عمومی روی HTTPS + کاربر مشتری با نقش `Editor`
- [ ] CPT و ACF ثبت‌شده با دسترسی REST / GraphQL (ترجیحاً داخل پلاگین خودت)
- [ ] Application Password و Secretها فقط توی Env و هرگز توی Git نه
- [ ] ISR تنظیم‌شده (یا Webhook `revalidatePath` برای آپدیت آنی)
- [ ] `generateMetadata` + `sitemap.ts` + `robots.ts`
- [ ] مهاجرت همه عکس‌ها به `next/image` + تنظیم `remotePatterns`
- [ ] فرم تماس + ضداسپم + تست دریافت پیام توی پنل
- [ ] بکاپ خودکار UpdraftPlus فعال روی وردپرس + تست **Draft Preview** برای مشتری

---

## ✅ جمع‌بندی فصل

- **Preview Mode** با `draftMode()` و `asPreview: true` به مشتری اجازه می‌ده پیش‌نویس رو قبل از Publish ببینه.
- **فرم تماس** با Server Action مستقیم پست `private` توی CPT `messages` می‌سازه (`/wp-json/wp/v2/messages`).
- **SEO** با `generateMetadata` و `sitemap.ts` از داده‌های وردپرس تغذیه می‌شه.
- **`next/image`** با `remotePatterns` و `dangerouslyAllowLocalIP` در توسعه، عکس‌های وردپرس رو برق‌آسا لود می‌کنه.
- دپلوی روی **Vercel** + هاست وردپرسی + Webhook روی `save_post` یعنی کیفیت سطح جهانی!

## 📝 تمرین فصل ۱۷ (فینال پروژه Headless!)

1. مسیر `/api/preview` و `getPreviewPost` رو پیاده کن و توی صفحه `[slug]` با `(await draftMode()).isEnabled` تستش کن.
2. یه CPT به اسم `messages` (با `'show_in_rest' => true`) و فیلدهای ACF `email` و `message` بساز و فرم تماس Next.js رو بهش وصل کن.
3. تابع `generateMetadata` رو به `/blog/[slug]/page.tsx` اضافه کن و توی DevTools مرورگر تگ‌های `<title>` و `<meta name="description">` رو چک کن.
4. همه `<img>`ها رو تبدیل کن به `<Image />` با تنظیم `next.config.ts`.
5. (چالش حرفه‌ای) Route Handler `/api/revalidate` رو بساز تا با یه درخواست `POST` و کلید مخفی، مسیرهای `/blog` و `/projects` فوری revalidate بشن!

<details><summary>جواب‌ها</summary>

```ts
// اسکلت کامل تمرین ۵: src/app/api/revalidate/route.ts
import { revalidatePath } from "next/cache";
import { NextRequest } from "next/server";

export async function POST(req: NextRequest) {
  if (req.nextUrl.searchParams.get("secret") !== process.env.PREVIEW_SECRET) {
    return new Response("Unauthorized", { status: 401 });
  }
  revalidatePath("/blog");
  revalidatePath("/projects");
  return Response.json({ revalidated: true });
}
```
- و توی پلاگین PHP فصل ۱۱ با `add_action('save_post', ...)` تابع `wp_remote_post("https://your-site.vercel.app/api/revalidate?secret=...")` رو صدا می‌زنی تا به محض انتشار، کش سایت فوری تازه بشه!

</details>

➡️ **فصل بعد:** [فصل ۱۸ — مهاجرت به هاست واقعی و ایران‌سازی](./18-go-live-iran.md) — وقتشه سایت رو از اتاق خوابِ لوکال بیاریم روی اینترنت واقعی با انماد، درگاه و پیامک!
