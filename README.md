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
| `edges.jsonl` | Cross-references verso→verso (OpenBible.info), com o saldo de votos em `votes` | 614.208 |
| `BUILD_MANIFEST.json` | Contagens por tabela + sha256 das fontes de entrada (âncora de auditoria) | — |

IDs canônicos no formato `BOOK_CHAPTER_VERSE` (códigos USFM, ex.: `MAT_5_39`). Versificação-mestre: inglesa/KJV. Campos em inglês conforme o glossário do bereia (ADR-000).

## Regeneração e sincronia

O conteúdo de `canonical/` é integralmente regenerável pelo repo de código, a partir dos arquivos de fonte com o sha256 registrado:

```bash
# no clone do bereia, com as fontes pinadas em data/sources/
OUT_DIR=/caminho/para/bereia-data/canonical pnpm --filter @bereia/ingestion build:canonical
git -C /caminho/para/bereia-data diff   # vazio = código e dado em sincronia
```

O build **apaga e regrava** `canonical/` por completo (build limpo); os arquivos na raiz deste repo (README, NOTICE, LICENSE) ficam intactos. Um `git diff` vazio após regenerar é a prova de que este dado corresponde ao código + fontes pinadas — o `BUILD_MANIFEST.json` (sem timestamps) é a âncora dessa verificação.

### Datas das fontes

As fontes têm datas diferentes, e o sha256 de cada uma está no `BUILD_MANIFEST.json`:

- **Textos, palavras e Strong:** baixados em 2026-07-21.
- **Cross-references:** dado de 2026-12-21. As 614.208 ligações são as mesmas de julho; só o campo `votes` é novo.

A eBible.org publica sempre na mesma URL, sem versões antigas. Desde julho, a Bíblia Livre e a WEB foram revisadas, então baixá-las de novo **não** reproduz os textos deste repositório: para isso são necessários os arquivos com o sha256 registrado. Para atualizar só as cross-references, sem tocar no resto:

```bash
OUT_DIR=/caminho/para/bereia-data/canonical pnpm --filter @bereia/ingestion build:edges
```

`votes` é o saldo de votos dos leitores da OpenBible (negativo = ligação contestada). Mede popularidade, não correção doutrinária.

## Licença e atribuições

Ver [LICENSE.md](LICENSE.md) e [NOTICE.md](NOTICE.md). Em resumo: os componentes derivados de fontes CC BY 4.0 (STEPBible, OpenBible.info, Bíblia Livre) são distribuídos sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); os textos de domínio público (KJV, WEB, dicionários Strong) permanecem em domínio público.
