<p align="center"><img src="assets/logo.svg" width="96" alt="Edgepedia"></p>

<p align="center"><a href="README.md">English</a> · <strong>العربية</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.es.md">Español</a></p>

# خادم Edgepedia MCP — موسوعة مجانية مفتوحة باللغة العربية

الخادم الرسمي لبروتوكول السياق النموذجي (MCP) لموسوعة [إيدجبيديا بالعربية (Edgepedia)](https://www.edgepedia.org/ar/) و[قاموس Edgepedia](https://dictionary.edgepedia.org/) و[Edgepedia Science (الجينات البشرية)](https://science.edgepedia.org/genes)، وهي موارد معرفية مجانية من EdgePlat ([Biostate AI](https://www.biostate.ai/)): أكثر من **521,000 مقال موسوعي بالعربية** (إلى جانب الإنجليزية والصينية المبسّطة والهندية والإسبانية وأكثر من 2.0 مليون ترجمة عبر 31 لغة)، و**19,302 صفحة لجينات بشرية مُرمِّزة للبروتين** مع ما يصل إلى 12 ملف بيانات لكل جين، وأكثر من **645,000 مدخل أحادي اللغة و2,580,000 مدخل ثنائي اللغة** عبر 20 زوجًا لغويًا موجّهًا. يتيح الخادم للمساعدات الذكية البحث في إيدجبيديا وقراءة المقالات الكاملة بالمصادر، وفحص سجلات وملفات الجينات البشرية، والبحث عن تعريفات الكلمات والتعابير الاصطلاحية والمترادفات والأضداد والترجمات الثنائية.

**عنوان الخادم:** `https://www.edgepedia.org/mcp` (Streamable HTTP). مجاني بالكامل، دون مفتاح API، ودون تسجيل حساب، للقراءة فقط.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23121635.svg)](https://doi.org/10.5281/zenodo.23121635)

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
- **قاموس Edgepedia (أحادي وثنائي اللغة):** [dictionary.edgepedia.org](https://dictionary.edgepedia.org/)
- **Edgepedia Science (الجينات البشرية):** [science.edgepedia.org/genes](https://science.edgepedia.org/genes) ([المصادر والتراخيص والإسناد](https://science.edgepedia.org/credits))
- **كتب Edgepedia (بالعربية، مجانية للقراءة):** [www.edgepedia.org/ar/books](https://www.edgepedia.org/ar/books)
- **إعادة السرد البصري (المنصة الشقيقة):** [retellings.ai](https://retellings.ai/)
- **بوابة المطورين وواجهة API بالعربية:** [www.edgepedia.org/ar/developers](https://www.edgepedia.org/ar/developers)

## قاموس Edgepedia الإصدار v1.0.0 وEdgepedia Science للجينات البشرية v1.0.0 (MCP 1.3.0)

- **قاموس Edgepedia الإصدار v1.0.0 (24 ديسمبر 2026):** ينضم إلى خادم MCP نفسه وواجهة JSON API نفسها دون مفتاح (`https://www.edgepedia.org/api/v1/dictionary*`) بـ 645,724 مدخلًا أحادي اللغة (1,087,119 معنى فعّالًا) و2,582,896 مدخلًا ثنائي اللغة عبر 20 زوجًا لغويًا موجّهًا تشمل الإنجليزية (`en`) والصينية المبسّطة (`zh`) والعربية (`ar`) والهندية (`hi`) والإسبانية (`es`). توفّر أداتان للقراءة فقط (`dictionary_define` و`dictionary_search`) وقالب الموارد `edgepedia://dictionary/{pair}/{slug}` تعريفات كاملة وتعريفات مبسّطة (`mode: "simple"` مع استبعاد المعاني الفاحشة أو خطاب الكراهية) وأمثلة ومترادفات وأضدادًا وترجمات ثنائية عبر المعاملين `source_lang` و`target_lang` (مع إبقاء `lang` مخصّصًا لتوطين الموسوعة عبر 31 لغة).
- **Edgepedia Science للجينات البشرية v1.0.0 (24 ديسمبر 2026):** يضيف 19,302 صفحة لجينات بشرية مُرمِّزة للبروتين وما يصل إلى 12 ملف بيانات لكل جين (تسلسل GRCh38 الجينومي، ونسخ وبروتينات MANE وGENCODE، والإكسونات، ومتغيّرات ClinVar، والتعبير النسيجي GTEx، وأوراق PubMed، وبنية AlphaFold DB) عبر `/api/v1/genes*` وأداتي MCP للقراءة فقط (`science_gene_search` و`science_gene_fetch`). راجع `https://science.edgepedia.org/credits` لمعرفة المصادر والتراخيص والإسناد (See https://science.edgepedia.org/credits for sources, licenses, and credits info.).

## التغطية والإصدار الحالي

- **إيدجبيديا 2.3.0 (20 ديسمبر 2026):** يضيف النسخة الإسبانية الكاملة، التي تغطي جميع المقالات البالغ عددها 521,111 مقالة، وتتضمن أكثر من 3.2 مليون رابط داخل النص، وأشجارًا كاملة للموضوعات والجغرافيا بالإسبانية، وعناوين URL موطّنة بالإسبانية ومعاينات موطّنة؛ وأصبحت المقالات البالغ عددها 521,111 جميعها متاحة الآن بالصينية المبسطة والعربية والهندية والإسبانية مع أكثر من 2.0 مليون ترجمة مخزّنة عبر 31 لغة.
- **إيدجبيديا 2.2.0 (13 ديسمبر 2026):** أضافت الموسوعة كاملة باللغة الهندية، و2,047 مقالة جديدة طلبها القراء، وتحديثات لـ 1,968 مقالة أخرى.
- **إيدجبيديا 2.1.2 (7 ديسمبر 2026):** شملت إصلاحات لـ 19,982 مقالًا استنادًا إلى تقارير القراء.
- **إيدجبيديا 2.1.1 (4 ديسمبر 2026):** توسّعت التغطية العربية لتشمل جميع المقالات الـ 519,064 عبر جميع المواضيع السبعة، مع شجرة مواضيع وجغرافيا مترجمة بالكامل وملخصات عربية وأكثر من 2.8 مليون رابط داخلي بين المقالات العربية.
- مرّر المعامل `lang: "ar"` في أي من أدوات MCP الموسوعية الخمس (`search` و`fetch` و`related` و`connect` و`resolve`) أو `?lang=ar` في نقاط نهاية الموسوعة `/api/v1/*` للحصول على عناوين وملخصات وروابط ومواضيع ونصوص عربية؛ يدعم البحث جميع العناوين العربية الـ 521,111 (مع أو دون أل التعريف «الـ»)، كما تعمل جميع خيارات الاسترجاع المتقدم في `fetch` (`ids` حتى 10 مقالات، `section`، `max_tokens`، `query` للفقرات المطابقة، و`citations: false`) باللغة العربية وبجميع اللغات الـ 31.

المحتوى الإنجليزي هو إيدجبيديا 2.2.0 ويضم 521,111 مقالًا؛ ويُبلغ جذر API وتهيئة MCP عن `corpus_version` 2.2.0.

راجع [جذر API](https://www.edgepedia.org/api/v1) لمعرفة بيانات `corpus_version` و`corpus_updated` و`release_notes` الحالية، وتتضمن تعليمات تهيئة MCP البيانات نفسها. إصدارات المحتوى مستقلة عن إصدارات حزمة MCP: إصدار المحتوى 1.9 لا يعني إصدار حزمة MCP 1.9.

## الاتصال بالخادم

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Edgepedia-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=edgepedia&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.edgepedia.org%2Fmcp%22%7D) [![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=edgepedia&config=eyJ1cmwiOiJodHRwczovL3d3dy5lZGdlcGVkaWEub3JnL21jcCJ9)

**Claude Code**
```bash
claude mcp add --transport http edgepedia https://www.edgepedia.org/mcp
```

**Claude (الويب وتطبيق سطح المكتب):** افتح Customize ثم Connectors ثم + Add ثم Add custom connector، وأدخل `https://www.edgepedia.org/mcp` (في خطط Team وEnterprise يضيفه المالك من Organization settings ثم Connectors).

**ChatGPT** (الويب): افتح [ChatGPT Plugins](https://chatgpt.com/plugins)، واختر + ثم Add custom MCP server، وأدخل الاسم Edgepedia، وأدخل في Server URL العنوان `https://www.edgepedia.org/mcp`، واختر في Authentication الخيار No authentication، ثم اختر Create as a plugin وثبّته. في المحادثة اكتب `@Edgepedia`.

**Cursor** (`~/.cursor/mcp.json`)
```json
{ "mcpServers": { "edgepedia": { "url": "https://www.edgepedia.org/mcp" } } }
```

**VS Code** (GitHub Copilot: `~/.copilot/mcp-config.json`، أو `.mcp.json` في جذر مساحة العمل)
```json
{ "mcpServers": { "edgepedia": { "type": "http", "url": "https://www.edgepedia.org/mcp", "tools": ["*"] } } }
```

**Google Antigravity** (التطبيق أو CLI أو إضافات IDE)
```bash
agy plugin install https://github.com/EdgePlat/edgepedia-mcp
```
أو أضف ما يلي إلى `~/.gemini/config/mcp_config.json` (أو `<workspace>/.agents/mcp_config.json`):
```json
{ "mcpServers": { "edgepedia": { "url": "https://www.edgepedia.org/mcp" } } }
```

**Gemini CLI** (مدرج في [معرض إضافات Gemini CLI](https://geminicli.com/extensions))
```bash
gemini extensions install https://github.com/EdgePlat/edgepedia-mcp
```

**Google ADK** (Python، راجع [`examples/google_adk.py`](examples/google_adk.py))
```python
from google.adk.agents import LlmAgent
from google.adk.tools.mcp_tool import McpToolset, StreamableHTTPConnectionParams

agent = LlmAgent(
    model="gemini-flash-latest",
    name="edgepedia_assistant",
    tools=[
        McpToolset(
            connection_params=StreamableHTTPConnectionParams(
                url="https://www.edgepedia.org/mcp"
            )
        )
    ],
)
```

**أي عميل MCP آخر:** أضف `https://www.edgepedia.org/mcp` كخادم Streamable HTTP.

## الأدوات المتاحة

| الأداة | المدخلات | الناتج |
|---|---|---|
| `search` | `query`: اسم الموضوع أو المصطلح (بالعربية أو الإنجليزية أو بأي كتابة أصلية)، وليس سؤالًا؛ `lang` (اختياري، مثل `"ar"`) | قائمة المقالات المطابقة مع المعرّف والعنوان والرابط والملخص (أو مطلع المقال عند غياب الملخص) بالعربية عند تمرير `lang: "ar"`، مع فهرسة شاملة لجميع العناوين العربية الـ 521,111 ودعم «الـ» التعريف؛ وتعمل الأسماء البديلة والأخطاء الإملائية (يجد "Zhu Yuanzhang" الإمبراطور هونغوو)، والكلمات التي تسمّي موضوعًا (مثل "كتّاب الخيال العلمي") تُرجع ذلك الموضوع أيضًا. |
| `fetch` | `id` (أو `ids` حتى 10 معرّفات)؛ `lang` و`section` و`max_tokens` و`query` و`citations` (جميعها اختيارية) | المقال بصيغة Markdown مع المصادر والتاريخ والترخيص؛ تعمل جميع خيارات التقطيع (قسم واحد، ميزانية الرموز، الفقرات المطابقة، الجلب الدفعي، وتقليص الاستشهادات) وقوائم المواضيع باللغة العربية وبجميع اللغات الـ 31. وإذا لم تتوفر الترجمة بعد يُعاد النص الإنجليزي. |
| `related` | `id`: معرّف المقال؛ `lang` (اختياري، مثل `"ar"`) | المقالات المرتبطة بالموضوع نفسه والمواضيع والجغرافيا المجاورة بعناوين وروابط ومواضيع عربية عند تمرير `lang: "ar"`. |
| `connect` | `from` و`to`: معرّفا مقالين؛ `lang` (اختياري، مثل `"ar"`) | أقصر سلسلة من الروابط الداخلية بين المقالين (حتى 6 خطوات) مع عناوين وروابط عربية عند تمرير `lang: "ar"`. |
| `resolve` | `name` و`context` (اختياري) و`lang` (اختياري، مثل `"ar"`) | تحديد المقال المقصود بالاسم (بالعربية أو الإنجليزية) عند وجود تعدد في المعاني مع درجة الثقة والبدائل المعرّبة. |
| `dictionary_define` | `term` و`source_lang` (اختياري) و`target_lang` (اختياري) و`mode` (`"full"` أو `"simple"`) و`include_source` (اختياري) | **استدعِها أولًا** للبحث عن تعريفات الكلمات والعبارات والتعابير الاصطلاحية واللغة الدارجة والمترادفات والأضداد والتعريفات المبسّطة (`mode: "simple"`) أو الترجمات الثنائية بين الإنجليزية والصينية المبسّطة والعربية والهندية والإسبانية. تكتشف تلقائيًا الخط العربي والصيني المبسّط والهندي عند حذف `source_lang`، وتعالج التشكيل العربي وتحويل الصينية التقليدية إلى مبسّطة والكتابة اللاتينية (Pinyin وHinglish وArabizi) في طلب واحد، وتعيد روابط قياسية على `https://dictionary.edgepedia.org/...` مع سطر الإسناد `credit`. |
| `dictionary_search` | `query` و`source_lang` (اختياري) و`target_lang` (اختياري) و`limit` (1 إلى 20، الافتراضي 10) | إكمال تلقائي بالبادئة والأسماء البديلة والكتابة اللاتينية لاكتشاف المداخل عندما لا تعرف التهجئة الدقيقة بعد. |
| `science_gene_search` | `query` و`fields` (اختياري) و`include_text` (اختياري) | البحث عن أي من 19,302 جين بشري مُرمِّز للبروتين بالرمز (`BRCA1`) أو الاسم البديل (`MEK1`) أو معرّف قاعدة البيانات (`HGNC` و`Ensembl` و`NCBI Gene` و`UniProt`) أو كلمات الاسم. تعيد حقائق موثّقة ورابط الصفحة على `https://science.edgepedia.org/genes/...` وقائمة ملفات البيانات المتاحة وبيانات الإصدار والإسناد. |
| `science_gene_fetch` | `gene` و`file` و`match` (اختياري) و`columns` (اختياري) و`transcript` (اختياري) و`rows` و`row_offset` و`limit` و`offset` | قراءة أحد ملفات بيانات الجين (`record.json` و`genomic.fa.gz` و`mane.cdna.fa` و`mane.cds.fa` و`mane.protein.fa` و`transcripts.fa.gz` و`proteins.fa.gz` و`exons.tsv` و`clinvar.tsv.gz` و`expression.tsv` و`papers.tsv` و`structure.pdb.gz`) مع التقسيم بالصفوف أو الأحرف وبصمة SHA-256 وبيانات الإسناد. |

جميع الأدوات التسع موسومة بأنها للقراءة فقط (إضافةً إلى قالب الموارد `edgepedia://dictionary/{pair}/{slug}` مع الإكمال التلقائي لـ `{pair}` و`{slug}`). جرّب أن تسأل:

- *متى ثار جبل فوجي آخر مرة؟ استخدم إيدجبيديا.*
- *عرّف التعبير الصيني المبسّط «怀璧其罪» بالعربية باستخدام قاموس Edgepedia.*
- *أعطني تعريفًا مبسّطًا ومترادفات لكلمة «ephemeral» من قاموس Edgepedia.*
- *ابحث عن الجين البشري BRCA1 في Edgepedia Science واعرض أعلى الأنسجة تعبيرًا عنه.*
- *ما هي Mwindo Fossae على بلوتو؟ استخدم إيدجبيديا.*
- *من هو تشو يوان تشانغ؟ استخدم إيدجبيديا.*
- *كيف ترتبط ماري كوري بجبل فوجي؟ استخدم إيدجبيديا.*
- *أعطني سطر الإسناد لمقال ماري كوري في إيدجبيديا.*

## بطاقات المراجع

استخدم [منشئ بطاقات المراجع](https://www.edgepedia.org/ar/developers#reference-cards) للعثور على مقال، واختر المظهر التلقائي أو الفاتح أو الداكن، وانسخ رمز التضمين. تعرض كل بطاقة العنوان والملخص المنشور كاملًا وإسناد إيدجبيديا ورابطًا إلى المقال الكامل. يضبط نص الحجم الاختياري ارتفاع إطار iframe؛ ومن دونه تبقى البطاقة مقروءة وقابلة للتمرير.

يضمّن [مثال HTML](examples/reference-card.html) المستقل بطاقة [حجة كانتور القطرية](https://www.edgepedia.org/embed/ep9kcz7eym?theme=auto) باستخدام معرّف المقال القياسي `ep9kcz7eym`:

```html
<iframe data-edgepedia-card src="https://www.edgepedia.org/embed/ep9kcz7eym?theme=auto"
  title="Edgepedia: Cantor&#39;s diagonal argument" loading="lazy" referrerpolicy="no-referrer"
  sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox"
  style="width:100%;height:360px;border:0"></iframe>
<script async src="https://www.edgepedia.org/assets/edgepedia-embed.js" referrerpolicy="no-referrer"></script>
```

## واجهة برمجة التطبيقات بدون MCP

- **واجهة JSON API المفتوحة:** [www.edgepedia.org/ar/developers](https://www.edgepedia.org/ar/developers) ([مواصفة OpenAPI](https://www.edgepedia.org/openapi.json)). كما يتوفر كل مقال بصيغة Markdown على عنوانه الخاص، مثل [www.edgepedia.org/koala.md](https://www.edgepedia.org/koala.md).
- **ملف مهارة الوكيل الذكي:** [`skills/edgepedia/SKILL.md`](skills/edgepedia/SKILL.md).
- **أمثلة جاهزة (`curl` وPython وJavaScript وGoogle ADK):** في مجلد [`examples/`](examples).

## مجموعة البيانات المفتوحة وأداة النماذج المحلية (Harness)

- **تنزيل مجموعة البيانات الإنجليزية (Edgepedia 2.2.0 بأربعة أحجام: 50,000 أو 100,000 أو 200,000 أو جميع المقالات الـ 521,111 بصيغتي JSONL مضغوط وParquet):** [Hugging Face (`EdgePlat/edgepedia`)](https://huggingface.co/datasets/EdgePlat/edgepedia) · [www.edgepedia.org/downloads](https://www.edgepedia.org/downloads)
- **أداة تشغيل النماذج المحلية:** [github.com/EdgePlat/edgepedia-harness](https://github.com/EdgePlat/edgepedia-harness) — أداة بلغة Python 3.9+ بالمكتبة القياسية فقط لربط النماذج المحلية والمستضافة (llama.cpp وOllama وLM Studio وvLLM وMLX وOpenRouter) بإيدجبيديا عبر الإنترنت أو دون اتصال بالإنترنت.

## الحدود والترخيص

- **حد الاستخدام:** 600 طلب في الدقيقة و100,000 طلب يوميًا لكل عنوان IP (مجانًا ودون مفتاح). يُرجى تخزين النتائج مؤقتًا.
- **ترخيص المقالات والقاموس:** تخضع المقالات لـ[رخصة مجتمع Edgepedia 1.1](https://www.edgepedia.org/ar/edgepedia/license)، وتخضع مداخل القاموس لـ[رخصة مجتمع Edgepedia 1.1 (لمداخل القاموس)](https://dictionary.edgepedia.org/license): مجاني للاستخدام مع ذكر المصدر، بما في ذلك الاستخدام التجاري، وتدريب نماذج الذكاء الاصطناعي متاح للجميع. أما للاستخدامات الأخرى، فتحتاج المؤسسات التي تتجاوز إيراداتها 100 مليون دولار أمريكي أو التي يتجاوز عدد مستخدميها 100 مليون مستخدم نشط شهريًا إلى ترخيص منفصل. يجب عرض سطر `credit` الخاص بكل مقال أو مدخل قاموس مع رابطه في أي موضع يُعرض فيه النص.
- **ترخيص بيانات الجينات البشرية:** صفحات وملفات الجينات البشرية في Edgepedia Science **لا** تخضع لرخصة مجتمع Edgepedia 1.1، إذ تجمع قواعد بيانات معلوماتية حيوية عامة وفق تراخيصها الأصلية ومتطلبات إسنادها. راجع [science.edgepedia.org/credits](https://science.edgepedia.org/credits) (See https://science.edgepedia.org/credits for sources, licenses, and credits info.).
- **ملفات هذا المستودع:** مرخّصة تحت [رخصة MIT](LICENSE).

## روابط إضافية

- اقرأ إيدجبيديا بالعربية: [www.edgepedia.org/ar/](https://www.edgepedia.org/ar/)
- قاموس Edgepedia: [dictionary.edgepedia.org](https://dictionary.edgepedia.org/) (أكثر من 645,000 مدخل أحادي اللغة و20 زوجًا ثنائي اللغة)
- Edgepedia Science (الجينات البشرية): [science.edgepedia.org/genes](https://science.edgepedia.org/genes) (19,302 جين بشري؛ [المصادر والتراخيص والإسناد](https://science.edgepedia.org/credits))
- تنزيل مجموعة البيانات الإنجليزية: [Hugging Face (`EdgePlat/edgepedia`)](https://huggingface.co/datasets/EdgePlat/edgepedia) · [www.edgepedia.org/downloads](https://www.edgepedia.org/downloads)
- أداة النماذج المحلية: [github.com/EdgePlat/edgepedia-harness](https://github.com/EdgePlat/edgepedia-harness)
- عن إيدجبيديا: [www.edgepedia.org/ar/edgepedia/about](https://www.edgepedia.org/ar/edgepedia/about)
- سجل التحديثات: [www.edgepedia.org/ar/edgepedia/updates](https://www.edgepedia.org/ar/edgepedia/updates)
- إيدجبيديا دون اتصال بالإنترنت عبر EdgeChat: [www.edgechat.ai/download](https://www.edgechat.ai/download)
- هل وجدت خللًا؟ [أبلغ عنه](https://www.edgechat.ai/bugreport)، أو افتح issue في هذا المستودع.
- سياسة الخصوصية: [www.edgepedia.org/ar/edgepedia/privacy](https://www.edgepedia.org/ar/edgepedia/privacy)
- النسخة الإنجليزية: [README.md](README.md) · النسخة الصينية المبسّطة: [README.zh-CN.md](README.zh-CN.md) · النسخة الهندية: [README.hi.md](README.hi.md) · النسخة الإسبانية: [README.es.md](README.es.md)
