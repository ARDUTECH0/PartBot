<p align="right"><a href="README.md"><img src="media/en.png" height="36" alt="English"></a></p>
<p align="center"><img src="media/ardutech.png" width="78" alt="ARDUTECH"></p>
<h1 align="center">PartBot <sup>by ARDUTECH</sup></h1>
<p align="center"><strong>اسأل عن القطعة، وشوف الدرج اللي فيه مكانها المسجّل.</strong></p>
<p align="center">
<a href="https://github.com/ARDUTECH0/PartBot/releases/download/v5.0.0/ARDUTECH-PartBot.exe"><img src="media/windows.png" height="38" alt="Windows x64"></a>
<a href="https://github.com/ARDUTECH0/PartBot/raw/refs/heads/main/downloads/PartBot-STL.zip"><img src="media/download.png" height="38" alt="Download STL"></a>
<a href="print/"><img src="media/models.png" height="38" alt="3D Models"></a>
<a href="https://www.youtube.com/@ArduTechs"><img src="media/youtube.png" height="38" alt="YouTube"></a>
<a href="mailto:seifemadat@gmail.com?subject=PartBot"><img src="media/order.png" height="38" alt="Custom order"></a>
</p>
<p align="center"><img src="media/find.gif" width="640" alt="PartBot drawer lookup"></p>

## ابدأ من هنا

| عايز تعمل إيه؟ | تبدأ بإيه؟ |
| --- | --- |
| تجربة البرنامج | [حمّل PartBot Studio 5.0 لويندوز 64 بت](https://github.com/ARDUTECH0/PartBot/releases/download/v5.0.0/ARDUTECH-PartBot.exe) واختار «تجربة بدون جهاز». واجهة البرنامج بالعربي. |
| تجهيز الوحدة | [راجع المسامير والأسلاك والأدوات](print/Assembly.ar.md) واختار عمود الكنترول المناسب قبل الشراء. |
| طباعة التصميم | [نزّل حزمة الطباعة](https://github.com/ARDUTECH0/PartBot/raw/refs/heads/main/downloads/PartBot-STL.zip) أو [تصفّح النماذج](print/). فيها ٢٠ ملف STL شاملة العينات والبدائل. |
| تشغيل الوحدة الحقيقية | استخدم كنترول مبرمج ومتوافق على نفس شبكة Wi-Fi. [تفاصيل الإصدار وبصمة الملف](https://github.com/ARDUTECH0/PartBot/releases/tag/v5.0.0). |

## شوف النموذج على المكتب

| [تحديد مكان القطعة](media/find-a-part.mp4) | [من جوّه PartBot](media/inside-partbot.mp4) |
| --- | --- |
| [![البحث عن البوردة](media/esp32.jpg)](media/find-a-part.mp4) | [![تركيب ناشر الإضاءة](media/diffuser.jpg)](media/inside-partbot.mp4) |
| شوف الإضاءة وهي بتتنقل بين الأدراج واستخراج القطعة بإيدك. | شوف التقسيمات والكنترول وشريط الليد والناشر قبل التشغيل. |

الفيديوهين من تصوير النموذج الفعلي، من غير صوت. اضغط على الصورة لفتح ملف الفيديو، واختار **Download raw file** لو المعاينة ما ظهرتش.

## من أول قطعة لأول بحث

1. **سجّل المكان.** في PartBot Studio اختار الدرج والخانة، وسجّل اسم المكوّن والكمية. ممكن تحط أكتر من نوع في نفس الدرج.
2. **ابحث.** جرّب كتابة اسم زي DHT22 أو استخدم الميكروفون. البرنامج بيطابق الطلب مع المخزون وبيبعت رقم الدرج للكنترول عبر Wi‑Fi.
3. **افتح الدرج المنوّر.** النور بيحدّد الدرج بالكامل. لو عندك أكتر من خانة، راجع الخانة المسجّلة على الشاشة.
4. **حدّث المخزون.** لو نقلت القطعة، غيّر مكانها في البرنامج. النظام بيعتمد على السجل، ومفيش استشعار تلقائي لمكان القطعة أو عددها.

![واجهة ربط وحدة الأدراج ومعاينة النموذج في PartBot Studio على ويندوز](media/studio.png)

### لو بتجهز مكونات بوردة

استورد قائمة المكونات **BOM** من EasyEDA. راجع المطابقات والكميات الناقصة، وصحّح أي اسم ملتبس قبل تأكيد الخصم. تقدر كمان تخصّص لون كل درج ونمط الإضاءة، وتحفظ إعدادات المشروع بصيغة JSON.

## تفاصيل التصميم

![النموذج المطبوع على مكتب الإلكترونيات](media/workbench.jpg)

| الجزء | النموذج المعروض |
| --- | --- |
| الوحدة | ٣ أدراج مطبوعة بتقنية FDM، بفتح يدوي |
| جسم الوحدة | عرض ٢١٢ × عمق ٩٥ × ارتفاع ٧٦ مم، من غير بروز الكنترول الخلفي |
| الإضاءة | شريط WS2812B قابل للعنونة، ١٢ ليد موزّعين على ٣ مجموعات |
| تثبيت الشريط | مجرى جانبي ومفاتيح تثبيت وناشر ضوء لكل درج |
| التحكم | كنترول واحد للوحدة عبر Wi‑Fi، مع تصميم حامل خلفي لـ ESP32‑C3 SuperMini |
| التوسعة | تركيب الوحدات جنب بعض أو فوق بعض، مع ضبط ترتيبها في البرنامج |

![تركيب التقسيمات داخل الدرج](media/divider.jpg)

## محتاج عدد أدراج مختلف؟

بنعمل وحدات حسب الطلب. ابعت لنا **عدد الأدراج، عرض وعمق وارتفاع المساحة بالسنتيمتر، وأبعاد أكبر قطعة**. لو عندك تفضيل للترتيب الأفقي أو الرأسي أو عدد الخانات، اكتبه في الرسالة. هنراجع معاك التصميم والتكلفة ومدة التنفيذ قبل تأكيد الطلب.

**[seifemadat@gmail.com](mailto:seifemadat@gmail.com?subject=PartBot)**

---

التحميل المتاح هو برنامج ويندوز وملفات الطباعة النهائية. الفيرموير والكود وملفات التصميم الأصلية غير مرفقة.

[English](README.md) · [ArduTechs on YouTube](https://www.youtube.com/@ArduTechs)
