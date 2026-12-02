<div dir="rtl">

# 365 Day & Night – Monthly Accessible Themes

**امنح VS Code مظهرًا جديدًا كل شهر: 48 سمة مصممة لسهولة الوصول، بتباين مُقاس، تتبدل بين النهار والليل بنقرة واحدة أو من تلقاء نفسها. هذه السمات مُدرجة في [وثائق VS Code](https://code.visualstudio.com/docs/configure/accessibility/accessibility#_recommended-themes-for-color-vision-accessibility) ضمن قسم "Recommended themes for color vision accessibility".**

![VS Code documentation section 'Recommended themes for color vision accessibility' listing 365 Day & Night](https://raw.githubusercontent.com/mickaellherminez/365-daynight-vscode-theme-ext/main/assets/screenshots/vscode-docs-listing.png)

*[Source: VS Code documentation, captured on 2026-12-02](https://code.visualstudio.com/docs/configure/accessibility/accessibility#_recommended-themes-for-color-vision-accessibility)*

[![الإصدار في Marketplace](https://vsmarketplacebadges.dev/version-short/mickaellherminez.365-daynight-vscode-theme-ext.svg?subject=Marketplace&style=flat)](https://marketplace.visualstudio.com/items?itemName=mickaellherminez.365-daynight-vscode-theme-ext)
[![عدد التثبيتات](https://vsmarketplacebadges.dev/installs-short/mickaellherminez.365-daynight-vscode-theme-ext.svg?style=flat)](https://marketplace.visualstudio.com/items?itemName=mickaellherminez.365-daynight-vscode-theme-ext)
[![عدد التنزيلات](https://vsmarketplacebadges.dev/downloads-short/mickaellherminez.365-daynight-vscode-theme-ext.svg?style=flat)](https://marketplace.visualstudio.com/items?itemName=mickaellherminez.365-daynight-vscode-theme-ext)
[![التقييم](https://vsmarketplacebadges.dev/rating-short/mickaellherminez.365-daynight-vscode-theme-ext.svg?style=flat)](https://marketplace.visualstudio.com/items?itemName=mickaellherminez.365-daynight-vscode-theme-ext&ssr=false#review-details)
[![عدد التنزيلات على Open VSX](https://img.shields.io/open-vsx/dt/mickaellherminez/365-daynight-vscode-theme-ext?label=Open%20VSX%20downloads)](https://open-vsx.org/extension/mickaellherminez/365-daynight-vscode-theme-ext)
[![حالة CI](https://img.shields.io/github/actions/workflow/status/mickaellherminez/365-daynight-vscode-theme-ext/ci.yml?branch=main&label=CI)](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/actions/workflows/ci.yml)
[![رخصة MIT](https://img.shields.io/github/license/mickaellherminez/365-daynight-vscode-theme-ext)](../LICENSE)
[![مُدرجة في وثائق VS Code](https://img.shields.io/badge/VS%20Code%20docs-listed-0A66C2)](https://code.visualstudio.com/docs/configure/accessibility/accessibility#_recommended-themes-for-color-vision-accessibility)
[![تقرير تدقيق إمكانية الوصول](https://img.shields.io/badge/accessibility%20audit-report-0A66C2)](AUDIT.md)

<div dir="ltr">

```sh
code --install-extension mickaellherminez.365-daynight-vscode-theme-ext
```

</div>

أو ثبّتها من [Marketplace](https://marketplace.visualstudio.com/items?itemName=mickaellherminez.365-daynight-vscode-theme-ext) أو [Open VSX](https://open-vsx.org/extension/mickaellherminez/365-daynight-vscode-theme-ext). تتطلب VS Code 1.96 أو أحدث.

اطّلع على كل شهر وكل نسخة، واقرأ التدقيق في صورة رسوم بيانية، على [الموقع](https://365daynight.mickaellherminez.net/ar/).

*اقرأ هذه الصفحة بـ: [English](../README.md) · [Français](README_fr.md) · [Español](README_es.md) · [Deutsch](README_de.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [中文](README_zh.md) · [日本語](README_ja.md) · [हिंदी](README_hi.md)*

![عرض توضيحي في VS Code: يغيّر سهما زر شريط الحالة الشهر من أكتوبر إلى ديسمبر، وتبدّل النقرة على الزر من Light إلى Dark، ويطبّق رابط في تلميحه High Contrast](https://raw.githubusercontent.com/mickaellherminez/365-daynight-vscode-theme-ext/main/assets/screenshots/demo-months.gif)

## لماذا تختارها

### 🗓️ مظهر جديد كل شهر

الصقيع في يناير، والبراعم الصغيرة في مارس، والبحيرة الشاطئية في يوليو، وأوراق الخريف في أكتوبر، والليل القطبي في ديسمبر. النافذة كلها تتبع الفصل: المحرر والشريط الجانبي وعلامات التبويب والطرفية وشريط الحالة والدردشة ورسم Git البياني ومحرر الدمج.

**الدليل:** 12 شهرًا بأربع سمات لكل شهر، Light وDark وHigh Contrast وHigh Contrast Light، وأكثر من 480 لونًا في كل سمة. [شاهدها كلها](#الأشهر-الاثنا-عشر).

### 👁️ مصممة لتبقى مقروءة

يبلغ تباين النص 4.5:1 على الأقل (WCAG AA) في سمات Light وDark، و7:1 (WCAG AAA) لكل النص في سمات High Contrast، باستثناء الأسطر المحددة في وحدة تحكم تصحيح الأخطاء (4.5:1). تبقى ألوان الشيفرة والأخطاء وتغييرات Git مميزة في محاكاة عمى الألوان، وتتميز التعليقات والشيفرة المهملة وغير الصالحة أيضًا بالخط المائل أو الشطب أو التسطير.

**الدليل:** يجب أن تجتاز كل سمة تدقيقًا آليًا يضم أكثر من 250 فحصًا قبل كل إصدار، ويعرض [التقرير الكامل](AUDIT.md) نتائج كل سمة وحدود التدقيق. يُفحص عمى الألوان بالمحاكاة، لذا نرحب كثيرًا بملاحظات الأشخاص الحقيقيين: [انضم إلى دعوة المختبرين](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/issues/47).

### 🌗 النهار والليل دون تفكير

انقر على زر شريط الحالة للتبديل بين Light وDark. أو دع الإضافة تتبع الساعة في الأوقات التي تختارها، أو مظهر نظامك.

**الدليل:** الوضع التلقائي معطل افتراضيًا، فلا تتغير سمتك إلا إذا طلبت ذلك. ويُحترم الشهر الذي اخترته واختياراتك اليدوية.

## الأشهر الاثنا عشر

![معاينة السمات الـ 48: نسخة فاتحة وداكنة وعالية التباين وفاتحة عالية التباين لكل شهر من يناير إلى ديسمبر](https://raw.githubusercontent.com/mickaellherminez/365-daynight-vscode-theme-ext/main/assets/screenshots/year.png)

| الشهر | الأجواء | الشهر | الأجواء |
| --- | --- | --- | --- |
| يناير | صقيع | يوليو | بحيرة شاطئية |
| فبراير | ضباب الخزامى | أغسطس | رمل دافئ |
| مارس | براعم صغيرة | سبتمبر | قطاف العنب |
| أبريل | زخات أبريل | أكتوبر | أوراق الخريف |
| مايو | مرج مزهر | نوفمبر | ضباب وأحراش |
| يونيو | أيام طويلة | ديسمبر | ليل قطبي |

يذكر [الدليل الكامل](GUIDE_ar.md#الأشهر-الاثنا-عشر) ألوان كل سمة.

## كيفية الاستخدام

على Mac، استخدم `Cmd` بدلًا من `Ctrl`.

| لكي… | افعل هذا |
| --- | --- |
| **تختار سمة** | اضغط `Ctrl+K` ثم `Ctrl+T`، واكتب **365** |
| **تبدّل بين Light وDark** | انقر على `LGT` أو `DRK` في شريط الحالة أسفل اليمين |
| **تغيّر الشهر** | انقر على السهمين حوله: `‹ 10 DRK ›` |
| **تعود إلى الشهر الحالي** | شغّل `365: Back to the current month` من لوحة الأوامر (`Ctrl+Shift+P`) |
| **تستخدم التباين العالي** | شغّل `365: Apply High Contrast theme` أو `365: Apply High Contrast Light theme` |
| **تخرج من التباين العالي** | شغّل `365: Apply Light theme` أو `365: Apply Dark theme` |
| **تشغّل الوضع التلقائي** | افتح الإعدادات (`Ctrl+,`)، وابحث عن **365DayNight** وحدد **Enable** |
| **تضيف اختصار لوحة مفاتيح** | اضغط `Ctrl+K` ثم `Ctrl+S`، واكتب **365**، وانقر نقرًا مزدوجًا على أمر ثم اضغط مفاتيحك. لا يوجد أي اختصار افتراضيًا |

### الوضع التلقائي

عند استخدام سمة 365 لأول مرة، تسألك الإضافة مرة واحدة إن كنت تريد التبديل التلقائي. لا يتغير شيء دون اختيارك.

![عرض توضيحي في VS Code: بعد اختيار November Light في منتقي السمات، يعرض إشعار اتباع الساعة أو اتباع النظام أو عدم فعل شيء، وتؤكد النقرة على Follow the clock تشغيل التبديل التلقائي](https://raw.githubusercontent.com/mickaellherminez/365-daynight-vscode-theme-ext/main/assets/screenshots/demo-first-use.gif)

يمكنك بعد ذلك اختيار أوقاتك. يُطبَّق الوقت الجديد بعد نحو ثانيتين من توقفك عن الكتابة.

![عرض توضيحي في VS Code: في الإعدادات يُحدَّد 365 Day Night: Enable، ثم يطبّق وقت مضى في Night Start السمة Dark، وتطبّق العودة إلى 19:00 السمة Light](https://raw.githubusercontent.com/mickaellherminez/365-daynight-vscode-theme-ext/main/assets/screenshots/demo-auto.gif)

**➡️ يشرح [الدليل الكامل](GUIDE_ar.md) كل شيء:** [الوضع التلقائي وأوقاته](GUIDE_ar.md#التبديل-التلقائي-بين-النهار-والليل)، و[اتباع نظامك](GUIDE_ar.md#اتّباع-نظامك)، و[كل الأوامر](GUIDE_ar.md#الأوامر)، و[كل الإعدادات](GUIDE_ar.md#الإعدادات).

## سهولة الوصول

- **نص مقروء:** WCAG AA في سمات Light وDark، وAAA لكل النص في سمات High Contrast، باستثناء الأسطر المحددة في وحدة تحكم تصحيح الأخطاء.
- **عمى الألوان:** تُحاكى ألوان الشيفرة والتنبيهات لعمى الأحمر وعمى الأخضر وعمى الأزرق.
- **ليس اللون وحده:** التعليقات والمعاملات والسمات بخط *مائل*، والشيفرة المهملة ~~مشطوبة~~، والشيفرة غير الصالحة مسطّرة.
- **لوحة المفاتيح وقارئات الشاشة:** لسمات High Contrast إطار تركيز واضح، ولكل جزء من زر شريط الحالة تسمية منطوقة خاصة به.

هل هناك شيء يصعب قراءته؟ [أخبرنا](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/issues/new/choose). [مزيد من التفاصيل](GUIDE_ar.md#سهولة-الوصول-أولًا) و[تقرير التدقيق الكامل](AUDIT.md).

## مظهر جديد في 1.0

أعيد تصميم كل السمات في الإصدار 1.0.0، وتُحفظ سمتك المختارة وإعداداتك واختصاراتك. هل تفضل المظهر السابق؟ [إليك طريقة العودة](GUIDE_ar.md#مظهر-جديد-وكيفية-العودة-إلى-السابق).

## الأسئلة الشائعة

**كيف أجعل VS Code يبدّل تلقائيًا بين سمة فاتحة وسمة داكنة؟**
ثبّت الإضافة واضبط `"365DayNight.enable": true`. تُطبَّق السمة الفاتحة من 7:00 إلى 19:00، والسمة الداكنة ليلًا. يمكنك تغيير هذه الساعات باستخدام `365DayNight.dayStart` و`365DayNight.nightStart`.

**هل يستطيع VS Code اتّباع الوضع الفاتح أو الداكن لنظامي مع هذه السمات؟**
نعم. اضبط `"365DayNight.enable": true` و`"365DayNight.mode": "system"`. نظامك يختار بين الفاتح والداكن، وتُبقي الإضافة السمات على الشهر الحالي.

**هل توجد سمة VS Code مناسبة لعمى الألوان؟**
نعم. اختُبرت كل السمات بمحاكاة عمى الأحمر وعمى الأخضر وعمى الأزرق، وتتميز التعليقات والشيفرة المهملة وغير الصالحة أيضًا بالخط المائل أو الشطب أو التسطير.

**هل ستغيّر الإضافة سمتي دون أن تسألني؟**
لا. الوضع التلقائي معطّل افتراضيًا. وبدونه لا تتغيّر السمة إلا عندما تختار واحدة أو تنقر على زر شريط الحالة. عند استخدامك سمة 365 لأول مرة، يعرضه عليك إشعار، ولا يتغيّر شيء دون أن تختار.

**هل يمكنني استخدام سمة واحدة فقط، مثل October Dark؟**
بالطبع. اخترها من منتقي السمات (`Ctrl+K Ctrl+T`) واترك الوضع التلقائي معطّلًا.

**ما فائدة السمات عالية التباين؟**
صُممت لضعف البصر، والبيئات شديدة الإضاءة، وجلسات البرمجة الطويلة، وتقدّم تباين AAA (7:1) لكل النص (4.5:1 للأسطر المحددة في وحدة تحكم تصحيح الأخطاء) وحدودًا مرئية وإطار تركيز واضحًا. لكل شهر نسختان: نسخة داكنة، ونسخة فاتحة، High Contrast Light، للبيئات شديدة الإضاءة.

**كيف أجرّب نسخة جديدة قبل الجميع؟**
عند توفر نسخة تجريبية، افتح صفحة الإضافة في عرض الإضافات وانقر على **Switch to Pre-Release Version** (التبديل إلى النسخة التجريبية). يثبّت VS Code عندها النسخة التجريبية وتحديثاتها. للعودة إلى النسخة العادية، انقر على **Switch to Release Version** في الصفحة نفسها. ملاحظاتك على النسخة التجريبية مرحّب بها في [قضايا GitHub](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/issues). هناك [دعوة مفتوحة للمختبرين](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/issues/47) مع قائمة قصيرة بما يجب التحقق منه.

## التثبيتات والتنزيلات

[![رسم بياني للإجماليات التراكمية اليومية للإضافة: التثبيتات والتحديثات والتنزيلات على Visual Studio Marketplace، والتنزيلات على Open VSX. الأرقام الدقيقة في downloads.csv.](https://raw.githubusercontent.com/mickaellherminez/365-daynight-vscode-theme-ext/stats/downloads.png)](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/blob/stats/downloads.csv)

إجماليات تراكمية لكل يوم، تُحدَّث يوميًا من الأرقام العامة لـ Visual Studio Marketplace وOpen VSX. تحسب التنزيلات والتحديثات عمليات، لا مستخدمين. الأرقام الدقيقة في [downloads.csv](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/blob/stats/downloads.csv).

## هل أعجبتك السمات؟

⭐ تقييم على [Marketplace](https://marketplace.visualstudio.com/items?itemName=mickaellherminez.365-daynight-vscode-theme-ext&ssr=false#review-details) أو على [Open VSX](https://open-vsx.org/extension/mickaellherminez/365-daynight-vscode-theme-ext/reviews) يساعد مطورين آخرين على اكتشافها.

خطأ أو لون غير مقروء أو فكرة؟ [افتح بلاغًا](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/issues/new/choose). هل تريد المساهمة؟ راجع [CONTRIBUTING.md](../CONTRIBUTING.md). ملاحظات الإصدارات في [CHANGELOG](../CHANGELOG.md).

[MIT](../LICENSE) © Mickaël Lherminez

</div>
