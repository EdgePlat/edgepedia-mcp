<p align="center"><img src="assets/logo.svg" width="96" alt="Edgepedia"></p>

<p align="center"><a href="README.md">English</a> · <a href="README.ar.md">العربية</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>हिन्दी</strong></p>

# Edgepedia MCP सर्वर — हिंदी में निःशुल्क और खुला विश्वकोश

[हिंदी Edgepedia](https://www.edgepedia.org/hi/) का आधिकारिक MCP (Model Context Protocol) सर्वर। Edgepedia, [Biostate AI](https://www.biostate.ai/) का निःशुल्क, सुव्यवस्थित और स्रोत-सहित विश्वकोश है, जिसमें **हिंदी में 521,000 से अधिक लेख** हैं (अंग्रेज़ी, सरलीकृत चीनी और अरबी के साथ, और 31 भाषाओं में 1.6 मिलियन से अधिक अनुवाद), और यह लगातार बढ़ रहा है। यह सर्वर AI सहायकों को Edgepedia में खोजने और स्रोतों व उद्धरणों सहित पूरे लेख पढ़ने देता है।

**सर्वर का पता:** `https://www.edgepedia.org/mcp` (Streamable HTTP)। पूरी तरह निःशुल्क, बिना API कुंजी, बिना खाता बनाए, केवल पढ़ने के लिए।

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23121636.svg)](https://doi.org/10.5281/zenodo.23121636)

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
- **Edgepedia पुस्तकें (हिंदी में, पढ़ने के लिए निःशुल्क):** [www.edgepedia.org/hi/books](https://www.edgepedia.org/hi/books)
- **Edgepedia पुनर्कथन (हिंदी में):** [www.edgepedia.org/hi/retellings](https://www.edgepedia.org/hi/retellings)
- **डेवलपर दस्तावेज़ और खुला API (हिंदी में):** [www.edgepedia.org/hi/developers](https://www.edgepedia.org/hi/developers)

## वर्तमान संस्करण और हिंदी कवरेज

- **Edgepedia 2.2.0 (13 दिसंबर 2026):** पूरा विश्वकोश अब हिंदी में उपलब्ध है: सातों विषयों के सभी 521,111 लेख, पाठ के भीतर 2.5 मिलियन से अधिक लिंक, पूरी तरह हिंदी में विषय-वृक्ष और भूगोल-वृक्ष, और हिंदी शीर्षक व सारांश। साथ ही पाठकों के अनुरोध पर लिखे गए 2,047 नए लेख जोड़े गए और 1,968 अन्य लेख अद्यतन किए गए।
- पाँचों MCP टूल (`search`, `fetch`, `related`, `connect`, `resolve`) में से किसी में `lang: "hi"`, या `/api/v1/*` एंडपॉइंट में `?lang=hi` भेजें, तो हिंदी शीर्षक, सारांश, लिंक, विषय और पाठ मिलते हैं; खोज सभी 521,111 हिंदी शीर्षकों को पहचानती है, और `fetch` के सभी विकल्प (`ids` से एक बार में 10 लेख तक, `section`, `max_tokens`, `query` से मिलते-जुलते अंश, और `citations: false`) हिंदी और सभी 31 भाषाओं में काम करते हैं।

## सर्वर से जुड़ें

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

**कोई भी अन्य MCP क्लाइंट:** `https://www.edgepedia.org/mcp` को Streamable HTTP सर्वर के रूप में जोड़ें।

## उपलब्ध टूल

| टूल | इनपुट | आउटपुट |
|---|---|---|
| `search` | `query`: विषय या शब्द का नाम (हिंदी या अंग्रेज़ी में), प्रश्न नहीं; `lang` (वैकल्पिक, जैसे `"hi"`) | मिलते-जुलते लेखों की सूची: ID, शीर्षक, लिंक और सारांश, `lang: "hi"` देने पर हिंदी में; सभी 521,111 हिंदी शीर्षक खोज में शामिल हैं। |
| `fetch` | `id` (या 10 तक `ids`); `lang`, `section`, `max_tokens`, `query`, `citations` (सभी वैकल्पिक) | स्रोत, तारीख और लाइसेंस सहित Markdown में लेख; काटने के सभी विकल्प (एक खंड, टोकन सीमा, मिलते-जुलते अंश, एक साथ कई लेख, उद्धरण हटाना) और विषय-सूचियाँ हिंदी और सभी 31 भाषाओं में। |
| `related` | `id`: लेख का ID; `lang` (वैकल्पिक, जैसे `"hi"`) | उसी विषय के लेख, पास के विषय और भौगोलिक पड़ोसी, `lang: "hi"` देने पर हिंदी शीर्षकों, लिंक और विषयों के साथ। |
| `connect` | `from` और `to`: दो लेखों के ID; `lang` (वैकल्पिक, जैसे `"hi"`) | दोनों लेखों के बीच पाठ के भीतर के लिंक की सबसे छोटी कड़ी (6 कदम तक), `lang: "hi"` देने पर हिंदी शीर्षकों और लिंक के साथ। |
| `resolve` | `name`, `context` (वैकल्पिक), `lang` (वैकल्पिक, जैसे `"hi"`) | कई अर्थ वाले नाम (हिंदी या अंग्रेज़ी में) से इच्छित लेख, विश्वास-स्तर और हिंदी में वैकल्पिक उम्मीदवारों के साथ। |

## MCP के बिना API

- **खुला JSON API:** [www.edgepedia.org/hi/developers](https://www.edgepedia.org/hi/developers) ([OpenAPI विनिर्देश](https://www.edgepedia.org/openapi.json))।
- **AI एजेंट के लिए स्किल फ़ाइल:** [`skills/edgepedia/SKILL.md`](skills/edgepedia/SKILL.md)।
- **तैयार उदाहरण (`curl`, Python, JavaScript, Google ADK):** [`examples/`](examples) फ़ोल्डर में।

## सीमाएँ और लाइसेंस

- **उपयोग सीमा:** हर IP पते के लिए प्रति मिनट 600 अनुरोध और प्रति दिन 100,000 अनुरोध (निःशुल्क, बिना कुंजी)।
- **लेखों का लाइसेंस:** [Edgepedia कम्युनिटी लाइसेंस 1.0](https://www.edgepedia.org/hi/edgepedia/license) — स्रोत का उल्लेख करके निःशुल्क उपयोग, व्यावसायिक उपयोग सहित, और AI मॉडलों का प्रशिक्षण सबके लिए खुला है। अन्य उपयोगों के लिए, 100 मिलियन अमेरिकी डॉलर से अधिक राजस्व या 100 मिलियन से अधिक मासिक सक्रिय उपयोगकर्ताओं वाले संगठनों को अलग लाइसेंस लेना होगा। जहाँ भी किसी लेख का पाठ दिखाया जाए, वहाँ उस लेख की `credit` पंक्ति उसके लिंक के साथ दिखानी होगी।
- **इस रिपॉज़िटरी की फ़ाइलें:** [MIT लाइसेंस](LICENSE) के अंतर्गत।

## और लिंक

- हिंदी में Edgepedia पढ़ें: [www.edgepedia.org/hi/](https://www.edgepedia.org/hi/)
- Edgepedia के बारे में: [www.edgepedia.org/hi/edgepedia/about](https://www.edgepedia.org/hi/edgepedia/about)
- अपडेट: [www.edgepedia.org/hi/edgepedia/updates](https://www.edgepedia.org/hi/edgepedia/updates)
- गोपनीयता नीति: [www.edgepedia.org/hi/edgepedia/privacy](https://www.edgepedia.org/hi/edgepedia/privacy)
- अंग्रेज़ी संस्करण: [README.md](README.md) · अरबी संस्करण: [README.ar.md](README.ar.md) · सरलीकृत चीनी संस्करण: [README.zh-CN.md](README.zh-CN.md)
