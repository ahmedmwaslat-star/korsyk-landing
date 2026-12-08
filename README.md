# كرسيك – صفحة الهبوط (Landing Page)

صفحة واحدة (`index.html`) لخدمة كرسيك: ميكروباص يومي بكرسي محجوز باسمك وخطوط ثابتة.

## الملفات
- `index.html` — الصفحة كاملة (HTML + CSS + JS في ملف واحد).
- `logo-color.png` — اللوجو الملون (للهيدر).
- `logo-white.png` — اللوجو الأبيض (للفوتر والوضع الغامق).

## للمطور
1. **روابط المتاجر:** أزرار App Store و Google Play عليها `href="#"`.
   - حط الـ deep link في الأزرار اللي عليها `data-store="ios"` و `data-store="android"` (فيه تعليق فوق كل زرار).
2. **Meta Pixel / Google Analytics:** الصق الكود في المكان المعلّم في أول `<head>`.
   كل زراير الحجز والواتساب والمتاجر بتبعت أحداث لوحدها:
   `BookClick` · `WhatsAppClick` · `AppStoreClick` · `GooglePlayClick`.
3. **الأيقونات:** من مكتبة Lucide عن طريق `unpkg.com` (لازم يكون فيه إنترنت).
4. **الخط:** Cairo من Google Fonts.
5. **نقط النزول:** متعرّفة في الـ JavaScript جوه قسم "خريطة الخطوط" (`STOPS`)، وأماكنها على الخريطة توضيحية.

## روابط مهمة
- فورم الحجز: https://forms.gle/z2jGFJ7Aq1rJMF6B8
- واتساب: +20 11 32409288
- فيسبوك: https://www.facebook.com/share/1ZJ6NAmtLt/

## النشر
الصفحة static بالكامل، تقدر ترفعها على GitHub Pages أو Netlify أو Vercel أو أي استضافة من غير build.
