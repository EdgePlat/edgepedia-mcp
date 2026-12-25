<p align="center"><img src="assets/logo.svg" width="96" alt="Edgepedia"></p>

<p align="center"><a href="README.md">English</a> · <a href="README.ar.md">العربية</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>हिन्दी</strong> · <a href="README.es.md">Español</a></p>

# Edgepedia MCP सर्वर — हिंदी में निःशुल्क और खुला विश्वकोश

[हिंदी Edgepedia](https://www.edgepedia.org/hi/), [Edgepedia शब्दकोश](https://dictionary.edgepedia.org/) और [Edgepedia Science (मानव जीन)](https://science.edgepedia.org/genes) का आधिकारिक MCP (Model Context Protocol) सर्वर। EdgePlat ([Biostate AI](https://www.biostate.ai/)) के ये निःशुल्क ज्ञान-संसाधन **हिंदी में 521,000 से अधिक स्रोत-सहित विश्वकोश लेख** (अंग्रेज़ी, सरलीकृत चीनी, अरबी और स्पेनिश के साथ, और 31 भाषाओं में 2.0 मिलियन से अधिक अनुवाद), **19,302 मानव प्रोटीन-कोडिंग जीन पृष्ठ** (प्रति जीन 12 तक डाउनलोड योग्य डेटा फ़ाइलें) और 20 द्विभाषी भाषा-जोड़ियों में **645,000+ एकभाषी तथा 2,580,000+ द्विभाषी शब्दकोश प्रविष्टियाँ** उपलब्ध कराते हैं। यह सर्वर AI सहायकों को Edgepedia में खोजने, पूरे लेख पढ़ने, मानव जीन डेटा और फ़ाइलें जाँचने और शब्दों, मुहावरों, पर्यायवाची, विलोम व द्विभाषी अर्थ जानने देता है।

**सर्वर का पता:** `https://www.edgepedia.org/mcp` (Streamable HTTP)। पूरी तरह निःशुल्क, बिना API कुंजी, बिना खाता बनाए, केवल पढ़ने के लिए।

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23121635.svg)](https://doi.org/10.5281/zenodo.23121635)

[आधिकारिक MCP रजिस्ट्री](https://registry.modelcontextprotocol.io/v0/servers?search=ai.edgechat/edgepedia) में `ai.edgechat/edgepedia` नाम से और [Gemini CLI एक्सटेंशन गैलरी](https://geminicli.com/extensions) में सूचीबद्ध।

## हिंदी में Edgepedia देखें

- **हिंदी मुखपृष्ठ:** [www.edgepedia.org/hi/](https://www.edgepedia.org/hi/)
- **सात ज्ञान-विभाग (हिंदी में 521,111 लेख, पाठ के भीतर 2.5 मिलियन से अधिक लिंक):**
  - [भौतिक जगत और गणित](https://www.edgepedia.org/hi/edgepedia/topic/physical)
  - [जीवन और स्वास्थ्य](https://www.edgepedia.org/hi/edgepedia/topic/life)
  - [स्थान और भूगोल](https://www.edgepedia.org/hi/edgepedia/topic/places)
  - [प्रौद्योगिकी और निर्मित जगत](https://www.edgepedia.org/hi/edgepedia/topic/technology)
  - [समाज और इतिहास](https://www.edgepedia.org/hi/edgepedia/topic/society)
  - [कला और संस्कृति](https://www.edgepedia.org/hi/edgepedia/topic/culture)
  - [खेलकूद, खेल और मनोरंजन](https://www.edgepedia.org/hi/edgepedia/topic/play)
- **Edgepedia शब्दकोश (बहुभाषी और द्विभाषी):** [dictionary.edgepedia.org](https://dictionary.edgepedia.org/)
- **Edgepedia Science (मानव जीन):** [science.edgepedia.org/genes](https://science.edgepedia.org/genes) ([स्रोत, लाइसेंस और श्रेय जानकारी](https://science.edgepedia.org/credits))
- **Edgepedia पुस्तकें (हिंदी में, पढ़ने के लिए निःशुल्क):** [www.edgepedia.org/hi/books](https://www.edgepedia.org/hi/books)
- **दृश्य पुनर्कथन (सहयोगी मंच):** [retellings.ai](https://retellings.ai/)
- **डेवलपर दस्तावेज़ और खुला API (हिंदी में):** [www.edgepedia.org/hi/developers](https://www.edgepedia.org/hi/developers)

## Edgepedia शब्दकोश v1.0.0 और Edgepedia Science मानव जीन v1.0.0 (MCP 1.3.0)

- **Edgepedia शब्दकोश v1.0.0 (24 दिसंबर 2026):** इसी होस्टेड MCP सर्वर और बिना कुंजी वाले JSON API (`https://www.edgepedia.org/api/v1/dictionary*`) से जुड़ गया है, जिसमें अंग्रेज़ी (`en`), सरलीकृत चीनी (`zh`), अरबी (`ar`), हिंदी (`hi`) और स्पेनिश (`es`) की 20 द्विभाषी जोड़ियों में 645,724 सक्रिय एकभाषी प्रविष्टियाँ (1,087,119 सक्रिय अर्थ) और 2,582,896 द्विभाषी प्रविष्टियाँ हैं। दो केवल-पढ़ने वाले टूल (`dictionary_define` और `dictionary_search`) तथा `edgepedia://dictionary/{pair}/{slug}` रिसोर्स टेम्पलेट `source_lang` और `target_lang` पैरामीटर के साथ पूर्ण परिभाषाएँ, सरल-भाषा मोड (`mode: "simple"`, जिसमें अश्लील और घृणास्पद अर्थ हटा दिए जाते हैं), उदाहरण, पर्यायवाची, विलोम और द्विभाषी अनुवाद देते हैं (`lang` 31 भाषाओं में विश्वकोश के लिए आरक्षित रहता है)।
- **Edgepedia Science मानव जीन v1.0.0 (24 दिसंबर 2026):** `/api/v1/genes*` और दो केवल-पढ़ने वाले MCP टूल (`science_gene_search` और `science_gene_fetch`) के ज़रिए 19,302 मानव प्रोटीन-कोडिंग जीन पृष्ठ और प्रति जीन 12 तक डेटा फ़ाइलें (GRCh38 जीनोमिक अनुक्रम, MANE और GENCODE ट्रांसक्रिप्ट/प्रोटीन, एक्सॉन, ClinVar वेरिएंट, GTEx ऊतक अभिव्यक्ति, PubMed शोधपत्र और AlphaFold DB संरचना) जोड़ता है। स्रोत, लाइसेंस और श्रेय जानकारी के लिए `https://science.edgepedia.org/credits` देखें (See https://science.edgepedia.org/credits for sources, licenses, and credits info.)।

## वर्तमान संस्करण और हिंदी कवरेज

- **Edgepedia 2.3.0 (20 दिसंबर 2026):** पूरा स्पेनिश संस्करण जोड़ा गया है, जिसमें सभी 521,111 लेख, पाठ के भीतर 32 लाख से अधिक लिंक, स्पेनिश में विषयों और भौगोलिक स्थानों की संपूर्ण वृक्ष-संरचनाएँ, स्थानीयकृत स्पेनिश यूआरएल और स्थानीयकृत पूर्वावलोकन शामिल हैं; अब सभी 521,111 लेख सरलीकृत चीनी, अरबी, हिंदी और स्पेनिश में उपलब्ध हैं और 31 भाषाओं में 20 लाख से अधिक अनुवाद संग्रहीत हैं।
- **Edgepedia 2.2.0 (13 दिसंबर 2026):** पूरा विश्वकोश अब हिंदी में उपलब्ध है: सातों विषयों के सभी 521,111 लेख, पाठ के भीतर 2.5 मिलियन से अधिक लिंक, पूरी तरह हिंदी में विषय-वृक्ष और भूगोल-वृक्ष, और हिंदी शीर्षक व सारांश। साथ ही पाठकों के अनुरोध पर लिखे गए 2,047 नए लेख जोड़े गए और 1,968 अन्य लेख अद्यतन किए गए।
- **Edgepedia 2.1.2 (7 दिसंबर 2026):** पाठकों की रिपोर्ट के आधार पर 19,982 लेख ठीक किए गए।
- **Edgepedia 2.1.0 और 2.1.1 (28 नवंबर / 4 दिसंबर 2026):** सरलीकृत चीनी और अरबी में सभी 519,064 लेख उपलब्ध हुए, सातों विषयों और भूगोल-वृक्ष के साथ, और हर भाषा में पाठ के भीतर 2.8 मिलियन से अधिक लिंक।
- पाँचों विश्वकोश MCP टूल (`search`, `fetch`, `related`, `connect`, `resolve`) में से किसी में `lang: "hi"`, या विश्वकोश के `/api/v1/*` एंडपॉइंट में `?lang=hi` भेजें, तो हिंदी शीर्षक, सारांश, लिंक, विषय और पाठ मिलते हैं; खोज सभी 521,111 हिंदी शीर्षकों को पहचानती है, और `fetch` के सभी विकल्प (`ids` से एक बार में 10 लेख तक, `section`, `max_tokens`, `query` से मिलते-जुलते अंश, और `citations: false`) हिंदी और सभी 31 भाषाओं में काम करते हैं।

अंग्रेज़ी कॉर्पस Edgepedia 2.2.0 है, जिसमें 521,111 लेख हैं; API रूट और MCP इनिशियलाइज़ेशन `corpus_version` 2.2.0 बताते हैं।

मौजूदा `corpus_version`, `corpus_updated` और `release_notes` मेटाडेटा के लिए [API रूट](https://www.edgepedia.org/api/v1) देखें; MCP इनिशियलाइज़ेशन निर्देशों में भी यही मेटाडेटा है। कॉर्पस रिलीज़ और MCP पैकेज संस्करण अलग-अलग हैं: कॉर्पस 1.9 का अर्थ MCP पैकेज संस्करण 1.9 नहीं है।

## सर्वर से जुड़ें

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Edgepedia-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=edgepedia&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.edgepedia.org%2Fmcp%22%7D) [![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=edgepedia&config=eyJ1cmwiOiJodHRwczovL3d3dy5lZGdlcGVkaWEub3JnL21jcCJ9)

**Claude Code**
```bash
claude mcp add --transport http edgepedia https://www.edgepedia.org/mcp
```

**Claude (वेब और डेस्कटॉप):** Customize → Connectors → + Add → Add custom connector → `https://www.edgepedia.org/mcp` (Team और Enterprise प्लान में Owner इसे Organization settings → Connectors में जोड़ता है)

**ChatGPT** (वेब): [ChatGPT Plugins](https://chatgpt.com/plugins) खोलें, + → Add custom MCP server चुनें, नाम में Edgepedia और Server URL में `https://www.edgepedia.org/mcp` डालें, Authentication में No authentication चुनें, फिर Create as a plugin चुनें और उसे इंस्टॉल करें। चैट में `@Edgepedia` लिखें।

**Cursor** (`~/.cursor/mcp.json`)
```json
{ "mcpServers": { "edgepedia": { "url": "https://www.edgepedia.org/mcp" } } }
```

**VS Code** (GitHub Copilot: `~/.copilot/mcp-config.json`, या वर्कस्पेस के रूट में `.mcp.json`)
```json
{ "mcpServers": { "edgepedia": { "type": "http", "url": "https://www.edgepedia.org/mcp", "tools": ["*"] } } }
```

**Google Antigravity** (ऐप, CLI या IDE एक्सटेंशन)
```bash
agy plugin install https://github.com/EdgePlat/edgepedia-mcp
```
या इसे `~/.gemini/config/mcp_config.json` (या `<workspace>/.agents/mcp_config.json`) में जोड़ें:
```json
{ "mcpServers": { "edgepedia": { "url": "https://www.edgepedia.org/mcp" } } }
```

**Gemini CLI** ([Gemini CLI एक्सटेंशन गैलरी](https://geminicli.com/extensions) में सूचीबद्ध)
```bash
gemini extensions install https://github.com/EdgePlat/edgepedia-mcp
```

**Google ADK** (Python, देखें [`examples/google_adk.py`](examples/google_adk.py))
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

**कोई भी अन्य MCP क्लाइंट:** `https://www.edgepedia.org/mcp` को Streamable HTTP सर्वर के रूप में जोड़ें।

## उपलब्ध टूल

| टूल | इनपुट | आउटपुट |
|---|---|---|
| `search` | `query`: विषय या शब्द का नाम (हिंदी या अंग्रेज़ी में), प्रश्न नहीं; `lang` (वैकल्पिक, जैसे `"hi"`) | मिलते-जुलते लेखों की सूची: ID, शीर्षक, लिंक और सारांश (सारांश न हो तो लेख की शुरुआत), `lang: "hi"` देने पर हिंदी में; सभी 521,111 हिंदी शीर्षक खोज में शामिल हैं। वैकल्पिक नाम और वर्तनी की गलतियाँ भी चलती हैं ("Zhu Yuanzhang" से होंगवू सम्राट मिलते हैं), और किसी विषय का नाम बताने वाले शब्द ("विज्ञान कथा लेखक") वह विषय भी लौटाते हैं। |
| `fetch` | `id` (या 10 तक `ids`); `lang`, `section`, `max_tokens`, `query`, `citations` (सभी वैकल्पिक) | स्रोत, तारीख और लाइसेंस सहित Markdown में लेख; काटने के सभी विकल्प (एक खंड, टोकन सीमा, मिलते-जुलते अंश, एक साथ कई लेख, उद्धरण हटाना) और विषय-सूचियाँ हिंदी और सभी 31 भाषाओं में। जिस लेख का अनुवाद अभी नहीं हुआ, उसके लिए अंग्रेज़ी पाठ मिलता है। |
| `related` | `id`: लेख का ID; `lang` (वैकल्पिक, जैसे `"hi"`) | उसी विषय के लेख, पास के विषय और भौगोलिक पड़ोसी, `lang: "hi"` देने पर हिंदी शीर्षकों, लिंक और विषयों के साथ। |
| `connect` | `from` और `to`: दो लेखों के ID; `lang` (वैकल्पिक, जैसे `"hi"`) | दोनों लेखों के बीच पाठ के भीतर के लिंक की सबसे छोटी कड़ी (6 कदम तक), `lang: "hi"` देने पर हिंदी शीर्षकों और लिंक के साथ। |
| `resolve` | `name`, `context` (वैकल्पिक), `lang` (वैकल्पिक, जैसे `"hi"`) | कई अर्थ वाले नाम (हिंदी या अंग्रेज़ी में) से इच्छित लेख, विश्वास-स्तर और हिंदी में वैकल्पिक उम्मीदवारों के साथ। |
| `dictionary_define` | `term`, `source_lang` (वैकल्पिक), `target_lang` (वैकल्पिक), `mode` (`"full"` या `"simple"`), `include_source` (वैकल्पिक) | **शब्दों और अनुवाद के लिए पहले कॉल करें:** शब्दों, वाक्यांशों, मुहावरों, बोलचाल के शब्दों, पर्यायवाची/विलोम, सरल परिभाषा (`mode: "simple"`) या अंग्रेज़ी, सरलीकृत चीनी, अरबी, हिंदी और स्पेनिश के बीच द्विभाषी अनुवाद के लिए। `source_lang` न देने पर हिंदी, सरलीकृत चीनी और अरबी लिपियाँ अपने-आप पहचानता है, पारंपरिक से सरलीकृत चीनी, अरबी स्वर-चिह्न, उपनाम और Hinglish/Pinyin/Arabizi को एक कॉल में सुलझाता है और `credit` पंक्ति सहित मानक `https://dictionary.edgepedia.org/...` लिंक लौटाता है। |
| `dictionary_search` | `query`, `source_lang` (वैकल्पिक), `target_lang` (वैकल्पिक), `limit` (1–20, डिफ़ॉल्ट 10) | सटीक वर्तनी न पता होने पर उपसर्ग, उपनाम और रोमन लिप्यंतरण से शब्द-शीर्षक खोजने के लिए स्वतःपूर्णता। |
| `science_gene_search` | `query`, `fields` (वैकल्पिक), `include_text` (वैकल्पिक) | प्रतीक (`BRCA1`), उपनाम (`MEK1`), डेटाबेस ID (`HGNC`, `Ensembl`, `NCBI Gene`, `UniProt`) या नाम के शब्दों से 19,302 मानव प्रोटीन-कोडिंग जीनों में से कोई भी खोजें। स्रोत-सहित मुख्य तथ्य, `https://science.edgepedia.org/genes/...` लिंक, उपलब्ध डेटा फ़ाइलें और रिलीज़/श्रेय मेटाडेटा लौटाता है। |
| `science_gene_fetch` | `gene`, `file`, `match` (वैकल्पिक), `columns` (वैकल्पिक), `transcript` (वैकल्पिक), `rows`, `row_offset`, `limit`, `offset` | किसी जीन की डेटा फ़ाइल (`record.json`, `genomic.fa.gz`, `mane.cdna.fa`, `mane.cds.fa`, `mane.protein.fa`, `transcripts.fa.gz`, `proteins.fa.gz`, `exons.tsv`, `clinvar.tsv.gz`, `expression.tsv`, `papers.tsv`, `structure.pdb.gz`) को पंक्तियों या वर्णों के हिसाब से पेज करके पढ़ें, SHA-256 और श्रेय मेटाडेटा सहित। |

सभी नौ टूल केवल पढ़ने (read-only) वाले के रूप में चिह्नित हैं (`{pair}` और `{slug}` स्वतःपूर्णता वाले `edgepedia://dictionary/{pair}/{slug}` रिसोर्स टेम्पलेट सहित)। ऐसे पूछकर देखें:

- *माउंट फ़ूजी में आख़िरी बार विस्फोट कब हुआ था? Edgepedia का उपयोग करें।*
- *Edgepedia शब्दकोश से सरलीकृत चीनी मुहावरे "怀璧其罪" का हिंदी अर्थ बताइए।*
- *Edgepedia शब्दकोश में "ephemeral" की सरल परिभाषा और पर्यायवाची दीजिए।*
- *Edgepedia Science में मानव जीन BRCA1 खोजें और उसके सर्वाधिक अभिव्यक्ति वाले ऊतक दिखाएँ।*
- *प्लूटो पर Mwindo Fossae क्या है? Edgepedia का उपयोग करें।*
- *झू युआनझांग कौन थे? Edgepedia का उपयोग करें।*
- *मैरी क्यूरी का माउंट फ़ूजी से क्या संबंध है? Edgepedia का उपयोग करें।*
- *Edgepedia के मैरी क्यूरी लेख की credit पंक्ति दीजिए।*

## संदर्भ कार्ड

[संदर्भ-कार्ड बिल्डर](https://www.edgepedia.org/hi/developers#reference-cards) से कोई लेख खोजें, स्वचालित, हल्का या गहरा रूप चुनें, और उसका एम्बेड कोड कॉपी करें। हर कार्ड में शीर्षक, पूरा प्रकाशित सारांश, Edgepedia का श्रेय और पूरे लेख का लिंक होता है। वैकल्पिक आकार-स्क्रिप्ट iframe की ऊँचाई समायोजित करती है; उसके बिना भी कार्ड पढ़ने योग्य और स्क्रॉल करने योग्य रहता है।

स्वतंत्र [HTML उदाहरण](examples/reference-card.html) में [कैंटर का विकर्ण तर्क](https://www.edgepedia.org/embed/ep9kcz7eym?theme=auto) एम्बेड है, जिसका मानक लेख ID `ep9kcz7eym` है:

```html
<iframe data-edgepedia-card src="https://www.edgepedia.org/embed/ep9kcz7eym?theme=auto"
  title="Edgepedia: Cantor&#39;s diagonal argument" loading="lazy" referrerpolicy="no-referrer"
  sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox"
  style="width:100%;height:360px;border:0"></iframe>
<script async src="https://www.edgepedia.org/assets/edgepedia-embed.js" referrerpolicy="no-referrer"></script>
```

## MCP के बिना API

- **खुला JSON API:** [www.edgepedia.org/hi/developers](https://www.edgepedia.org/hi/developers) ([OpenAPI विनिर्देश](https://www.edgepedia.org/openapi.json))। हर लेख अपने पते पर Markdown में भी उपलब्ध है, जैसे [www.edgepedia.org/koala.md](https://www.edgepedia.org/koala.md)।
- **AI एजेंट के लिए स्किल फ़ाइल:** [`skills/edgepedia/SKILL.md`](skills/edgepedia/SKILL.md)।
- **तैयार उदाहरण (`curl`, Python, JavaScript, Google ADK):** [`examples/`](examples) फ़ोल्डर में।

## ओपन कॉर्पस और लोकल-LLM हार्नेस

- **डाउनलोड करने योग्य अंग्रेज़ी कॉर्पस (Edgepedia 2.2.0, चार आकार — 50,000, 100,000, 200,000, या सभी 521,111 लेख, gzipped JSONL और Parquet फ़ॉर्मैट में):** [Hugging Face (`EdgePlat/edgepedia`)](https://huggingface.co/datasets/EdgePlat/edgepedia) · [www.edgepedia.org/downloads](https://www.edgepedia.org/downloads)
- **लोकल-LLM हार्नेस:** [github.com/EdgePlat/edgepedia-harness](https://github.com/EdgePlat/edgepedia-harness) — केवल Python 3.9+ मानक लाइब्रेरी पर आधारित हार्नेस, जो लोकल और होस्टेड मॉडल (llama.cpp, Ollama, LM Studio, vLLM, MLX और OpenRouter) को ऑनलाइन या ऑफ़लाइन Edgepedia से जोड़ता है।

## सीमाएँ और लाइसेंस

- **उपयोग सीमा:** हर IP पते के लिए प्रति मिनट 600 अनुरोध और प्रति दिन 100,000 अनुरोध (निःशुल्क, बिना कुंजी)। कृपया नतीजे कैश करें।
- **लेखों और शब्दकोश का लाइसेंस:** लेख [Edgepedia कम्युनिटी लाइसेंस 1.1](https://www.edgepedia.org/hi/edgepedia/license) के अंतर्गत और शब्दकोश प्रविष्टियाँ [Edgepedia कम्युनिटी लाइसेंस 1.1 (शब्दकोश प्रविष्टियाँ)](https://dictionary.edgepedia.org/license) के अंतर्गत उपलब्ध हैं: स्रोत का उल्लेख करके निःशुल्क उपयोग, व्यावसायिक उपयोग सहित, और AI मॉडलों का प्रशिक्षण सबके लिए खुला है। अन्य उपयोगों के लिए, 100 मिलियन अमेरिकी डॉलर से अधिक राजस्व या 100 मिलियन से अधिक मासिक सक्रिय उपयोगकर्ताओं वाले संगठनों को अलग लाइसेंस लेना होगा। जहाँ भी किसी लेख या शब्दकोश प्रविष्टि का पाठ दिखाया जाए, वहाँ उसकी `credit` पंक्ति लिंक के साथ दिखानी होगी।
- **मानव जीन डेटा का लाइसेंस:** Edgepedia Science के मानव जीन पृष्ठ और डेटा फ़ाइलें Edgepedia कम्युनिटी लाइसेंस 1.1 के अंतर्गत **नहीं** आते। वे मूल सार्वजनिक जैवसूचना-विज्ञान डेटाबेस को उनके संबंधित लाइसेंस और श्रेय के साथ एकत्र करते हैं: [science.edgepedia.org/credits](https://science.edgepedia.org/credits) देखें (See https://science.edgepedia.org/credits for sources, licenses, and credits info.)।
- **इस रिपॉज़िटरी की फ़ाइलें:** [MIT लाइसेंस](LICENSE) के अंतर्गत।

## और लिंक

- हिंदी में Edgepedia पढ़ें: [www.edgepedia.org/hi/](https://www.edgepedia.org/hi/)
- Edgepedia शब्दकोश: [dictionary.edgepedia.org](https://dictionary.edgepedia.org/) (645,000+ एकभाषी प्रविष्टियाँ, 20 द्विभाषी भाषा-जोड़ियाँ)
- Edgepedia Science (मानव जीन): [science.edgepedia.org/genes](https://science.edgepedia.org/genes) (19,302 मानव प्रोटीन-कोडिंग जीन; [स्रोत, लाइसेंस और श्रेय जानकारी](https://science.edgepedia.org/credits))
- अंग्रेज़ी ओपन कॉर्पस डाउनलोड करें: [Hugging Face (`EdgePlat/edgepedia`)](https://huggingface.co/datasets/EdgePlat/edgepedia) · [www.edgepedia.org/downloads](https://www.edgepedia.org/downloads)
- लोकल-LLM हार्नेस: [github.com/EdgePlat/edgepedia-harness](https://github.com/EdgePlat/edgepedia-harness)
- Edgepedia के बारे में: [www.edgepedia.org/hi/edgepedia/about](https://www.edgepedia.org/hi/edgepedia/about)
- अपडेट: [www.edgepedia.org/hi/edgepedia/updates](https://www.edgepedia.org/hi/edgepedia/updates)
- ऑफ़लाइन Edgepedia, EdgeChat में: [www.edgechat.ai/download](https://www.edgechat.ai/download)
- कुछ गड़बड़ है? [रिपोर्ट करें](https://www.edgechat.ai/bugreport), या यहाँ issue खोलें।
- गोपनीयता नीति: [www.edgepedia.org/hi/edgepedia/privacy](https://www.edgepedia.org/hi/edgepedia/privacy)
- अंग्रेज़ी संस्करण: [README.md](README.md) · अरबी संस्करण: [README.ar.md](README.ar.md) · सरलीकृत चीनी संस्करण: [README.zh-CN.md](README.zh-CN.md) · स्पेनिश संस्करण: [README.es.md](README.es.md)
