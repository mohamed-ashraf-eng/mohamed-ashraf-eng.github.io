# دليل نشر الموقع على GitHub Pages — للمبتدئ

الموقع جاهز تقنيًا. المطلوب منك فقط رفع محتويات هذا المجلد إلى Repository صحيح.

## 1. فك الضغط

فك ملف ZIP في مكان واضح، مثل:

```text
D:\GitHub\mohamed-ashraf-eng.github.io
```

المهم أن ترى `index.html` مباشرة داخل المجلد، وليس داخل مجلد إضافي متداخل.

## 2. أنشئ Repository على GitHub

1. افتح GitHub وسجل الدخول بحساب `mohamed-ashraf-eng`.
2. اضغط **New repository**.
3. اكتب الاسم حرفيًا:

```text
mohamed-ashraf-eng.github.io
```

4. اختر **Public**.
5. لا تضف README أو `.gitignore` لأن الملفات موجودة بالفعل.
6. اضغط **Create repository**.

## 3. ارفع الملفات باستخدام GitHub Desktop

1. افتح GitHub Desktop.
2. اختر:

```text
File → Add Local Repository
```

3. اختر مجلد الموقع بعد فك الضغط.
4. إذا طلب إنشاء Repository محلي، وافق.
5. في خانة Summary اكتب:

```text
feat: publish initial portfolio website
```

6. اضغط **Commit to main**.
7. اضغط **Publish repository** أو **Push origin**.
8. تأكد أن اسم المستودع هو:

```text
mohamed-ashraf-eng.github.io
```

وأنه Public.

## 4. فعّل GitHub Pages

غالبًا User Site بهذا الاسم ينشر تلقائيًا. للتأكد:

1. افتح المستودع على GitHub.
2. ادخل:

```text
Settings → Pages
```

3. عند **Source** اختر:

```text
Deploy from a branch
```

4. عند **Branch** اختر:

```text
main
```

5. اختر:

```text
/(root)
```

6. اضغط **Save**.

رابط الموقع:

```text
https://mohamed-ashraf-eng.github.io
```

## 5. اختبر الموقع

افتح الرابط في:

- نافذة Incognito.
- الهاتف.
- اللابتوب.

اختبر:

- زر Download CV.
- GitHub.
- LinkedIn.
- Email.
- روابط المشروعين.
- Dark / Light mode.
- قائمة الهاتف.

## 6. تعديلات مهمة بعد تحسين GitHub

افتح `index.html` في VS Code وابحث عن:

```text
STM32 Electric Vehicle Control Module
```

حدّث اسم المشروع ووصفه عندما تنشر النسخة الكاملة من EV Dashboard and ADAS.

أضف زر Demo داخل `project-actions` عندما يصبح الفيديو جاهزًا، مثل:

```html
<a class="text-link" href="PUT_YOUTUBE_LINK_HERE" target="_blank" rel="noopener">
  Watch demo
</a>
```

## 7. تحديث الـCV

استبدل الملف الموجود هنا:

```text
assets/documents/Mohamed_Ashraf_Ramadan_Embedded_Systems_CV.pdf
```

بنفس الاسم بالضبط، ثم Commit وPush.

## 8. تحديث الموقع لاحقًا

بعد أي تعديل:

1. احفظ الملفات.
2. افتح GitHub Desktop.
3. اكتب Commit Message، مثل:

```text
feat: add EV dashboard demo
```

4. اضغط **Commit to main**.
5. اضغط **Push origin**.

GitHub Pages سيعيد نشر النسخة الجديدة.
