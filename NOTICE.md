# NOTICE — Atribuições

Este repositório distribui dados derivados das fontes abaixo. A proveniência exata (sha256 de cada arquivo de entrada) está registrada em `canonical/BUILD_MANIFEST.json`.

## Fontes por tabela

- **`canonical_verses.jsonl`** — inventário derivado da estrutura da King James Version (domínio público, via https://ebible.org), normalizado com o **STEPBible TVTMS** (© Tyndale House, Cambridge — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- **`verse_texts/`**:
  - **King James Version (KJV)** — domínio público — via https://ebible.org
  - **World English Bible (WEB)** — domínio público — via https://ebible.org
  - **Bíblia Livre (BLIVRE)** — © 2018 Diego Santos, Mario Sérgio e Marco Teles — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — via https://ebible.org (Almeida 1819, Textus Receptus)
- **`original_words/`** — **STEPBible Data** (TAHOT e TAGNT) — © Tyndale House, Cambridge — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — https://github.com/STEPBible/STEPBible-Data
- **`strongs.jsonl`** — **Strong's Dictionaries** — domínio público — https://github.com/openscriptures/strongs
- **`edges.jsonl`** — **OpenBible.info Cross References** — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — https://www.openbible.info/labs/cross-references/

As transformações aplicadas (normalização de versificação, IDs canônicos, particionamento, ordenação determinística) são feitas pelo código do projeto [bereia](https://github.com/zoelner/bereia) e não alteram o conteúdo textual das fontes.
