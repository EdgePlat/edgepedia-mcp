<p align="center"><img src="assets/logo.svg" width="96" alt="Edgepedia"></p>

<p align="center"><a href="README.md">English</a> · <strong>العربية</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.hi.md">हिन्दी</a></p>

# خادم Edgepedia MCP — موسوعة مجانية مفتوحة باللغة العربية

الخادم الرسمي لبروتوكول السياق النموذجي (MCP) لموسوعة [إيدجبيديا بالعربية (Edgepedia)](https://www.edgepedia.org/ar/)، وهي موسوعة معرفية مجانية ومنظمة وموثّقة بالمصادر من [Biostate AI](https://www.biostate.ai/) تضم أكثر من **521,000 مقال بالعربية** (إلى جانب الإنجليزية والصينية المبسّطة والهندية وأكثر من 1.6 مليون ترجمة عبر 31 لغة)، وتتوسع باستمرار. يتيح الخادم للمساعدات الذكية البحث في إيدجبيديا وقراءة المقالات الكاملة بالمصادر والاستشهادات.

**عنوان الخادم:** `https://www.edgepedia.org/mcp` (Streamable HTTP). مجاني بالكامل، دون مفتاح API، ودون تسجيل حساب، للقراءة فقط.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23121636.svg)](https://doi.org/10.5281/zenodo.23121636)

مدرج في [سجل MCP الرسمي](https://registry.modelcontextprotocol.io/v0/servers?search=ai.edgechat/edgepedia) باسم `ai.edgechat/edgepedia` وفي [معرض إضافات Gemini CLI](https://geminicli.com/extensions).

## تصفّح إيدجبيديا بالعربية

- **الصفحة الرئيسية للموسوعة العربية:** [www.edgepedia.org/ar/](https://www.edgepedia.org/ar/)
- **الأقسام المعرفية السبعة (521,111 مقالًا بالعربية مع أكثر من 2.8 مليون رابط داخلي):**
  - [العالم المادي والرياضيات](https://www.edgepedia.org/ar/edgepedia/topic/physical)
  - [الحياة والصحة](https://www.edgepedia.org/ar/edgepedia/topic/life)
  - [الأماكن والجغرافيا](https://www.edgepedia.org/ar/edgepedia/topic/places)
  - [التقنية والبيئة العمرانية](https://www.edgepedia.org/ar/edgepedia/topic/technology)
  - [المجتمع والتاريخ](https://www.edgepedia.org/ar/edgepedia/topic/society)
  - [الفنون والثقافة](https://www.edgepedia.org/ar/edgepedia/topic/culture)
  - [الرياضة والألعاب والترفيه](https://www.edgepedia.org/ar/edgepedia/topic/play)
- **كتب Edgepedia (بالعربية، مجانية للقراءة):** [www.edgepedia.org/ar/books](https://www.edgepedia.org/ar/books)
- **إعادة السرد البصري في Edgepedia (بالعربية):** [www.edgepedia.org/ar/retellings](https://www.edgepedia.org/ar/retellings)
- **بوابة المطورين وواجهة API بالعربية:** [www.edgepedia.org/ar/developers](https://www.edgepedia.org/ar/developers)

## التغطية والإصدار الحالي

- **إيدجبيديا 2.2.0 (13 ديسمبر 2026):** أضافت الموسوعة كاملة باللغة الهندية، و2,047 مقالة جديدة طلبها القراء، وتحديثات لـ 1,968 مقالة أخرى؛ وأصبحت جميع المقالات الـ 521,111 متاحة بالعربية والصينية المبسّطة والهندية.
- **إيدجبيديا 2.1.2 (7 ديسمبر 2026):** شملت إصلاحات لـ 19,982 مقالًا استنادًا إلى تقارير القراء.
- **إيدجبيديا 2.1.1 (4 ديسمبر 2026):** توسّعت التغطية العربية لتشمل جميع المقالات الـ 519,064 عبر جميع المواضيع السبعة، مع شجرة مواضيع وجغرافيا مترجمة بالكامل وملخصات عربية وأكثر من 2.8 مليون رابط داخلي بين المقالات العربية.
- مرّر المعامل `lang: "ar"` في أي من أدوات MCP الخمس (`search` و`fetch` و`related` و`connect` و`resolve`) أو `?lang=ar` في نقاط نهاية `/api/v1/*` للحصول على عناوين وملخصات وروابط ومواضيع ونصوص عربية؛ يدعم البحث جميع العناوين العربية الـ 521,111 (مع أو دون أل التعريف «الـ»)، كما تعمل جميع خيارات الاسترجاع المتقدم في `fetch` (`ids` حتى 10 مقالات، `section`، `max_tokens`، `query` للفقرات المطابقة، و`citations: false`) باللغة العربية وبجميع اللغات الـ 31.

## الاتصال بالخادم

**Claude Code**
```bash
claude mcp add --transport http edgepedia https://www.edgepedia.org/mcp
```

**Cursor** (`~/.cursor/mcp.json`)
```json
{ "mcpServers": { "edgepedia": { "url": "https://www.edgepedia.org/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)
```json
{ "servers": { "edgepedia": { "type": "http", "url": "https://www.edgepedia.org/mcp" } } }
```

**Google Antigravity**
```bash
agy plugin install https://github.com/EdgePlat/edgepedia-mcp
```

**Gemini CLI**
```bash
gemini extensions install https://github.com/EdgePlat/edgepedia-mcp
```

**أي عميل MCP آخر:** أضف `https://www.edgepedia.org/mcp` كخادم Streamable HTTP.

## الأدوات المتاحة

| الأداة | المدخلات | الناتج |
|---|---|---|
| `search` | `query`: اسم الموضوع أو المصطلح (بالعربية أو الإنجليزية)؛ `lang` (اختياري، مثل `"ar"`) | قائمة المقالات المطابقة مع المعرّف والعنوان والرابط والملخص بالعربية عند تمرير `lang: "ar"`، مع فهرسة شاملة لجميع العناوين العربية الـ 521,111 ودعم «الـ» التعريف. |
| `fetch` | `id` (أو `ids` حتى 10 معرّفات)؛ `lang` و`section` و`max_tokens` و`query` و`citations` (جميعها اختيارية) | المقال بصيغة Markdown مع المصادر والتاريخ والترخيص؛ تعمل جميع خيارات التقطيع (قسم واحد، ميزانية الرموز، الفقرات المطابقة، الجلب الدفعي، وتقليص الاستشهادات) وقوائم المواضيع باللغة العربية وبجميع اللغات الـ 31. |
| `related` | `id`: معرّف المقال؛ `lang` (اختياري، مثل `"ar"`) | المقالات المرتبطة بالموضوع نفسه والمواضيع والجغرافيا المجاورة بعناوين وروابط ومواضيع عربية عند تمرير `lang: "ar"`. |
| `connect` | `from` و`to`: معرّفا مقالين؛ `lang` (اختياري، مثل `"ar"`) | أقصر سلسلة من الروابط الداخلية بين المقالين (حتى 6 خطوات) مع عناوين وروابط عربية عند تمرير `lang: "ar"`. |
| `resolve` | `name` و`context` (اختياري) و`lang` (اختياري، مثل `"ar"`) | تحديد المقال المقصود بالاسم (بالعربية أو الإنجليزية) عند وجود تعدد في المعاني مع درجة الثقة والبدائل المعرّبة. |

## واجهة برمجة التطبيقات بدون MCP

- **واجهة JSON API المفتوحة:** [www.edgepedia.org/ar/developers](https://www.edgepedia.org/ar/developers) ([مواصفة OpenAPI](https://www.edgepedia.org/openapi.json)).
- **ملف مهارة الوكيل الذكي:** [`skills/edgepedia/SKILL.md`](skills/edgepedia/SKILL.md).
- **أمثلة جاهزة (`curl` وPython وJavaScript وGoogle ADK):** في مجلد [`examples/`](examples).

## الحدود والترخيص

- **حد الاستخدام:** 600 طلب في الدقيقة و100,000 طلب يوميًا لكل عنوان IP (مجانًا ودون مفتاح).
- **ترخيص المقالات:** [رخصة مجتمع Edgepedia 1.0](https://www.edgepedia.org/ar/edgepedia/license) — مجاني للاستخدام مع ذكر المصدر، بما في ذلك الاستخدام التجاري، وتدريب نماذج الذكاء الاصطناعي متاح للجميع. أما للاستخدامات الأخرى، فتحتاج المؤسسات التي تتجاوز إيراداتها 100 مليون دولار أمريكي أو التي يتجاوز عدد مستخدميها 100 مليون مستخدم نشط شهريًا إلى ترخيص منفصل. يجب عرض سطر `credit` الخاص بكل مقال مع رابطه في أي موضع يُعرض فيه نص المقال.
- **ملفات هذا المستودع:** مرخّصة تحت [رخصة MIT](LICENSE).

## روابط إضافية

- اقرأ إيدجبيديا بالعربية: [www.edgepedia.org/ar/](https://www.edgepedia.org/ar/)
- عن إيدجبيديا: [www.edgepedia.org/ar/edgepedia/about](https://www.edgepedia.org/ar/edgepedia/about)
- سجل التحديثات: [www.edgepedia.org/ar/edgepedia/updates](https://www.edgepedia.org/ar/edgepedia/updates)
- سياسة الخصوصية: [www.edgepedia.org/ar/edgepedia/privacy](https://www.edgepedia.org/ar/edgepedia/privacy)
- النسخة الإنجليزية: [README.md](README.md) · النسخة الصينية المبسّطة: [README.zh-CN.md](README.zh-CN.md) · النسخة الهندية: [README.hi.md](README.hi.md)
