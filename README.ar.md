<p align="center"><img src="assets/readme/icon-v2.png" width="88" height="88" alt="NFC Studio"></p>

<h1 align="center">NFC Studio</h1>

<p align="center"><strong>اقرأ. افهم. اكتب.</strong></p>
<p align="center">أدوات عملية لوسوم NFC على Android.</p>

<p align="center"><a href="https://play.google.com/store/apps/details?id=com.hienao.nfc.studio&utm_source=github&utm_campaign=read_write_ar">التنزيل من Google Play</a> · <a href="https://apps.51cloud.de/nfc-studio/">الموقع</a></p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.id.md">Bahasa Indonesia</a> · العربية · <a href="README.ru.md">Русский</a></p>

<p align="center">
  <a href="assets/readme/en-US/read.png"><img src="assets/readme/en-US/read.png" width="31%" alt="NFC Studio — read tags on phone"></a>
  <a href="assets/readme/en-US/write.png"><img src="assets/readme/en-US/write.png" width="31%" alt="NFC Studio — write tags on phone"></a>
  <a href="assets/readme/en-US/tools.png"><img src="assets/readme/en-US/tools.png" width="31%" alt="NFC Studio — tools on phone"></a>
</p>

<p align="center"><a href="assets/readme/en-US/tablet.png"><img src="assets/readme/en-US/tablet.png" width="72%" alt="NFC Studio — write tags on tablet"></a></p>

<p align="center"><sub>معاينة التطبيق على الهاتف والجهاز اللوحي. انقر للتكبير؛ قد يختلف المظهر والتوفر حسب الإصدار.</sub></p>

## تعرّف على وسومك

يعرض NFC Studio التقنيات والسعة وحالة الكتابة وسجلات NDEF. اكتب نصوصًا وروابط وبيانات Wi-Fi وجهات اتصال على وسوم متوافقة، ثم تحقّق من النتيجة بإعادة القراءة. يبقى السجل والقوالب والوسوم المسماة على جهازك دون إنشاء حساب. يمكنك استيراد محتوى QR المدعوم ونقل البيانات المحلية بصيغة JSON.

> **للاستخدام المصرّح به فقط**
>
> لا تتجاوز قراءة الذاكرة الحماية. قد يحتوي ملف JSON التشخيصي على بيانات NDEF الخام ومعرّف UID الكامل عند اختياره. اقرأ قطاعات MIFARE Classic المصرح بها (Pro) وصفحات NTAG213/215/216 ببيانات اعتمادك. قارن قراءتين وعاين التصدير بنص غير مشفر. اعرض كتل NFC-V وصفحات Ultralight EV1. أكّد كل أمر APDU عبر ISO-DEP على بطاقات اختبار مصرح بها فقط. قد تغيّر الأوامر البطاقة أو تقفلها.
>
> لا تتطلب قراءة صفحات NTAG المصرّح بها اشتراك Pro. تتطلب الكتابة بالمصادقة إصدار Pro وبيانات اعتماد صالحة ووسمًا متوافقًا.

**EN** · [شبكة الضيوف](https://apps.51cloud.de/nfc-studio/#section-2-en) · [رابط قائمة الطعام](https://apps.51cloud.de/nfc-studio/#section-3-en) · [بطاقة عمل](https://apps.51cloud.de/nfc-studio/#section-4-en) · [تعذّر الكتابة](https://apps.51cloud.de/nfc-studio/#section-5-en)

[الكتابة المجمعة مع Pro · Google Play](https://play.google.com/store/apps/details?id=com.hienao.nfc.studio&utm_source=github&utm_campaign=batch_ar)

## البدء

1. ثبّت التطبيق على جهاز يدعم NFC ويعمل بنظام Android 7.0 أو أحدث.
2. فعّل NFC وافتح التطبيق في الواجهة الأمامية، ثم قرّب الوسم من الهوائي.
3. افحص النتيجة. للكتابة، استخدم وسمًا متوافقًا وقابلًا للكتابة وثبّته حتى انتهاء التحقق.

يعتمد الدعم على الإصدار والعتاد والسعة وقيود الوصول. لا ينسخ التطبيق UID ولا يستخرج المفاتيح ولا يتجاوز المصادقة. نسخ البيانات المدعومة لا يعيد إنشاء بيانات اعتماد محمية.

## المجاني وPro

القراءة والكتابة القياسية بصيغة NDEF والتحقق والسجل والقوالب والنسخ الاحتياطي JSON مجانية. يضيف Pro الكتابة المجمّعة والمقارنة وتقارير CSV/PDF والكتابة الموثّقة المدعومة وأدوات NTAG21x وMIFARE Classic. تُخفى إعلانات البانر أثناء سريان Pro.

يمكنك بدء تجربة سبعة أيام بنفسك داخل التطبيق الرئيسي أو شراء وصول دائم بدفعة واحدة. لا تتطلب التجربة دفعًا ولا تخصم رسومًا تلقائيًا عند انتهائها. يتجدد الاشتراك السنوي تلقائيًا ما لم يُلغَ في Google Play. تظهر الخطط المتاحة والأسعار المحلية قبل الشراء. استعد المشتريات باستخدام حساب Play الأصلي.

## البيانات والمساعدة

تُعالج بيانات الوسوم محليًا. عرض UID كاملًا وحفظ المحتوى كاملًا معطّلان افتراضيًا. يُحتفظ بسجل القراءة والكتابة لمدة 30 يومًا وتُحذف الإدخالات الأقدم عند بدء التطبيق؛ تبقى القوالب والوسوم المحفوظة حتى حذفها. تحليلات الاستخدام وتقارير الأعطال اختيارية ومعطّلة افتراضيًا. قد تستخدم الإعلانات والمدفوعات وتشخيصات ML Kit خدمات Google؛ لا يزيل Pro جميع حزم SDK.

تدعم الواجهة وصفحات التعريف الإنجليزية والصينية واليابانية والألمانية والإسبانية والبرتغالية والإندونيسية والعربية والروسية. الأدلة متاحة [بالإنجليزية](docs/getting-started.md) و[الصينية المبسطة](docs/zh-CN/getting-started.md)، والأسئلة الشائعة [بالإنجليزية](docs/faq.md) و[الصينية المبسطة](docs/zh-CN/faq.md).

[أبلغ عن مشكلة](https://github.com/hienao/NFC-Studio/issues/new?template=bug_report.yml) أو [اقترح ميزة](https://github.com/hienao/NFC-Studio/issues/new?template=feature_request.yml) بالإنجليزية أو الصينية. لا تنشر UID أو المحتوى الشخصي أو كلمات المرور أو المفاتيح أو النسخ الاحتياطية الحقيقية. [المساهمة بالإنجليزية والصينية](CONTRIBUTING.md) · [التغييرات بالإنجليزية والصينية](CHANGELOG.md).

هذا المستودع للتعريف والتوثيق والملاحظات. شيفرة التطبيق خاصة؛ لا يمنح المستودع ترخيصًا مفتوح المصدر للتطبيق أو مواده.

[الموقع (EN/ZH/JA/DE)](https://apps.51cloud.de/nfc-studio/) · [الخصوصية بالإنجليزية والصينية واليابانية والألمانية](https://hienao-apps.pages.dev/nfc-studio/privacy/) · [الدعم](mailto:shiwentao666@gmail.com)
