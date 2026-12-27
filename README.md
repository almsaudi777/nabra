<div dir="rtl" align="center">

<img src="assets/header.png" alt="نبرة" width="620">

---

[![تحميل نبرة](https://img.shields.io/badge/%D8%AA%D8%AD%D9%85%D9%8A%D9%84_%D9%86%D8%A8%D8%B1%D8%A9-Windows-0aa8ff?style=for-the-badge&logo=windows)](https://github.com/almsaudi777/nabra/releases/latest/download/NabraSetup.exe)
[![آخر إصدار](https://img.shields.io/github/v/release/almsaudi777/nabra?style=for-the-badge&label=%D8%A7%D9%84%D8%A5%D8%B5%D8%AF%D8%A7%D8%B1&color=12243f)](https://github.com/almsaudi777/nabra/releases)
[![التحميلات](https://img.shields.io/github/downloads/almsaudi777/nabra/total?style=for-the-badge&label=%D8%A7%D9%84%D8%AA%D8%AD%D9%85%D9%8A%D9%84%D8%A7%D8%AA&color=12243f)](https://github.com/almsaudi777/nabra/releases)

**مساعد صوتي بالعربي لويندوز. تكلّم، وهي تنفّذ.**

<img src="assets/demo.gif" alt="عرض توضيحي: تقول افتح المتصفح فتفتحه نبرة" width="640">

<sub>عرض توضيحي</sub>

</div>

<div dir="rtl">

نبرة تسمع طلبك، وتشوف شاشتك، وتحرك الماوس وتكتب بدالك. تشتغل مع Gemini أو مع نموذج على جهازك.

> **الروابط الرسمية**
> التحميل من [صفحة الإصدارات](https://github.com/almsaudi777/nabra/releases) في هذا المستودع فقط. لا تحمّل نبرة من أي مكان ثاني.

## البداية

1. حمّل `NabraSetup.exe` وثبّته.
2. أنشئ حسابك بكلمة سر، واختر صورتك.
3. اختر النموذج: أضف مفتاح Gemini، أو اختر المحلي.
4. سجّل بصمة صوتك من 4 جمل.
5. اضغط «تشغيل المساعد» وتكلم.

## طريقة الاستخدام

1. شغّل المساعد من الصفحة الرئيسية.
2. اضغط `F8` وقل طلبك، مثل: «افتح المتصفح».
3. انتظر نبرة تنفّذ وترد عليك.
4. إذا تبي توقفها في أي لحظة اضغط `F9`.

**عشان يفهمك أحسن:** قل اسم البرنامج واضح، واطلب شي محدد. وإذا ما ضبط الأمر، قله بطريقة ثانية.

**فيه مشكلة؟** من صفحة «المساعدة» انسخ سجل الأخطاء، وافتح [بلاغ جديد](https://github.com/almsaudi777/nabra/issues/new) والصقه. السجل ممكن يكون فيه كلامك وأسماء ملفاتك، فراجعه قبل النشر.

## التحميل والتثبيت

المتطلبات: ويندوز ومايكروفون.

<p align="center"><a href="https://github.com/almsaudi777/nabra/releases/latest/download/NabraSetup.exe"><img src="https://img.shields.io/badge/DOWNLOAD-NABRA_FOR_WINDOWS-0aa8ff?style=for-the-badge&logo=windows&labelColor=12243f" alt="تحميل نبرة لويندوز" height="44"></a></p>

المثبّت غير موقّع رقمياً، فممكن ويندوز يطلع تحذير SmartScreen. إذا حمّلته من هنا، اضغط **More info** ثم **Run anyway**.

<img src="assets/how.png" alt="كيف تشتغل نبرة: صوتك ثم الفهم ثم الأمان ثم التنفيذ" width="100%">

## وش يقدر يسوي

| قل له | يسوي |
|---|---|
| «افتح المتصفح» | يفتح البرامج والمجلدات والألعاب |
| «ابحث في يوتيوب عن…» | يبحث في يوتيوب وقوقل وأمازون |
| «ادخل مكتبة ستيم» | يتنقل بين أقسام ستيم |
| «اضغط على الزر» | يشوف الشاشة ويحرك الماوس ويضغط |
| «حرك الماوس يمين» | يحرك المؤشر |
| «ارسم لي شجرة» | يرسم في الرسام |
| «وطّ الصوت» | يتحكم بالصوت والنوافذ والكتابة |

## شغّله مثل ما يناسبك

| | سحابي (Gemini) | محلي (على جهازك) |
|---|---|---|
| المفتاح | مفتاح Gemini من [AI Studio](https://aistudio.google.com) | بدون مفتاح |
| الإنترنت | مطلوب | للبحث وفتح المواقع بس |
| الخصوصية | الصوت ولقطة الشاشة تروح لقوقل | صوتك وشاشتك ما تطلع من جهازك |
| السرعة والدقة | أقوى في المهام الصعبة | حسب كرت الشاشة والمعالج |

المحلي يستخدم [Ollama](https://ollama.com) مع `qwen3.5:4b` و Whisper للعربي، والتطبيق ينزّل الناقص من صفحة «التعريفات».

## من داخل التطبيق

<table>
<tr>
<td width="50%"><img src="assets/home.png" alt="اختيار النموذج"><p align="center">اختيار النموذج</p></td>
<td width="50%"><img src="assets/voice.png" alt="بصمة الصوت"><p align="center">بصمة الصوت</p></td>
</tr>
<tr>
<td><img src="assets/usage.png" alt="استهلاك المفتاح"><p align="center">متابعة استهلاك المفتاح</p></td>
<td><img src="assets/account.png" alt="الإعدادات"><p align="center">الإعدادات وألوان الواجهة</p></td>
</tr>
</table>

</div>
