# فصل ۱۶ — 🚀 Next.js + وردپرس: پروژه Headless کامل

> 🎯 **هدف این فصل:** لحظه‌ای که کل دوره براش ساخته شد! یه اپ واقعی **Next.js (App Router)** می‌سازیم که محتواش رو زنده از وردپرس لوکالت می‌خونه: صفحه لیست وبلاگ با عکس، صفحه جزئیات هر پست با `[slug]` و `generateStaticParams`، و آرشیو پروژه‌های **CPT** همراه با فیلدهای **ACF**. آشپزخونه = وردپرس؛ گارسون سریع و خوش‌استایل = Next.js تو!

---

## ۱۶.۱ — معماری نهایی پروژه Headless

```mermaid
flowchart LR
    P["آشپزخونه: وردپرس لوکال<br/>wp-course.local (پنل مشتری)"] -->|"GraphQL Query (فصل ۱۵)"| N["گارسون: Next.js 15+<br/>App Router + Server Components"]
    N -->|"ISR (revalidate = 60)"| B["بازدیدکننده<br/>(صفحه فوق‌سریع و تایپ‌شده)"]
    style P fill:#2271b1,color:#fff
    style N fill:#000000,color:#fff
    style B fill:#22c55e,color:#fff
```

یه نکته امنیتی مهم که از پروژه‌های قبلیت هم بلدی: **فقط سرور Next.js (Server Components) به وردپرس وصل می‌شه** — یعنی آدرس بک‌اند وردپرس و توکن‌ها هیچ‌وقت توی مرورگر بازدیدکننده لو نمی‌رن!

---

## ۱۶.۲ — ست‌آپ پروژه Next.js و لایه داده

ترمینال رو باز کن و پروژه `wp-headless` رو بساز:

```bash
$ npx create-next-app@latest wp-headless --typescript --app --src-dir
$ cd wp-headless
$ npm i graphql-request
```

*(پکیج `graphql-request` یه کلاینت خیلی سبک برای کوئری GraphQLه — پایین‌تر می‌بینی با `fetch` خام هم می‌شه، که هر دو مدل رو بلد باشی.)*

فایل **`.env.local`** رو بساز (یادت نره: هرگز وارد Git نشه!):

```bash
WORDPRESS_API_URL="http://wp-course.local/graphql"
```

> ⚠️ آدرس `wp-course.local` فقط روی سیستم خودت وجود داره؛ برای دپلوی آنلاین روی Vercel (فصل ۱۷ و ۱۸) باید وردپرس روی یک هاست واقعی با SSL بالا باشه.

حالا تمام کوئری‌های وردپرس رو مرتب توی یک فایل می‌ذاریم: **`src/lib/wp.ts`**

```ts
import { GraphQLClient } from "graphql-request";

const client = new GraphQLClient(process.env.WORDPRESS_API_URL!);

export type Post = {
  id: string;
  slug: string;
  title: string;
  date: string;
  excerpt?: string;
  content?: string;
  featuredImage?: { node?: { sourceUrl?: string; altText?: string } };
};

export async function getPosts(first = 6): Promise<Post[]> {
  const data = await client.request<{ posts: { nodes: Post[] } }>(
    `
    query GetPosts($first: Int!) {
      posts(first: $first) {
        nodes {
          id slug title date excerpt
          featuredImage { node { sourceUrl altText } }
        }
      }
    }
    `,
    { first }
  );
  return data.posts.nodes;
}

export async function getPostBySlug(slug: string): Promise<Post | null> {
  const data = await client.request<{ post: Post | null }>(
    `
    query GetPost($slug: ID!) {
      post(id: $slug, idType: SLUG) {
        id slug title date content
        featuredImage { node { sourceUrl altText } }
      }
    }
    `,
    { slug }
  );
  return data.post;
}
```

> 💡 توی پروژه‌های بزرگ‌تر، ابزار **GraphQL Code Generator** می‌تونه از Schema وردپرس برات اتوماتیک TypeScript types بسازه — ولی همین تایپ‌های دستی الان هم فوق‌العاده خوانا و تمیزن.

---

## ۱۶.۳ — صفحه لیست پست‌ها (`/blog`)

فایل **`src/app/blog/page.tsx`**:

```tsx
import Link from "next/link";
import { getPosts } from "@/lib/wp";

export const revalidate = 60; // ISR: کش هوشمند ۶۰ ثانیه‌ای

export default async function BlogPage() {
  const posts = await getPosts(12);

  return (
    <main dir="rtl" className="max-w-5xl mx-auto p-6">
      <h1 className="text-3xl font-bold my-8">وبلاگ</h1>
      <div className="grid grid-cols-1 sm:grid-cols-3 gap-6">
        {posts.map((post) => (
          <article key={post.id} className="border rounded-xl overflow-hidden hover:shadow-md transition">
            {post.featuredImage?.node?.sourceUrl && (
              <img
                src={post.featuredImage.node.sourceUrl}
                alt={post.featuredImage.node.altText ?? ""}
                className="w-full h-40 object-cover"
              />
            )}
            <div className="p-4">
              <h2 className="font-semibold">{post.title}</h2>
              <time className="text-sm text-gray-500 block mt-1">
                {new Date(post.date).toLocaleDateString("fa-IR")}
              </time>
              <Link href={`/blog/${post.slug}`} className="text-blue-600 text-sm mt-3 inline-block">
                ادامه مطلب ←
              </Link>
            </div>
          </article>
        ))}
      </div>
    </main>
  );
}
```

ببین چقدر تمیزه: **Server Component** خالص — مستقیم `await getPosts(12)` بدون حتی یک خط `useEffect`! سایت Local روشن باشه و بزن `npm run dev` ← آدرس `http://localhost:3000/blog` رو باز کن! 🎉

---

## ۱۶.۴ — صفحه جزئیات هر پست (`/blog/[slug]`)

فایل **`src/app/blog/[slug]/page.tsx`**:

```tsx
import { notFound } from "next/navigation";
import { getPostBySlug, getPosts } from "@/lib/wp";

export const revalidate = 60;

// پیش‌ساخت صفحات پست‌ها در زمان build (SSG):
export async function generateStaticParams() {
  const posts = await getPosts(10);
  return posts.map((p) => ({ slug: p.slug }));
}

export default async function PostPage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params; // در Next 15+ params یک Promise است!
  const post = await getPostBySlug(slug);

  if (!post) notFound();

  return (
    <main dir="rtl" className="max-w-2xl mx-auto p-6">
      <h1 className="text-3xl font-bold my-6">{post.title}</h1>
      {post.featuredImage?.node?.sourceUrl && (
        <img
          src={post.featuredImage.node.sourceUrl}
          alt={post.featuredImage.node.altText ?? ""}
          className="rounded-xl w-full"
        />
      )}
      <article
        className="prose prose-lg mt-6 max-w-none"
        dangerouslySetInnerHTML={{ __html: post.content ?? "" }}
      />
    </main>
  );
}
```

سه نکته طلایی توی این فایل:
1. **`generateStaticParams`**: موقع بیلد صفحات رو از قبل آماده می‌کنه تا لود در حد چند میلی‌ثانیه بشه (**SSG** — Static Site Generation).
2. **`revalidate = 60`** (**ISR** — **Incremental Static Regeneration**؛ نوسازی تدریجی بدون بیلد مجدد، عین آپدیت کردن ویترین مغازه هر ۶۰ ثانیه بدون بستن درِ مغازه!): مشتری توی وردپرس پست می‌ذاره و حداکثر ظرف یک دقیقه بدون هیچ دپلوی مجددی توی Next.js ظاهر می‌شه!
3. **`dangerouslySetInnerHTML`**: محتوای HTML گوتنبرگ رو رندر می‌کنه — چون محتوا از پنل ادمین خودت میاد (نه کاربر ناشناس) امنه و فقط اسمش ترسناکه!

---

## ۱۶.۵ — آرشیو پروژه‌ها: مصرف CPT + ACF با `fetch` خام

اینجا فایل **`src/app/projects/page.tsx`** رو با `fetch` استاندارد Next.js می‌نویسیم تا ببینی بدون `graphql-request` هم چقدر راحته:

```tsx
type Project = {
  id: string;
  slug: string;
  title: string;
  featuredImage?: { node?: { sourceUrl?: string } };
  projectFields?: {
    year?: number;
    demoUrl?: string;
    technologies?: string[];
  };
};

async function getProjects(): Promise<Project[]> {
  const res = await fetch(process.env.WORDPRESS_API_URL!, {
    method: "POST", // درخواست‌های GraphQL معمولاً با POST فرستاده می‌شن
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      query: `query {
        projects(first: 20) {
          nodes {
            id slug title
            featuredImage { node { sourceUrl } }
            projectFields { year demoUrl technologies }
          }
        }
      }`,
    }),
    next: { revalidate: 60 },
  });
  const { data } = await res.json();
  return data.projects.nodes;
}

export default async function ProjectsPage() {
  const projects = await getProjects();
  return (
    <main dir="rtl" className="max-w-5xl mx-auto p-6">
      <h1 className="text-3xl font-bold my-8">پورتفولیو پروژه‌ها</h1>
      <div className="grid sm:grid-cols-2 gap-6">
        {projects.map((p) => (
          <div key={p.id} className="border rounded-xl p-5">
            <h2 className="font-bold text-lg">{p.title}</h2>
            <p className="text-gray-500 text-sm mt-1">
              {p.projectFields?.year} — {p.projectFields?.technologies?.join("، ")}
            </p>
            {p.projectFields?.demoUrl && (
              <a
                href={p.projectFields.demoUrl}
                target="_blank"
                rel="noreferrer"
                className="text-blue-600 text-sm mt-3 inline-block"
              >
                مشاهده دمو ↗
              </a>
            )}
          </div>
        ))}
      </div>
    </main>
  );
}
```

---

## ۱۶.۶ — چرخه کامل اجرا

```bash
# ۱. توی برنامه Local سایت wp-course رو Start کن
# ۲. توی ترمینال پروژه Next.js:
npm run dev
# /blog        ← لیست نوشته‌ها از WPGraphQL
# /blog/[slug] ← جزئیات هر نوشته با ISR
# /projects    ← پروژه‌های CPT + فیلدهای ACF
```

مبارکه! تو همین الان یه معماری واقعی **Headless WordPress + Next.js** ساختی! 🎉

---

## ✅ جمع‌بندی فصل

- `WORDPRESS_API_URL` توی `.env.local`؛ لایه کوئری تمیز توی `src/lib/wp.ts`.
- لیست و جزئیات با **Server Components** + `generateStaticParams` + `await params` + `notFound()`.
- **`revalidate = 60` (ISR)** باعث می‌شه محتوای جدید وردپرس بدون بیلد و دپلوی دوباره روی Next.js بیاد.
- داده‌های **CPT + ACF** مثل آب خوردن تایپ‌دار توی فرانت رندر می‌شن.

## 📝 تمرین فصل ۱۶ (پروژه اصلی دوره!)

1. پروژه `wp-headless` رو بساز، `.env.local` رو تنظیم کن و صفحه `/blog` رو بالا بیار تا نوشته‌های فصل ۴ رو با چشم خودت توی Next.js ببینی!
2. صفحه جزئیات `/blog/[slug]` رو بساز و از کارت‌های وبلاگ بهش لینک بده.
3. **تست واقعی ISR:** توی پنل وردپرس یه نوشته جدید Publish کن، ۶۰ ثانیه صبر کن و صفحه `/blog` رو رفرش کن (برای دیدن اثر کش، توی محیط تولیدی `npm run build && npm start` تست کن!).
4. صفحه `/projects` رو بساز و پروژه‌های CPT و فیلدهای ACF فصل ۱۰ رو نشون بده.
5. یه صفحه `not-found.tsx` شیک برای وقت‌هایی که کاربر آدرس ناموجود می‌زنه طراحی کن.

<details><summary>جواب‌ها</summary>

- چرا توی `npm run dev` تغییرات بلافاصله میان ولی `revalidate = 60` توی پروداکشن معنی پیدا می‌کنه؟ چون توی حالت `dev` سرور Next.js کش ISR رو هر بار تازه می‌کنه؛ برای تست واقعی رفتار `revalidate` بزن `npm run build && npm run start`.
- اگه میخوای حتی همون ۶۰ ثانیه هم صبر نکنی و هم‌زمان با دکمه Publish وردپرس سایت آپدیت شه، توی **فصل ۱۷** با **On-Demand Revalidation (`revalidatePath`)** دقیقاً همینو می‌سازیم!

</details>

➡️ **فصل بعد:** [فصل ۱۷ — Headless پیشرفته: Preview، فرم‌ها، SEO، تصاویر و دپلوی](./17-headless-advanced.md) — وقتشه دمو رو تبدیل کنیم به یک محصول قابل تحویل به مشتری واقعی!
