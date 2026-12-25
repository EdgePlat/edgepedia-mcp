<p align="center"><img src="assets/logo.svg" width="96" alt="Edgepedia"></p>

<p align="center"><a href="README.md">English</a> · <a href="README.ar.md">العربية</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.hi.md">हिन्दी</a> · <strong>Español</strong></p>

# Servidor MCP de Edgepedia — Enciclopedia gratuita y abierta en español

El servidor MCP oficial de [Edgepedia en español](https://www.edgepedia.org/es/), [Edgepedia Dictionary](https://dictionary.edgepedia.org/) y [Edgepedia Science (genes humanos)](https://science.edgepedia.org/genes), recursos gratuitos de conocimiento de EdgePlat ([Biostate AI](https://www.biostate.ai/)): **más de 521.000 artículos enciclopédicos con referencias en español** (junto con los corpus completos en inglés, chino simplificado, árabe e hindi, y más de 2 millones de traducciones en 31 idiomas), **19.302 páginas de genes humanos codificantes de proteínas** con hasta 12 archivos de datos por gen, y **más de 645.000 entradas monolingües y 2.580.000 entradas bilingües** en 20 pares lingüísticos dirigidos. Permite a un asistente de IA buscar en Edgepedia, leer artículos completos con sus fuentes, inspeccionar registros y archivos de genes humanos y consultar definiciones, modismos, sinónimos, antónimos y traducciones bilingües.

**Dirección:** `https://www.edgepedia.org/mcp` (HTTP con transmisión). Sin clave, sin registro y de solo lectura.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23121635.svg)](https://doi.org/10.5281/zenodo.23121635)

Incluido en el [Registro de MCP oficial](https://registry.modelcontextprotocol.io/v0/servers?search=ai.edgechat/edgepedia) como `ai.edgechat/edgepedia` y en la [Galería de extensiones de Gemini CLI](https://geminicli.com/extensions).

## Explorar Edgepedia en español

- **Portada en español:** [www.edgepedia.org/es/](https://www.edgepedia.org/es/)
- **Siete áreas de conocimiento (521.111 artículos en español, más de 3,2 millones de enlaces dentro del texto):**
  - [Mundo físico y matemáticas](https://www.edgepedia.org/es/edgepedia/topic/physical)
  - [Vida y salud](https://www.edgepedia.org/es/edgepedia/topic/life)
  - [Lugares y geografía](https://www.edgepedia.org/es/edgepedia/topic/places)
  - [Tecnología y entorno construido](https://www.edgepedia.org/es/edgepedia/topic/technology)
  - [Sociedad e historia](https://www.edgepedia.org/es/edgepedia/topic/society)
  - [Arte y cultura](https://www.edgepedia.org/es/edgepedia/topic/culture)
  - [Deportes, juegos y ocio](https://www.edgepedia.org/es/edgepedia/topic/play)
- **Diccionario de Edgepedia (multilingüe y bilingüe):** [dictionary.edgepedia.org](https://dictionary.edgepedia.org/)
- **Edgepedia Science (genes humanos):** [science.edgepedia.org/genes](https://science.edgepedia.org/genes) ([fuentes, licencias y créditos](https://science.edgepedia.org/credits))
- **Libros de Edgepedia (en español, lectura gratuita):** [www.edgepedia.org/es/books](https://www.edgepedia.org/es/books)
- **Relatos visuales (plataforma hermana):** [retellings.ai](https://retellings.ai/)
- **Documentación para desarrolladores y API abierta (en español):** [www.edgepedia.org/es/developers](https://www.edgepedia.org/es/developers)

## Edgepedia Dictionary v1.0.0 y Edgepedia Science Genes v1.0.0 (MCP 1.3.0)

[Edgepedia Dictionary](https://dictionary.edgepedia.org/) (24 de diciembre de 2026) se incorpora a este mismo servidor MCP y API JSON sin clave (`https://www.edgepedia.org/api/v1/dictionary*`) con 645.724 entradas monolingües activas (1.087.119 acepciones) y 2.582.896 entradas bilingües en 20 pares dirigidos entre inglés (`en`), chino simplificado (`zh`), árabe (`ar`), hindi (`hi`) y español (`es`). Dos herramientas de solo lectura (`dictionary_define` y `dictionary_search`) y la plantilla de recurso `edgepedia://dictionary/{pair}/{slug}` ofrecen definiciones completas, modo sencillo (`mode: "simple"`, que omite acepciones explícitas y de discurso de odio), ejemplos de uso, sinónimos, antónimos y traducciones bilingües mediante los parámetros `source_lang` y `target_lang` (manteniendo `lang` dedicado a la localización enciclopédica en 31 idiomas).

[Edgepedia Science Genes](https://science.edgepedia.org/genes) (24 de diciembre de 2026, publicación de datos `v1.0.0`) añade 19.302 páginas de genes humanos codificantes de proteínas y hasta 12 archivos de datos por gen (secuencia genómica GRCh38, transcritos y proteínas MANE y GENCODE, exones, variantes ClinVar, expresión tisular GTEx, artículos de PubMed y estructura de AlphaFold DB) en `/api/v1/genes*` y mediante dos herramientas MCP de solo lectura (`science_gene_search` y `science_gene_fetch`). Consulte `https://science.edgepedia.org/credits` para ver fuentes, licencias y créditos (See https://science.edgepedia.org/credits for sources, licenses, and credits info.).

## Edgepedia 2.3.0

[Edgepedia 2.3.0](https://www.edgepedia.org/es/edgepedia/updates#2.3.0) (20 de diciembre de 2026) incorpora la edición completa en español, que abarca los 521.111 artículos con más de 3,2 millones de enlaces dentro del texto, árboles completos de temas y geografía en español, URL adaptadas al español y vistas previas localizadas. Los 521.111 artículos ya están disponibles en chino simplificado, árabe, hindi y español, cada idioma con más de 2,5 millones de enlaces dentro del texto, árboles completos de temas y geografía, URL localizadas y títulos y resúmenes localizados; hay más de 2 millones de traducciones almacenadas en 31 idiomas. Pase `lang: "es"` a cualquier herramienta MCP enciclopédica (`search`, `fetch`, `related`, `connect` o `resolve`), o `?lang=es` en las rutas enciclopédicas `/api/v1/*`, para obtener títulos, resúmenes, temas y textos localizados; la búsqueda indexa los 521.111 títulos en chino simplificado, árabe, hindi y español junto con los nombres en inglés y los alternativos.

[Edgepedia 2.2.0](https://www.edgepedia.org/es/edgepedia/updates#2.2.0) (13 de diciembre de 2026) incorpora la enciclopedia completa en hindi, 2.047 artículos nuevos solicitados por los lectores y actualizaciones de otros 1.968.

[Edgepedia 2.1.2](https://www.edgepedia.org/es/edgepedia/updates#2.1.2) (7 de diciembre de 2026) corrigió 19.982 artículos a partir de los errores notificados por los usuarios.

[Edgepedia 2.1.1](https://www.edgepedia.org/es/edgepedia/updates#2.1.1) (4 de diciembre de 2026) amplió la cobertura en árabe a los 519.064 artículos de los 7 temas —además de la cobertura completa en chino simplificado desde [Edgepedia 2.1.0](https://www.edgepedia.org/es/edgepedia/updates#2.1.0)—, con más de 2,8 millones de enlaces dentro del texto en cada idioma, árboles completos de temas y geografía en árabe, vistas previas localizadas en árabe, correcciones específicas de calidad y enlaces en 2.223 artículos en chino simplificado y más de 1,12 millones de traducciones almacenadas en 31 idiomas.

El corpus en inglés es Edgepedia 2.2.0 y contiene 521.111 artículos; la raíz de la API y la inicialización de MCP indican `corpus_version` 2.2.0.

Versiones anteriores: [actualizaciones de Edgepedia](https://www.edgepedia.org/es/edgepedia/updates).

Consulte [la raíz de la API](https://www.edgepedia.org/api/v1) para conocer los metadatos actuales de `corpus_version`, `corpus_updated` y `release_notes`. Las instrucciones de inicialización de MCP incluyen los mismos metadatos. Las versiones del corpus y las del paquete MCP son independientes: el corpus 1.9 no implica que la versión del paquete MCP sea la 1.9.

## Conexión

[![Instalar en VS Code](https://img.shields.io/badge/VS_Code-Install_Edgepedia-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=edgepedia&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.edgepedia.org%2Fmcp%22%7D) [![Añadir a Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=edgepedia&config=eyJ1cmwiOiJodHRwczovL3d3dy5lZGdlcGVkaWEub3JnL21jcCJ9)

**Claude Code**
```bash
claude mcp add --transport http edgepedia https://www.edgepedia.org/mcp
```

**Claude (web y escritorio):** Personalizar → Conectores → + Añadir → Añadir conector personalizado → `https://www.edgepedia.org/mcp` (en los planes Team y Enterprise, un propietario lo añade en Configuración de la organización → Conectores)

**ChatGPT** (web): abra [ChatGPT Plugins](https://chatgpt.com/plugins), seleccione + → Añadir servidor MCP personalizado, introduzca el nombre Edgepedia y la URL del servidor `https://www.edgepedia.org/mcp`, establezca Autenticación en Sin autenticación, luego seleccione Crear como complemento e instálelo. En un chat, escriba `@Edgepedia`.

**Cursor** (`~/.cursor/mcp.json`)
```json
{ "mcpServers": { "edgepedia": { "url": "https://www.edgepedia.org/mcp" } } }
```

**VS Code** (GitHub Copilot: `~/.copilot/mcp-config.json`, o `.mcp.json` en la raíz del espacio de trabajo)
```json
{ "mcpServers": { "edgepedia": { "type": "http", "url": "https://www.edgepedia.org/mcp", "tools": ["*"] } } }
```

**Google Antigravity** (aplicación, CLI o extensiones para IDE)
```bash
agy plugin install https://github.com/EdgePlat/edgepedia-mcp
```
O añádalo a `~/.gemini/config/mcp_config.json` (o `<workspace>/.agents/mcp_config.json`):
```json
{ "mcpServers": { "edgepedia": { "url": "https://www.edgepedia.org/mcp" } } }
```

**Gemini CLI** (incluido en la [Galería de extensiones de Gemini CLI](https://geminicli.com/extensions))
```bash
gemini extensions install https://github.com/EdgePlat/edgepedia-mcp
```

**Google ADK** (Python, véase [`examples/google_adk.py`](examples/google_adk.py))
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

**Cualquier otro cliente:** añada `https://www.edgepedia.org/mcp` como servidor HTTP con transmisión.

## Herramientas

| Herramienta | Entrada | Devuelve |
|---|---|---|
| `search` | `query`: el nombre de un tema (en inglés o en su escritura original), no una pregunta; `lang` (opcional) | Artículos coincidentes: identificador, título, enlace y resumen publicado, o el comienzo del artículo si no hay resumen disponible. Admite títulos en su escritura original (incluidos los 521.111 artículos en chino simplificado, árabe, hindi y español, con tratamiento del artículo determinado árabe `الـ`), nombres alternativos y errores ortográficos («Zhu Yuanzhang» encuentra al emperador Hongwu). Pase `lang` para obtener títulos, resúmenes, enlaces y nombres de temas localizados. Las palabras que designan un tema («escritores de ciencia ficción») también devuelven ese tema. |
| `fetch` | `id` (o `ids`, hasta 10): el identificador de un artículo o tema; `lang`, `section`, `max_tokens`, `query`, `citations` (todos opcionales) | Un artículo (o hasta 10) en Markdown, con su enlace, fecha, tema, licencia y línea de atribución. Pase `lang` para obtener una traducción almacenada en cualquiera de los 31 idiomas (recurre al inglés si aún no está traducido). `section`, `max_tokens` (asignación de tokens que tiene en cuenta el sistema de escritura), `query` (búsqueda de pasajes mediante BM25, incluidos sistemas de escritura sin espacios como el chino, el japonés, el coreano y el tailandés), el procesamiento por lotes de varios identificadores (`ids`) y `citations: false` funcionan en los 31 idiomas. El identificador de un tema enumera sus artículos (localizados cuando se establece `lang`). |
| `related` | `id`: el identificador de un artículo; `lang` (opcional) | Artículos relacionados: los del mismo tema, algunos de cada tema cercano y sus vecinos geográficos, con títulos, enlaces y nombres de temas localizados cuando se establece `lang`. |
| `connect` | `from`, `to`: dos identificadores de artículos; `lang` (opcional) | La cadena más corta de enlaces dentro del texto entre un artículo y otro (como máximo 6 saltos), con la oración que contiene cada enlace y títulos y enlaces localizados cuando se establece `lang`. |
| `resolve` | `name`, `context` (opcional), `lang` (opcional) | A qué artículo se refiere un nombre (en inglés o en su escritura original), con un grado de confianza y las alternativas («Jaguar» junto a «fabricante británico de automóviles» es Jaguar Land Rover; junto a «gran felino» es el animal); el resultado se localiza cuando se establece `lang`. |
| `dictionary_define` | `term`, `source_lang` (opcional), `target_lang` (opcional), `mode` (`"full"` o `"simple"`), `include_source` (opcional) | **Llámela primero** para palabras, frases, modismos, jerga, sinónimos, antónimos, definiciones en lenguaje sencillo (`mode: "simple"`) o traducciones bilingües entre inglés, chino simplificado, árabe, hindi y español. Detecta automáticamente escritura china simplificada, árabe e hindi si se omite `source_lang`, resuelve chino tradicional a simplificado, diacríticos árabes, alias y romanizaciones (Pinyin, Hinglish, Arabizi) en una sola llamada, y devuelve enlaces canónicos `https://dictionary.edgepedia.org/...` con línea `credit`. |
| `dictionary_search` | `query`, `source_lang` (opcional), `target_lang` (opcional), `limit` (1–20, predeterminado 10) | Autocompletado por prefijo, alias y romanización para encontrar lemas cuando aún no conoce la ortografía exacta. |
| `science_gene_search` | `query`, `fields` (opcional), `include_text` (opcional) | Busca cualquiera de los 19.302 genes humanos codificantes de proteínas por símbolo (`BRCA1`), alias (`MEK1`), identificador de base de datos (`HGNC`, `Ensembl`, `NCBI Gene`, `UniProt`) o palabras de su nombre. Devuelve datos clave con fuentes, URL `https://science.edgepedia.org/genes/...`, archivos disponibles y metadatos de versión y créditos. |
| `science_gene_fetch` | `gene`, `file`, `match` (opcional), `columns` (opcional), `transcript` (opcional), `rows`, `row_offset`, `limit`, `offset` | Lee uno de los archivos de datos de un gen (`record.json`, `genomic.fa.gz`, `mane.cdna.fa`, `mane.cds.fa`, `mane.protein.fa`, `transcripts.fa.gz`, `proteins.fa.gz`, `exons.tsv`, `clinvar.tsv.gz`, `expression.tsv`, `papers.tsv`, `structure.pdb.gz`) paginado por filas o caracteres, con metadatos de SHA-256 y créditos. |

Las nueve herramientas están marcadas como de solo lectura (junto con la plantilla de recurso `edgepedia://dictionary/{pair}/{slug}` con autocompletado para `{pair}` y `{slug}`). Pruebe a preguntar:

- *¿Cuándo fue la última erupción del monte Fuji? Usa Edgepedia.*
- *Define la expresión en chino simplificado «怀璧其罪» en español usando Edgepedia Dictionary.*
- *Dame una definición sencilla y sinónimos de «efímero» en Edgepedia Dictionary.*
- *Busca el gen humano BRCA1 en Edgepedia Science y muestra los tejidos con mayor expresión.*
- *¿Qué es Mwindo Fossae en Plutón? Usa Edgepedia.*
- *¿Quién fue Zhu Yuanzhang? Usa Edgepedia.*
- *¿Qué relación hay entre Marie Curie y el monte Fuji? Usa Edgepedia.*
- *Dame la línea de atribución del artículo de Edgepedia sobre Marie Curie.*

## Tarjetas de referencia

Use el [creador de tarjetas de referencia](https://www.edgepedia.org/es/developers#reference-cards) para buscar un artículo, elegir la apariencia automática, clara u oscura y copiar el código de inserción. Cada tarjeta muestra el título, el resumen publicado completo, la atribución a Edgepedia y un enlace al artículo completo. El script opcional de ajuste de tamaño adapta la altura del iframe; sin él, la tarjeta sigue siendo legible y permite desplazarse por su contenido.

El [ejemplo HTML](examples/reference-card.html) independiente inserta el [argumento diagonal de Cantor](https://www.edgepedia.org/embed/ep9kcz7eym?theme=auto), con el identificador canónico de artículo `ep9kcz7eym`:

```html
<iframe data-edgepedia-card src="https://www.edgepedia.org/embed/ep9kcz7eym?theme=auto"
  title="Edgepedia: Cantor&#39;s diagonal argument" loading="lazy" referrerpolicy="no-referrer"
  sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox"
  style="width:100%;height:360px;border:0"></iframe>
<script async src="https://www.edgepedia.org/assets/edgepedia-embed.js" referrerpolicy="no-referrer"></script>
```

## ¿No tiene un cliente MCP?

- **API JSON directa**, con las mismas operaciones de lectura: [www.edgepedia.org/es/developers](https://www.edgepedia.org/es/developers) ([OpenAPI](https://www.edgepedia.org/openapi.json)). Cada artículo también está disponible en Markdown en su propia dirección: [www.edgepedia.org/es/koala.md](https://www.edgepedia.org/es/koala.md).
- **Habilidad para agentes:** [`skills/edgepedia/SKILL.md`](skills/edgepedia/SKILL.md) enseña a un agente a usar esa API.
- **Ejemplos** en [`examples/`](examples): `curl`, Python, JavaScript y Google ADK (`McpToolset`).

## Corpus abierto y entorno para LLM locales

- **Corpus descargable en inglés (Edgepedia 2.2.0, cuatro tamaños: 50.000, 100.000, 200.000 o los 521.111 artículos, en JSONL comprimido con gzip y en Parquet):** [Hugging Face (`EdgePlat/edgepedia`)](https://huggingface.co/datasets/EdgePlat/edgepedia) · [www.edgepedia.org/downloads](https://www.edgepedia.org/downloads)
- **Entorno para LLM locales:** [github.com/EdgePlat/edgepedia-harness](https://github.com/EdgePlat/edgepedia-harness): un entorno escrito en Python 3.9 o superior que solo utiliza la biblioteca estándar y permite a modelos de chat locales y alojados (llama.cpp, Ollama, LM Studio, vLLM, MLX y OpenRouter) consultar datos en Edgepedia, en línea o sin conexión, sobre una versión descargada del corpus.

## Límites

600 llamadas por minuto y 100.000 al día por dirección IP, tanto para la API como para el servidor MCP. Utilice una caché.

## Licencia

Los artículos se publican bajo la [Licencia Comunitaria de Edgepedia 1.1](https://www.edgepedia.org/es/edgepedia/license) y las entradas del Diccionario bajo la [Licencia Comunitaria de Edgepedia 1.1 (Entradas del Diccionario)](https://dictionary.edgepedia.org/license): son gratuitos con atribución, incluido el uso comercial, y el entrenamiento de IA está abierto a todos. Para otros usos, las organizaciones con ingresos superiores a 100 millones de dólares estadounidenses o con más de 100 millones de usuarios mensuales deben obtener una licencia aparte. Muestre la línea `credit` de cada artículo o entrada del diccionario, con su enlace, dondequiera que muestre su texto.

Las páginas y archivos de datos de genes humanos de Edgepedia Science **no** están cubiertos por la Licencia Comunitaria de Edgepedia 1.1. Agregan bases de datos bioinformáticas públicas bajo sus respectivas licencias y atribuciones: consulte [science.edgepedia.org/credits](https://science.edgepedia.org/credits) (See https://science.edgepedia.org/credits for sources, licenses, and credits info.).

Los archivos propios de este repositorio (documentación, configuración y ejemplos) se publican bajo la [Licencia MIT](LICENSE).

## Enlaces

- Leer Edgepedia: [español](https://www.edgepedia.org/es/) · [inglés](https://www.edgepedia.org/) · [árabe (العربية)](https://www.edgepedia.org/ar/) · [chino simplificado (简体中文)](https://www.edgepedia.org/zh/) · [hindi (हिन्दी)](https://www.edgepedia.org/hi/)
- Edgepedia Dictionary: [dictionary.edgepedia.org](https://dictionary.edgepedia.org/) (más de 645.000 entradas monolingües y 20 pares bilingües entre inglés, chino simplificado, árabe, hindi y español)
- Edgepedia Science (genes humanos): [science.edgepedia.org/genes](https://science.edgepedia.org/genes) (19.302 genes humanos codificantes de proteínas; [fuentes, licencias y créditos](https://science.edgepedia.org/credits))
- Descargar el corpus en inglés: [Hugging Face (`EdgePlat/edgepedia`)](https://huggingface.co/datasets/EdgePlat/edgepedia) · [www.edgepedia.org/downloads](https://www.edgepedia.org/downloads)
- Entorno para LLM locales: [github.com/EdgePlat/edgepedia-harness](https://github.com/EdgePlat/edgepedia-harness)
- Libros de Edgepedia: [español](https://www.edgepedia.org/es/books) · [inglés](https://www.edgepedia.org/books) · [árabe](https://www.edgepedia.org/ar/books) · [chino simplificado](https://www.edgepedia.org/zh/books) · [hindi](https://www.edgepedia.org/hi/books)
- Relatos visuales (plataforma hermana): [retellings.ai](https://retellings.ai/)
- Novedades: [www.edgepedia.org/es/edgepedia/updates](https://www.edgepedia.org/es/edgepedia/updates)
- Acerca de Edgepedia: [www.edgepedia.org/es/edgepedia/about](https://www.edgepedia.org/es/edgepedia/about)
- Edgepedia sin conexión, en EdgeChat: [www.edgechat.ai/download](https://www.edgechat.ai/download)
- ¿Algo no funciona? [Notifíquelo](https://www.edgechat.ai/bugreport) o abra una incidencia aquí.
- Privacidad: [www.edgepedia.org/es/edgepedia/privacy](https://www.edgepedia.org/es/edgepedia/privacy)
