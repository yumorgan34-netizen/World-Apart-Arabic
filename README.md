<div dir="rtl" align="center">

# تعريب World Apart — عالم منفصل

تعريب عربي كامل لِـ World Apart (Steam AppID 4209920): القوائم والحوارات والمهام والأسماء والأوصاف والمهارات وتعليمات محادثات الشخصيات بالعربية، بترجمة جديدة كاملة من النص الصيني الأصلي، وبملحق عرض يتولّى تشكيل الحروف العربية واتجاه الكتابة وقت اللعب.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/World-Apart-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.1**](https://github.com/yumorgan34-netizen/World-Apart-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/World-Apart-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/World-Apart-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

عالم خلود صيني (Xianxia) بين بلدة هووانغ والمدن والطوائف والأسواق والمزادات، حيث يصبح اللاعب «سيد الكهف» ويدير كهفه وتلاميذه ومهامه وحواراته مع شخصيات لكل منها حياتها وشخصيتها.

**جديد v1.1:** أُعيدت ترجمة اللعبة كاملة **من النص الصيني الأصلي** بمسرد موحّد (**379 مصطلحًا**، منها 230 إلزامية)، فصارت المصطلحات متسقة بين القوائم والحوارات وتعليمات الذكاء الاصطناعي. ويُخزَّن النص العربي الآن **منطقيًا غير مشكَّل**، ويتولّى ملحق BepInEx المرفق (`WorldApartArabic.dll`) تشكيل الحروف العربية ولفّ الأسطر وترتيب العرض من اليمين إلى اليسار وقت العرض — ما يعالج مشكلة انعكاس ترتيب الأسطر والأرقام التي ظهرت في v1.0.

التعريب يغطّي **69,452 نصًا** (68,817 نصًا إنجليزيًا أصليًا في 405 جداول Luban + 635 نصًا صينيًا لم تكن مترجمة في النسخة الإنجليزية: الإنجازات وحوارات AVG وأسباب الانكسار وبعض نصوص الشخصيات)، وتظهر العربية في قائمة اللغات باسم **«العربية»**.

| | |
|---|---|
| **اللعبة** | World Apart (不问凡尘) |
| **المعرّف على Steam** | [4209920](https://store.steampowered.com/app/4209920) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.1 — 2026-12-27 |
| **نسخة اللعبة المختبرة** | v0.69.7638446 (Steam) — Unity 2022.3.43f1 IL2CPP · YooAsset · Luban |
| **ملفات التعريب (3 حزم)** | 134,766,735 بايت (128.5 م.ب) |
| **الحمولة الكاملة (مع BepInEx و.NET 6 والملحق)** | 230,563,920 بايت (219.9 م.ب) — 233 ملفًا |
| **حجم حزمة ZIP** | 192.1 م.ب (201,392,700 بايت) |
| **صيغة التوزيع** | حزمة ZIP — لانشر + ملفات ترجمة + ملحق العرض |

## ما الذي يشمله

- القوائم الرئيسية والإعدادات ورسائل اللعب والعناصر والمهارات والأوصاف والإنجازات.
- الحوارات والمهام والسرد وأسماء الشخصيات والأماكن والطوائف.
- نصوص محادثات الشخصيات المولّدة بالذكاء الاصطناعي (الشخصيات والمواضيع وتعليمات النموذج) لتتحدث الشخصيات بالعربية.
- **ملحق التشكيل:** `WorldApartArabic.dll` (BepInEx 6) يشكّل النص العربي المنطقي ويعيد ترتيبه بصريًا (RTL) عند كل إطار عرض، بما في ذلك الأسطر المختلطة مع الأرقام والرموز ووسوم الألوان، دون المساس بالحفظ أو بملفات اللعبة الأصلية.
- **الخطوط:** خطّا اللعبة الديناميكيان (STKAITI و msyh) مدموجان بحروف عربية كاملة (أشكال الحروف والحركات والترقيم).
- **اللانشر:** تثبيت/إزالة/فحص مع نسخة احتياطية في `%LOCALAPPDATA%\UglaWorldApartArabic`، وواجهة عربية ومعاينة. يثبّت الحزم الثلاث وبيئة BepInEx 6 و‏.NET 6 والملحق، ويولّد مكتبات الربط (interop) محليًا عند أول تشغيل.
- لقطات من الإصدار v1.1 (اللعبة v0.69.7638446):

<table>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/01-launcher.png"><img src="docs/screenshots/01-launcher.png" width="420"></a><br><sub>واجهة اللانشر — الإصدار 1.1</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/02-menu.png"><img src="docs/screenshots/02-menu.png" width="420"></a><br><sub>القائمة الرئيسية بالعربية</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/03-settings.png"><img src="docs/screenshots/03-settings.png" width="420"></a><br><sub>إعدادات اللعبة — عرض عربي من اليمين إلى اليسار</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/04-dialogue.png"><img src="docs/screenshots/04-dialogue.png" width="420"></a><br><sub>حوار داخل اللعبة مع لوحة المفاتيح العربية</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/05-worldmap.png"><img src="docs/screenshots/05-worldmap.png" width="420"></a><br><sub>خريطة بلدة هووانغ والمهام</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/06-memories.png"><img src="docs/screenshots/06-memories.png" width="420"></a><br><sub>شاشة بحر الذكريات</sub></td>
</tr>
</table>

## قبل التثبيت

- نسخة أصلية من **World Apart** على Steam (رقم اللعبة 4209920) — Windows.
- تشغيل Steam وتسجيل الدخول بحساب يملك اللعبة؛ اللعبة نفسها تتطلب ذلك.
- إغلاق اللعبة تمامًا قبل التثبيت.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة.
- **إن كان لديك v1.0 مثبتًا:** أزله أولًا من لانشر v1.0 (أو نفّذ «التحقق من سلامة ملفات اللعبة» في Steam) ثم ثبّت v1.1.

## التثبيت

1. نزّل الحزمة `World_Apart_Arabic_v1.1.zip` وفك ضغطها في مجلد فارغ.
2. شغّل `WorldApartArabic.exe` — يمكنك تجربته بلا تثبيت عبر زر المعاينة، أو الضغط مباشرة على **«ثبّت التعريب»**.
3. تأكّد من مجلد اللعبة (يُكتشف تلقائيًا من Steam عادةً)، وإن لم يظهر اضغط **«استعراض»**.
4. بعد التثبيت، شغّل اللعبة من Steam ثم: **الإعدادات ← Graphics ← Language ← «العربية»** إن لم تكن محددة تلقائيًا.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
WorldApartArabic.exe --install --dir "مسار مجلد اللعبة"
WorldApartArabic.exe --check   --dir "مسار مجلد اللعبة"
WorldApartArabic.exe --uninstall --dir "مسار مجلد اللعبة"
```

البرنامج لا يحتاج Python ولا اتصالًا بالإنترنت للتثبيت. يتحقق من ملفات اللعبة، ويحفظ نسخة أصلية من كل ملف يستبدله، ثم يثبّت التعريب. ملفات الحفظ وتقدم اللاعب لا تُلمس.

> **ملاحظة الأداء:** التثبيت ينسخ نحو 220 م.ب وقد يحتاج دقيقة أو دقيقتين. **أول تشغيل** بعد التثبيت أطول قليلًا (قد تظهر نافذة سوداء لـ BepInEx) لأن الملحق يجهّز مكتبات الربط مع اللعبة محليًا في مجلد اللعبة، ثم تفتح اللعبة تلقائيًا. التشغيلات التالية تكون عادية.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `WorldApartArabic.exe` واضغط **«أزل التعريب»**، أو نفّذ:

```bat
WorldApartArabic.exe --uninstall --dir "مسار مجلد اللعبة"
```

3. تعيد الإزالة الملفات الأصلية الثلاثة من النسخة الاحتياطية، وتحذف ملحق BepInEx والبيئات التي أضافها التعريب، وتترك ملفات الحفظ كما هي.
4. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> النسخة الاحتياطية تُحفظ في `%LOCALAPPDATA%\UglaWorldApartArabic`، وتُستعاد تلقائيًا عند الإزالة.

## التحقق من الحزمة

```bat
certutil -hashfile World_Apart_Arabic_v1.1.zip SHA256
```

البصمة الصحيحة في `SHA256SUMS.txt`:

`8c613d3b2be199f9d5296f9551345bdb1d87841bbe6bac069f87e29870d90cbe`

## حدود التعريب

- **خانة اللغة:** اللعبة لا تحتوي خانة عربية أصلًا؛ يستخدم التعريب خانة الإنجليزية (`en-US`) ويعرض اسمها في الإعدادات باسم **«العربية»**. لذلك تظهر الواجهة عربية مباشرة عند اختيار الإنجليزية/اللغة الافتراضية، ويمكن اختيار «العربية» صراحة من قائمة اللغة.
- **الصوت والفيديو:** الحوارات الصوتية والأفلام السينمائية تبقى بلغاتها الأصلية، والترجمة الصينية المطبوخة في فيديو الافتتاح لا تتغير (هي جزء من الفيديو)، وكذلك اللافتات واللوحات المرسومة داخل الخلفيات الفنية.
- **محادثات الذكاء الاصطناعي:** محادثات الشخصيات المولّدة بالذكاء الاصطناعي تحتاج اتصالًا بالإنترنت وخدمة اللعبة؛ ترجمنا نصوص الشخصيات والمواضيع وتعليمات النموذج إلى العربية، لكن جودة الصياغة النهائية تعتمد على النموذج المستخدم في اللعبة. الإعدادات تدعم أيضًا نموذجًا مخصصًا متوافقًا مع OpenAI.
- **أسماء اللاعبين المحفوظة** (مثل اسم الشخصية الذي أدخله اللاعب) تبقى كما كُتبت.
- **الصور:** النصوص المطبوخة داخل الصور لا تتغير؛ التعريب يغطي النصوص داخل ملفات اللعبة.
- **BepInEx و.NET 6:** يشحن التعريب BepInEx 6 و‏.NET 6 لتشغيل ملحق التشكيل (رخصة BepInEx: LGPL-2.1، ورخصة .NET: MIT). بعض برامج مكافحة الفيروسات قد تنبّه إلى `winhttp.dll` أو وجود نافذة BepInEx؛ هذا سلوك معروف لأدوات BepInEx وليس إصابة. يمكنك تعطيل نافذة السجل من `BepInEx\config\BepInEx.cfg`.
- **تحديثات اللعبة:** التعريب مبني على حزم بيانات اللعبة (المحتوى اللغوي والحزم الثلاث متطابقة بين v0.67.7635912 و‏v0.69.7638446)، ومُختبر على v0.69.7638446. تحديثات اللعبة المستقبلية التي تغيّر بيانات Luban أو محرك IL2CPP قد تتطلب إعادة التحقق من الملحق أو تحديثًا للتعريب.
- **الفحص:** فحص ثابت كامل (قبول 69,452/69,452 نصًا، 0 محارف عرض مسبق أو تحكم اتجاه أو تشكيل في البيانات، مطابقة المسرد 100%، 391/391 جدولًا في الحزمة المعاد بناؤها، تغطية الخطين لكامل الحروف، اختبار آلي لتثبيت اللانشر وإزالته) وفحص بصري داخل اللعبة v0.69.7638446: القائمة الرئيسية، الإعدادات، خريطة العالم، شاشة بحر الذكريات، وحوار داخل اللعبة؛ لم تُجرَ جولة لعب كاملة لكل الشاشات.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.1 — 2026-12-27

- **إعادة ترجمة كاملة من الصينية** (69,452 نصًا: 61,856 في القوائم والحوارات والبيانات + 5,119 و1,842 تعليمات محادثات + 635 نصًا صينيًا خاصًا) بمسرد موحّد من 379 مصطلحًا (230 إلزامية)، مع أرقام غربية موحّدة.
- **تخزين عربي منطقي غير مشكَّل** في الحزم، و**ملحق عرض** `WorldApartArabic.dll` (BepInEx 6، 26,112 بايت) يتولّى التشكيل واللف والترتيب من اليمين إلى اليسار وقت العرض — يعالج انعكاس ترتيب الأسطر/الأرقام الذي ظهر في v1.0.
- **لانشر v1.1:** يثبّت الحزم الثلاث وبيئة BepInEx 6 و‏.NET 6 والملحق (233 ملفًا)، يولّد interop محليًا عند أول تشغيل، وينظّف كل ما أضافه عند الإزالة.
- فحوص: 69,452/69,452 نصًا مقبولًا (0 مرفوض)، 0 محارف عرض مسبق/تحكّم اتجاه في البيانات، تغطية الخطين 100%، 391/391 جدولًا في الحزمة المعاد بناؤها، اختبار تثبيت/إزالة آلي، وفحص بصري داخل اللعبة v0.69.7638446.

### v1.0 — 2026-12-26

- الإصدار الأول: تعريب 68,817 نصًا إنجليزيًا فريدًا في 405 جداول Luban + 635 نصًا صينيًا (2,176 حقلًا).
- دمج حروف عربية كاملة في خطي اللعبة الديناميكيين (STKAITI و msyh) مع تشكيل بصري مسبق يحافظ على وسوم الألوان والرموز.
- لانشر مستقل: تثبيت/إزالة/فحص مع نسخة احتياطية واستعادة، ومعاينة للواجهة.

## الاعتمادات والحقوق

- **اللعبة:** World Apart (不问凡尘) — تطوير ونشر Nuverse.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel)
- **مكوّنات الطرف الثالث:** BepInEx 6 (LGPL-2.1) و‏.NET 6 (MIT) — التفاصيل في [NOTICE.md](NOTICE.md).
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for **World Apart** (Steam AppID 4209920): menus, HUD, settings, quests, dialogue, NPC names and titles, items, skills, achievements and the AI-NPC prompt texts in Arabic — 69,452 units (68,817 English-origin strings across 405 Luban tables plus 635 Chinese-only strings, 2,176 fields), re-translated in v1.1 from the original Chinese source with a unified 379-term glossary.

**v1.1** stores the Arabic text logically (unshaped, unvocalized) and ships a small BepInEx 6 plugin (`WorldApartArabic.dll`) that applies Arabic contextual shaping, line wrapping and right-to-left ordering at render time — fixing the reversed inline order seen in v1.0. Arabic glyphs are merged into the game's two dynamic TMP source fonts (STKAITI and msyh). The launcher installs the three patched bundles plus BepInEx 6 and .NET 6 (needed by the plugin), generates IL2CPP interop locally on first run, and removes everything it added on uninstall.

Install: close the game, unzip `World_Apart_Arabic_v1.1.zip`, run `WorldApartArabic.exe`, confirm the game folder and press **ثبّت التعريب** (install), then launch the game from Steam and select **العربية** in Settings → Graphics → Language if it is not already selected. If you have v1.0 installed, uninstall it first (or verify game files in Steam). Uninstall from the same tool (restores the three original files and removes BepInEx/.NET) or verify game files in Steam.

Tested on game version v0.69.7638446 (the localization bundles are unchanged since v0.67.7635912). The game has no native Arabic slot; the localization uses the English (`en-US`) slot and relabels it **العربية** in the language list. Voice-over and cinematic videos stay in their original languages, and subtitles or signs baked into videos/artwork are unchanged. AI-generated NPC chats require an internet connection and the game's AI service. Save files are never touched. This pack contains translation files plus the open-source BepInEx/.NET runtimes required by the rendering plugin — no game assets. World Apart and its assets belong to their owners; BepInEx is LGPL-2.1 and .NET is MIT (see [NOTICE.md](NOTICE.md)).
