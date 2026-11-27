# مشروع Ameur AI

هذه الحزمة تحتوي على خادم آمن يربط تطبيق «الدراسة بالمراسلة» بواجهة OpenAI، ونسخة من ملف HTML الأصلي مع تغيير عنوان المساعد فقط.

## الملفات
- `server.js`: الخادم الذي يحتفظ بمفتاح OpenAI ويرسل الطلبات.
- `package.json`: اعتماديات الخادم وأمر التشغيل.
- `app/index11-connected.html`: نسخة تطبيقك الأصلية بعد ضبط عنوان الاتصال ليكون عنوان Render.
- `.env.example`: مثال أسماء متغيرات البيئة فقط، ولا يحتوي مفتاحاً حقيقياً.
- `.gitignore`: يمنع رفع ملف `.env` ومجلد الاعتماديات.

## نشر الخادم على Render
1. ارفع محتويات هذه الحزمة إلى مستودع GitHub جديد أو مستودع مخصص للخادم.
2. في Render اختر New > Web Service واربط مستودع GitHub.
3. الإعدادات:
   - Runtime: Node
   - Build Command: `npm install`
   - Start Command: `npm start`
4. بعد إنشاء الخدمة، افتح Environment في Render وأضف:
   - `OPENAI_API_KEY` = مفتاح OpenAI السري (لا تضعه في GitHub أو HTML).
   - `OPENAI_MODEL` = `gpt-5.4-mini`
5. احفظ التغييرات وانتظر نجاح النشر.
6. انسخ عنوان الخدمة، مثل `https://ameur-ai-xxxx.onrender.com`.
7. افتح `app/index11-connected.html` وابحث عن:
   `https://YOUR-RENDER-SERVICE.onrender.com/v1/chat/completions`
   واستبدل `YOUR-RENDER-SERVICE` باسم خدمتك الحقيقي.
8. استخدم نسخة HTML المعدلة في تطبيق AppCreator24 بدلاً من النسخة القديمة بعد اختبارها.

## اختبار الخادم
افتح:
- `https://عنوان-خدمتك/health`
يجب أن يظهر: `{"status":"ok"}`

## تنبيهات
- لا ترسل مفتاح OpenAI إلى أي شخص، ولا تضعه داخل HTML أو JavaScript.
- استخدام OpenAI API يُحاسب منفصلاً عن اشتراك ChatGPT، ويحتاج إلى تفعيل الفوترة/رصيد API بحسب حسابك.
- الخدمة المجانية على Render قد تتوقف مؤقتاً عند عدم الاستخدام وتحتاج وقتاً للاستيقاظ.
- اسم النموذج مضبوط افتراضياً على `gpt-5.4-mini` ويمكن تغييره من متغير `OPENAI_MODEL` إذا لم يكن متاحاً في مشروع API لديك.
