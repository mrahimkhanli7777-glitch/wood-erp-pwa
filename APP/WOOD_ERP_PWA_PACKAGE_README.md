# 📦 Wood ERP - Progressive Web App Package

## محتویات بسته

این بسته شامل تمام فایل‌های لازم برای تبدیل سیستم Wood ERP به یک اپلیکیشن موبایل قابل نصب است:

```
📁 Wood ERP PWA/
├── index.html                                    # صفحه اصلی لانچر
├── wood_erp_v1.0.3_accounting_fixed.html        # سیستم حسابداری کامل
├── model_builder_v34_2026-11-28.html            # طراح کابینت 3D
├── pwa_manifest.json                             # تنظیمات PWA
├── service-worker.js                             # کش آفلاین
└── install_guide_fa.md                           # راهنمای نصب فارسی
```

---

## ✨ ویژگی‌های اصلی

### 1️⃣ نصب روی موبایل
- **Android**: دکمه "Add to Home Screen" در Chrome
- **iOS**: دکمه Share → Add to Home Screen در Safari
- آیکون اختصاصی روی صفحه اصلی موبایل
- اجرا در حالت Fullscreen (بدون آدرس بار)

### 2️⃣ قابلیت آفلاین
- Service Worker برای کش کردن فایل‌ها
- بعد از اولین بارگذاری، بدون اینترنت کار می‌کنه
- تمام داده‌ها در localStorage ذخیره میشن

### 3️⃣ دو ماژول کامل
- **حسابداری**: انبارداری، حسابداری، مودیان، کاردکس
- **طراحی 3D**: طراح کابینت با خروجی لیست برش

---

## 🚀 روش‌های استقرار

### روش 1: GitHub Pages (رایگان، توصیه می‌شه)

```bash
# 1. ساخت repository جدید
git init
git add .
git commit -m "Initial commit"

# 2. Push به GitHub
git remote add origin https://github.com/YOUR_USERNAME/wood-erp.git
git push -u origin main

# 3. فعال‌سازی GitHub Pages
# Settings → Pages → Source: main branch
# آدرس: https://YOUR_USERNAME.github.io/wood-erp
```

### روش 2: Netlify (بدون کد، رایگان)

1. برو به: https://app.netlify.com/drop
2. تمام فایل‌ها رو Drag & Drop کن
3. لینک رایگان دریافت می‌کنی (مثل: https://random-name.netlify.app)
4. این لینک رو روی موبایل باز کن و نصب کن

### روش 3: Vercel (سریع‌ترین)

```bash
npm i -g vercel
vercel --prod
# لینک deploy میگیری
```

### روش 4: سرور شخصی

```bash
# آپلود فایل‌ها به public_html یا www
# فقط مطمئن شو که HTTPS فعال باشه
```

---

## 📱 نصب روی موبایل

### Android:
1. سایت رو در Chrome باز کن
2. منوی ⋮ → **افزودن به صفحه اصلی**
3. روی Install کلیک کن
4. آیکون روی Home Screen ظاهر میشه

### iOS (iPhone/iPad):
1. سایت رو در Safari باز کن
2. دکمه Share (مربع با فلش بالا)
3. **Add to Home Screen**
4. نام برنامه رو وارد کن → Add

---

## 🧪 تست محلی

قبل از آپلود، می‌تونی روی لپتاپ تست کنی:

```bash
# Python (ساده‌ترین)
python3 -m http.server 8000

# Node.js
npx http-server -p 8000

# PHP
php -S localhost:8000
```

بعد برو به: `http://localhost:8000`

برای تست روی موبایل (اگه در یک Wi-Fi هستید):
1. IP لپتاپت رو پیدا کن: `ifconfig` یا `ipconfig`
2. روی موبایل برو به: `http://192.168.1.X:8000`

---

## 🔧 شخصی‌سازی

### تغییر نام و رنگ برنامه:

```json
// pwa_manifest.json
{
  "name": "نام دلخواه شما",           // تغییر نام
  "short_name": "نام کوتاه",          // نام زیر آیکون
  "theme_color": "#667eea",          // رنگ تم (مثلاً #ff5722)
  "background_color": "#0f172a"      // رنگ پس‌زمینه
}
```

### اضافه کردن آیکون سفارشی:

1. دو تصویر PNG بساز:
   - `icon-192.png` (192×192 پیکسل)
   - `icon-512.png` (512×512 پیکسل)

2. فایل‌ها رو در کنار `index.html` بذار

---

## ⚠️ نکات مهم

### ✅ چیزهایی که کار می‌کنه:
- ذخیره داده در localStorage
- Import/Export فایل CSV
- کار آفلاین (بعد اولین بار)
- Print و Export PDF
- کپی کردن متن

### ❌ محدودیت‌ها:
- **file:// protocol** دکمه Install رو نشون نمیده (نیاز به سرور داره)
- **Incognito/Private mode** localStorage کار نمی‌کنه
- دسترسی به دوربین نیاز به HTTPS داره

---

## 📊 مقایسه با روش‌های دیگه

| ویژگی | PWA | Native App | WordPress Plugin |
|-------|-----|------------|------------------|
| نصب روی موبایل | ✅ | ✅ | ❌ |
| کار آفلاین | ✅ | ✅ | ❌ |
| نیاز به App Store | ❌ | ✅ | ❌ |
| حجم دانلود | 500 KB | 50+ MB | متغیر |
| بروزرسانی | خودکار | دستی | خودکار |
| هزینه توسعه | رایگان | گران | متوسط |
| زمان توسعه | 1 روز | 2-3 ماه | 1-2 هفته |

---

## 🎯 مزایای PWA نسبت به Native App

1. **بدون App Store**: نیازی به تایید اپل یا گوگل نیست
2. **بروزرسانی فوری**: تغییرات بدون دانلود اعمال میشه
3. **حجم کم**: 500 کیلوبایت vs 50 مگابایت
4. **یک کد، همه پلتفرم‌ها**: Android, iOS, Desktop
5. **SEO Friendly**: موتورهای جستجو می‌تونن ایندکس کنن
6. **هزینه صفر**: نه هزینه توسعه، نه هزینه نگهداری

---

## 🛠 عیب‌یابی

### مشکل: دکمه Install ظاهر نمیشه
**راه‌حل**:
- فایل‌ها باید روی HTTPS باشن
- file:// رو پشتیبانی نمی‌کنه
- از Chrome یا Safari استفاده کن
- Manifest و Service Worker رو چک کن

### مشکل: localStorage پاک میشه
**راه‌حل**:
- از حالت Incognito خارج شو
- "Clear cookies on exit" رو غیرفعال کن
- به سایت Storage permission بده

### مشکل: Service Worker به‌روز نمیشه
**راه‌حل**:
```javascript
// در service-worker.js نسخه رو تغییر بده:
const CACHE_NAME = 'wood-erp-v1.0.4'; // از 1.0.3 به 1.0.4
```

---

## 📞 پشتیبانی

اگر:
- مشکلی در نصب داشتی
- خطایی دیدی
- پیشنهاد یا سوالی داری

بگو تا کمکت کنم! 🚀

---

## 📄 لایسنس

این بسته برای استفاده شخصی و تجاری آزاد است.

---

**ساخته شده با ❤️ برای کارگاه‌های چوب ایرانی**

نسخه: 1.0.3  
تاریخ: ۱۸ آذر ۱۴۰۵
