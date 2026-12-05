# عدسة | Adasa Blog

نسخة React مطابقة لموقع https://adasa-psi.vercel.app (مدونة «عدسة»).

## التشغيل

```bash
npm install
npm run dev      # تطوير
npm run build    # بناء للإنتاج
npm run preview  # معاينة البناء
```

## التقنية
- React 19 + Vite + React Router (BrowserRouter)
- Tailwind CSS v4 (نفس الكلاسات المستخدمة في المرجع) + Font Awesome 7 + خط Tajawal
- الداتا من ملف JSON محلي: `src/data/data.json` (28 تدوينة، 5 تصنيفات، siteInfo)

## الهيكل

```
src/
  main.jsx, App.jsx        نقطة الدخول والراوتر
  constants.js             POSTS_PER_PAGE = 6
  data/data.json           الداتا المحلية
  styles/                  index.css (ألوان وزراير وأنيميشن) + fontawesome.css
  components/              Layout, Navbar, Footer, PostCard, PostListItem, CategoryCard
  pages/                   Home, Blog, BlogDetails, About, Privacy, Terms, NotFound
```

## المسارات
`/` الرئيسية · `/blog` المدونة (بحث، فلترة بالتصنيف، 6 في الصفحة، pagination، Grid/List، `?category=`) · `/blog/:slug` تفاصيل التدوينة · `/about` · `/privacy` · `/terms` · أي مسار تاني يفتح 404 (وسلاج غلط بيحول على `/404`).

## ملاحظات
- خط Tajawal بيتحمّل من Google Fonts في `index.html`، فمحتاج إنترنت أول تحميل (زي الموقع الأصلي).
- المشروع بيستخدم `BrowserRouter`، فلو هترفعه على استضافة ثابتة (Vercel / Netlify) لازم rewrite لكل المسارات على `index.html` عشان `/blog/:slug` تشتغل عند عمل refresh.
- مفيش `node_modules` ولا `dist` جوه الـ ZIP: `npm install` بيجيب الباكدجز، و`npm run build` بيعمل `dist`.
