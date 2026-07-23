# bereia-data

Dado canônico do projeto [bereia](https://github.com/zoelner/bereia) — plataforma RAG de estudo teológico e homilética. Este repositório é a **fonte de verdade** dos dados: o Postgres do bereia é uma projeção descartável e reconstruível a partir daqui.

## O que há aqui

`canonical/` contém o JSONL canônico gerado **deterministicamente** pelo CLI `build:canonical` do bereia a partir de fontes públicas pinadas por sha256 (mesmas fontes → mesmos bytes, sempre):

| Arquivo | Conteúdo | Linhas |
|---|---|---|
| `canonical_verses.jsonl` | Inventário-mestre de versos (versificação KJV, 66 livros, inclui títulos de Salmo como verso 0) | 31.218 |
| `verse_texts/{BOOK}.jsonl` | Textos por tradução (KJV, BLIVRE, WEB), particionados por livro | 93.646 |
| `original_words/{BOOK}.jsonl` | Palavras do hebraico/grego (STEPBible TAHOT/TAGNT) com Strong e morfologia | 447.734 |
| `strongs.jsonl` | Dicionários Strong (8.674 hebraico + 5.624 grego) | 14.298 |
| `edges.jsonl` | Cross-references verso→verso (OpenBible.info) | 614.208 |
| `BUILD_MANIFEST.json` | Contagens por tabela + sha256 das fontes de entrada (âncora de auditoria) | — |

IDs canônicos no formato `BOOK_CHAPTER_VERSE` (códigos USFM, ex.: `MAT_5_39`). Versificação-mestre: inglesa/KJV. Campos em inglês conforme o glossário do bereia (ADR-000).

## Regeneração e sincronia

O conteúdo de `canonical/` é integralmente regenerável pelo repo de código:

```bash
# no clone do bereia, com as fontes pinadas em data/sources/
OUT_DIR=/caminho/para/bereia-data/canonical pnpm --filter @bereia/ingestion build:canonical
git -C /caminho/para/bereia-data diff   # vazio = código e dado em sincronia
```

O build **apaga e regrava** `canonical/` por completo (build limpo); os arquivos na raiz deste repo (README, NOTICE, LICENSE) ficam intactos. Um `git diff` vazio após regenerar é a prova de que este dado corresponde ao código + fontes pinadas — o `BUILD_MANIFEST.json` (sem timestamps) é a âncora dessa verificação.

## Licença e atribuições

Ver [LICENSE.md](LICENSE.md) e [NOTICE.md](NOTICE.md). Em resumo: os componentes derivados de fontes CC BY 4.0 (STEPBible, OpenBible.info, Bíblia Livre) são distribuídos sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); os textos de domínio público (KJV, WEB, dicionários Strong) permanecem em domínio público.
