# 📱 راهنمای نصب Wood ERP روی موبایل

## روش 1: نصب مستقیم از مرورگر (Android)

### گام 1: آپلود فایل‌ها
فایل‌های زیر را روی یک سرور یا GitHub Pages آپلود کن:
```
index.html
wood_erp_v1.0.3_accounting_fixed.html
model_builder_v34_2026-11-28.html
pwa_manifest.json
service-worker.js
```

### گام 2: باز کردن در Chrome موبایل
1. آدرس سایت رو در Chrome موبایل باز کن
2. منوی سه‌نقطه → **Add to Home screen** یا **نصب برنامه**
3. روی دکمه Install کلیک کن
4. آیکون روی صفحه اصلی موبایلت ظاهر میشه

---

## روش 2: نصب روی iOS (iPhone/iPad)

### گام‌ها:
1. سایت رو در Safari باز کن (نه Chrome)
2. دکمه **Share** (مربع با فلش) رو بزن
3. به پایین اسکرول کن و **Add to Home Screen** رو انتخاب کن
4. اسم برنامه رو وارد کن → Add
5. آیکون روی Home Screen ظاهر میشه

---

## روش 3: استفاده آفلاین (بدون سرور)

اگر سرور نداری، می‌تونی فقط دو فایل اصلی رو روی موبایل ذخیره کنی:

### Android:
1. فایل‌ها رو در پوشه `Downloads` یا `Documents` بریز
2. یک File Manager نصب کن (مثل Files by Google)
3. فایل `wood_erp_v1.0.3_accounting_fixed.html` رو باز کن
4. به مرورگر اجازه بده فایل محلی رو باز کنه
5. Bookmark کن برای دسترسی سریع

### iOS:
1. فایل‌ها رو در iCloud Drive یا Files app بریز
2. فایل HTML رو لمس کن → باز میشه در Safari
3. Bookmark کن یا Add to Reading List

---

## روش 4: هاست رایگان (توصیه می‌شه)

### GitHub Pages (رایگان، 100% امن):

```bash
# گام 1: ساخت repository جدید در GitHub
# گام 2: آپلود فایل‌ها
# گام 3: Settings → Pages → Source: main branch
# گام 4: آدرس سایت: https://username.github.io/wood-erp
```

### Netlify Drop (بدون ثبت‌نام):
1. برو به https://app.netlify.com/drop
2. تمام 5 فایل رو Drag & Drop کن
3. لینک رایگان دریافت می‌کنی
4. این لینک رو روی موبایل باز کن و نصب کن

---

## ویژگی‌های PWA نصب شده:

✅ **آفلاین کار می‌کنه** - بعد اولین بارگذاری نیاز به اینترنت نداره  
✅ **مثل اپ واقعی** - روی صفحه اصلی با آیکون مخصوص  
✅ **بدون App Store** - نیازی به تایید اپل یا گوگل نیست  
✅ **حجم کم** - فقط 500 کیلوبایت  
✅ **بروزرسانی خودکار** - هر بار که سایت رو باز می‌کنی  

---

## تست محلی (قبل از آپلود):

```bash
# روش 1: Python
python3 -m http.server 8000
# برو به: http://localhost:8000

# روش 2: PHP
php -S localhost:8000

# روش 3: Node.js
npx http-server -p 8000
```

بعد از اجرا، آدرس `http://localhost:8000` رو روی موبایلت باز کن (اگر موبایل و لپتاپ توی یک شبکه Wi-Fi هستن، از IP لپتاپت استفاده کن).

---

## مشکلات متداول:

### ❌ دکمه Install ظاهر نمیشه
- فایل‌ها باید روی HTTPS باشن (GitHub Pages این رو داره)
- file:// protocol رو پشتیبانی نمی‌کنه
- از Chrome یا Safari استفاده کن

### ❌ localStorage کار نمی‌کنه
- اطمینان حاصل کن که "Block third-party cookies" غیرفعال باشه
- در حالت Incognito/Private کار نمی‌کنه

### ❌ فایل CSV import نمیشه
- مطمئن شو File Access permission رو داده باشی
- بعضی مرورگرها file:// رو محدود می‌کنن

---

## سوالات؟

اگر مشکلی داشتی یا نیاز به کمک بود، بگو تا کمکت کنم! 🚀
