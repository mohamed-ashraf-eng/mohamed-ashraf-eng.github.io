# دليل رفع تحديثات الـ Portfolio على GitHub Pages

الدليل ده مخصص لتحديث الموقع الحالي بدون حذف الـ CV أو الصور أو أي ملفات موجودة في مجلد `assets`.

![خطوات رفع التحديث](UPLOAD_WORKFLOW.svg)

## الملفات الموجودة في الباكدج

بعد فك الضغط هتلاقي:

- `index.html` — محتوى الموقع والأقسام.
- `styles.css` — التصميم والألوان والتجاوب مع الموبايل.
- `script.js` — القائمة، الوضع الليلي/الفاتح، وتأثيرات الظهور.
- `README.md` — وصف الموقع على GitHub.
- `DEPLOYMENT_GUIDE_AR.md` — دليل الرفع باللغة العربية.
- `UPLOAD_WORKFLOW.svg` — رسم يوضح خطوات النشر.

## قبل ما تبدأ

1. نزّل ملف ZIP وفك الضغط.
2. افتح مجلد الملفات الناتج.
3. **ما تمسحش مجلد `assets` الموجود في مستودع GitHub.** الموقع الجديد ما زال بيستخدم الـ CV والـ favicon وصور بعض المشاريع الموجودة فيه.
4. ارفع ملفات الباكدج الستة إلى جذر المستودع، ولا ترفع مجلد `assets` من جديد.

## خطوات الرفع

### 1. افتح مستودع الموقع

افتح الرابط:

https://github.com/mohamed-ashraf-eng/mohamed-ashraf-eng.github.io

### 2. افتح صفحة رفع الملفات

- تأكد إنك على فرع `main`.
- اضغط **Add file**.
- اختار **Upload files**.

### 3. ارفع الملفات

من المجلد اللي فكيت ضغطه، اسحب الملفات الستة التالية إلى صفحة GitHub:

- `index.html`
- `styles.css`
- `script.js`
- `README.md`
- `DEPLOYMENT_GUIDE_AR.md`
- `UPLOAD_WORKFLOW.svg`

لا تسحب ملف ZIP نفسه. ولا ترفع الملفات داخل مجلد فرعي؛ لازم تكون في جذر المستودع بجوار `index.html` القديم.

### 4. احفظ التغييرات

- انزل لأسفل الصفحة.
- في خانة Commit message اكتب: `Update portfolio website`
- اختار **Commit directly to the main branch**.
- اضغط **Commit changes**.

لو GitHub سألك عن استبدال الملفات الموجودة، وافق على استبدال الملفات الستة المذكورة فقط.

### 5. افتح الموقع بعد النشر

افتح:

https://mohamed-ashraf-eng.github.io/

انتظر دقيقة أو دقيقتين، وبعدها اعمل تحديث إجباري للصفحة:

- Windows: `Ctrl + F5`
- Mac: `Cmd + Shift + R`

## مهم جدًا

- لا تحذف `assets/`.
- لا تحذف ملف الـ CV الموجود داخل `assets/documents/`.
- لا تغيّر اسم `index.html` أو `styles.css` أو `script.js`.
- صور PrecisionDrive مرتبطة بمستودع المشروع العام، أما صور المشاريع القديمة والـ CV والـ favicon فتُحمّل من `assets/` الموجودة في مستودع الموقع.
- لو الموقع لم يتحدث بعد عدة دقائق، افتح تبويب **Actions** في GitHub وتأكد أن عملية GitHub Pages اكتملت بنجاح.

## بعد الرفع

راجع الموقع على الموبايل والكمبيوتر، وافتح الروابط التالية للتأكد من عملها:

- GitHub وLinkedIn والبريد الإلكتروني.
- CV.
- PrecisionDrive repository, report, and presentation.
- باقي مستودعات المشاريع.
- روابط كورسات Mahara-Tech.
