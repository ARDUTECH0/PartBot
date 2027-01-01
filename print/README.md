# PartBot • Print guide | دليل الطباعة

**[Fasteners, parts and assembly](Assembly.md) · [المسامير والمكونات وخطوات التجميع](Assembly.ar.md)**

[قناة ArduTechs](https://www.youtube.com/@ArduTechs) · [طلب وحدة جاهزة](mailto:seifemadat@gmail.com?subject=PartBot)

**ابدأ بعينة [Logo-Test](Body/Logo-Test.stl) ثم اطبع درج واحد.** افتح ملفات STL بالمليمتر بنسبة 100%. جرّب طبقة 0.12 مم للعينة وراجع تفاصيل الرأس في معاينة التقطيع. العينة بتتطبع والنقش لفوق، لكن وش الدرج رأسي، فراجع الدرج الأول قبل تكرار الطباعة.

**Start with the engraving coupon, then print one drawer.** Import the meshes in millimetres at 100% scale. A 0.12 mm layer is a starting point for the coupon. Check the vertical engraving on a real drawer before printing the rest.

## المطلوب لوحدة واحدة | One three-drawer unit

| Folder | STL | Qty | الاستخدام |
| --- | --- | --- | --- |
| [Fit-Test](Fit-Test/) | TestBase + TestCap | 1 each | عينة مقاسات المسامير قبل الطباعة |
| [Body](Body/) | Frame | 1 | جسم الوحدة |
| [Body](Body/) | Drawer01, Drawer02, Drawer03 | 1 each | ثلاثة أدراج إجمالًا |
| [Lighting](Lighting/) | LED_Cassette, LED_Bezel | 1 each | حامل الشريط والإطار الأمامي |
| [Lighting](Lighting/) | Stop | 2 | مفتاح في كل طرف |
| [Lighting](Lighting/) | Diffuser_print3 | 3 | ناشر أبيض لكل درج، الملف فيه قطعة واحدة |
| [Dividers](Dividers/) | Insert-4 or Insert-7 | Optional | اختار التقسيمة حسب احتياجك |
| [Expansion](Expansion/) | Joiner_print2_per_seam | 2 per seam | ربط وحدتين، مش مطلوب لوحدة منفردة |

اختار مجموعة كنترول واحدة فقط. **Choose one controller mount.**

- [Original](Original/) — ESP_Base + ESP_Cover. اطبع واحدة من كل قطعة للنسخة الأصلية.
- [C3](C3/) — Base-Reuse + Carrier + Retainer + Cover-C3. One of each for the ESP32-C3 SuperMini with downward-facing pins. Skip Base-Reuse if the original base is already fitted. لو القاعدة القديمة موجودة، اطبع الثلاث قطع التانية بس. اتأكد إن فتحة USB-C مقابلة للمنفذ وإن البنات والفيشة مش مضغوطين قبل قفل الغطاء.

![Engraving locations](Engraving.png)

## تركيب الإضاءة | Lighting

افصل التغذية. قبل ربط الوحدات، دخّل الشريط من الجنب تحت حافتي الحامل. وسّطه، وثبّت مفتاح Stop من الأمام في كل طرف والسنّين للخلف. مرّر السلك ناحية الضهر، ثم ركّب الناشرات والإطار. راجع مشوار الأدراج قبل التشغيل.

With power disconnected, slide the strip in from the side before joining modules. Centre it under the retaining lips. Fit a stop at each end from the front, tabs pointing back. Route the cable to the rear, fit the diffusers and bezel, and check drawer travel. The reference strip is 200 mm long, 10 mm wide, with 12 addressable LEDs.

![Strip stops](Stops.png)

## حامل الكنترول | C3 mount

![Controller assembly](C3-assembly.png)

![Pins facing the base](C3-pins.png)

الموديلات اتراجعت رقميًا. اختبر الخلوص على قطعك الفعلية قبل تكرار الطباعة. المقاس الخارجي للجسم في وضع الاستخدام 212 × 95 × 76 مم من غير الكنترول. مفاتيح التوسعة للمحاذاة فقط.

Digital fit checks only. Verify your hardware before printing multiple sets. The housing measures 212 × 95 × 76 mm in use, excluding the rear controller. The joiners align adjacent modules and are not load-bearing hangers.
