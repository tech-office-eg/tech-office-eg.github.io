# Tech Office — موقع صفحة واحدة

موقع ستاتيك (HTML + CSS فقط، من غير أي JavaScript) لخدمات تيك أوفيس.

## اللي جواه
- `index.html` — الصفحة كاملة (عربي، RTL)
- `assets/style.css` — التنسيق
- `assets/logo-lockup.png` / `assets/logo-badge.png` — الشعار (مستخرج من فريم الريل، خلفية شفافة)
- `assets/favicon-64.png` / `assets/apple-touch-icon.png` — أيقونة الموقع
- `assets/og-image.png` — صورة المعاينة لما اللينك يتبعت على واتساب أو فيسبوك
- `assets/fonts/` — خط Cairo مستضاف محليًا (مفيش اعتماد على Google Fonts)

## النشر على GitHub Pages
1. اعمل ريبو جديد اسمه `tech-office` (Public).
2. ارفع محتويات الفولدر ده في الروت (مش الفولدر نفسه).
3. Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `/ (root)` → Save.
4. اللينك هيبقى: `https://<username>.github.io/tech-office/`

## بعد النشر
- بدّل مسارات `og:image` و `twitter:image` في `index.html` من `assets/og-image.png`
  لـ `https://<username>.github.io/tech-office/assets/og-image.png` عشان معاينة اللينك تظهر صح.
- `.nojekyll` موجود عشان GitHub Pages ميشغّلش Jekyll.

## ملاحظات
- مفيش أي أسعار مكتوبة في الموقع. كل الأزرار بتفتح واتساب على 01065740575 برسالة جاهزة.
- لتغيير أي نص: افتح `index.html`. لتغيير الألوان: أول `:root` في `assets/style.css`.
