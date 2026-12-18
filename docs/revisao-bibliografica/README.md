# Revisão bibliográfica do DAIA-E

Busca bibliográfica feita em 18/12/2026 para fundamentar a proposta de pós-doutorado sobre o DAIA-E.
Acesso pelo Portal de Periódicos CAPES via CAFe (Mackenzie). Base prioritária: **Web of Science Core Collection**.

| Arquivo | Conteúdo |
|---|---|
| `protocolo-busca.md` | Strings exatas de cada base, histórico de buscas do WoS, métricas e lista de exports |
| `contagens.csv` | Contagens por base e por eixo (na linha S5, `eixo_1` = S5a e `eixo_2` = S5b) |
| `nucleo.csv` | 78 trabalhos selecionados para leitura prioritária, com coluna de triagem |
| `posicionamento.html` | Estudo de posicionamento da pesquisa: escada de convergência, tendência anual, grafo de coocorrência entre eixos, matriz de cobertura, lacuna dos BoKs e perguntas de pesquisa (abra no navegador) |
| `exports/` | Pasta local para os arquivos RIS e CSV das bases (ignorada pelo git; ver abaixo) |

## Resultado em uma linha

A combinação de IA generativa com BABOK, SWEBOK ou SEBoK citados pelo nome aparece em **7** trabalhos no Scopus, **4** no WoS, **4** no IEEE Xplore e **0** na ACM DL (2020–2026). No Scopus, 107 trabalhos citam esses guias no mesmo período, com ou sem IA. Usar os corpos de conhecimento como pontos de checagem de um processo assistido por IA, que é o que o DAIA-E faz (Art. X da constituição), é praticamente inexplorado.

## Passo a passo

### 1. Definição do objeto a partir do próprio método

O ponto de partida foi este repositório, não uma lista genérica de palavras-chave. O README, a constituição (`.daia-core/constitution.md`) e `docs/references/` definem o que o DAIA-E é: cinco sprints com baselines fechadas por decisão humana registrada, descrição arquitetural ISO/IEC/IEEE 42010, ciclo QAW/ATAM, rastreabilidade entre artefatos e BABOK, SWEBOK e SEBoK como corpos de conhecimento de cada sprint.

### 2. Desenho das strings em blocos

Cada busca combina um bloco fixo de IA generativa (**L**) com um eixo do método:

| Bloco | Cobre no DAIA-E |
|---|---|
| L — IA generativa | LLM, IA generativa, assistentes e agentes de código, Copilot, ChatGPT |
| S1 — Processo e método | sprints, desenvolvimento orientado por especificação, ciclo de vida |
| S2 — Arquitetura | 42010, ADR, ATAM, avaliação arquitetural (SP3) |
| S3 — Requisitos e rastreabilidade | elicitação, especificação, rastreabilidade (SP2, Art. IV) |
| S4 — Governança e decisão humana | humano no circuito, supervisão, responsabilização (Art. II) |
| S5a — Corpos de conhecimento | BABOK, SWEBOK, SEBoK, análise de negócio, engenharia de sistemas (Art. X) |
| S5b — Modelagem | BPMN, IDEF0, UML, SysML/MBSE, modelos de domínio e de objetivos |

Forma de cada busca: `L AND Sx`. Busca principal: `L AND (S1 OR S2 OR S3 OR S4)`. O S5 entrou depois como busca complementar, porque os corpos de conhecimento são centrais no método; dele se exportou só o que não estava na busca principal.

Recorte em todas as bases: 2020–2026, artigos de periódico e trabalhos de congresso.

### 3. Execução por base

1. **Web of Science** — pesquisa avançada com `TS=` (título, resumo e palavras-chave), filtros `PY=(2020-2026)` e `DT=(Article OR Proceedings Paper)`. Cada eixo ficou num conjunto do histórico (#1 a #4), a união em #5 e os novos do S5 em #13 = (#11 OR #8) NOT #5. Exportação nativa em RIS, registro completo, até 1.000 registros por arquivo.
2. **Scopus** — `TITLE-ABS-KEY` com `PUBYEAR` e `DOCTYPE(ar OR cp)`. O botão de exportar exige conta Elsevier pessoal, então os registros (com resumo) foram lidos da própria resposta da busca e salvos em RIS e CSV.
3. **IEEE Xplore** — busca por comando, cada termo em título, resumo e palavras-chave do autor, filtros de ano e de tipo de conteúdo (Conferences e Journals). Registros salvos em RIS e CSV do mesmo jeito.
4. **ACM Digital Library** — o link da ACM no proxy da CAPES aponta para um host desativado; como a ACM DL é aberta, a busca foi feita direto em dl.acm.org, no campo Abstract. Metadados completos pelo serviço de exportação de citações da própria ACM.

### 4. Verificação e correções

Três problemas apareceram durante a execução e foram corrigidos antes do resultado final:

- **IEEE com o campo errado.** A primeira rodada usou *All Metadata*, que também casa com o nome do evento ("International Conference on Software Engineering"). A união caiu de 1.257 para 780 ao trocar por título, resumo e palavras-chave.
- **Termo genérico no S5a.** `"body of knowledge"` sozinho trazia artigos de outras áreas que só dizem "contribuir para o body of knowledge". Foi trocado pelos nomes completos dos três guias. No WoS, os conjuntos #7, #9 e #10 ficaram no histórico como descartados.
- **Cobertura do WoS sobre o núcleo.** `#5 AND DO=(<63 DOIs>)` mostrou que 35 dos 63 trabalhos da primeira seleção estão no conjunto do WoS. Essa checagem não é uma busca da revisão.

### 5. Seleção do núcleo

Os arquivos CSV trazem uma coluna `score_daiae`, uma ordenação automática por termos no título e no resumo (spec-driven, corpos de conhecimento, humano no circuito, decisão arquitetural, rastreabilidade, processo, governança, notações de modelagem). Ela serviu só para ordenar a leitura. A partir dela e das citações, 78 trabalhos foram separados em `nucleo.csv`, por eixo, para triagem manual.

## Números

| Busca | WoS | Scopus | IEEE | ACM | Total bruto |
|---|---:|---:|---:|---:|---:|
| Principal (S1–S4), exportados | 1.034 | 2.401 | 780 | 238 | 4.453 |
| Complementar (novos do S5), exportados | 544 | 860 | 544 | 76 | 2.024 |
| **Identificação (PRISMA)** | | | | | **6.477** |

O total é antes da deduplicação entre bases. Detalhes por eixo em `protocolo-busca.md` e `contagens.csv`.

## Por que os exports não estão no repositório

Os RIS e CSV exportados têm resumos e metadados licenciados pela Clarivate, Elsevier, IEEE e ACM, e os termos de uso dessas bases não permitem redistribuir os registros. Como este repositório é público, eles ficam na pasta local `exports/`, que o `.gitignore` exclui, do mesmo jeito que `docs/references/bok/`. O repositório guarda só o que permite reproduzir a busca: strings, filtros, datas, contagens e a lista de DOIs do núcleo.

Arquivos que devem ficar em `exports/`:

| Base | Arquivo | Registros |
|---|---|---:|
| Web of Science | `savedrecs.ris` (#5, 1–1000) | 1.000 |
| Web of Science | `savedrecs (1).ris` (#5, 1001–1034) | 34 |
| Web of Science | `savedrecs (3).ris` (#13) | 544 |
| Scopus | `daiae_scopus_2401.ris` / `.csv` | 2.401 |
| Scopus | `daiae_S5_scopus_860.ris` / `.csv` | 860 |
| IEEE Xplore | `daiae_ieee_TAK_780.ris` / `.csv` | 780 |
| IEEE Xplore | `daiae_S5_ieee_544.ris` / `.csv` | 544 |
| ACM DL | `daiae_acm_238.ris` / `.csv` | 238 |
| ACM DL | `daiae_S5_acm_76.ris` / `.csv` | 76 |

Descartar: `savedrecs (2).ris` (667 registros), `daiae_S5_scopus_1045` e `daiae_ieee_1257`. Os nomes `savedrecs (n).ris` dependem da ordem de download; confira pelo número de registros.

## Estudo de posicionamento

`posicionamento.html` usa as contagens das quatro bases e acrescenta medições feitas no OpenAlex em 18/12/2026, com as mesmas strings em título e resumo (sem curingas), porque a sessão CAFe expirou antes delas e porque o OpenAlex é aberto e reproduzível: séries anuais por eixo, coocorrência entre os eixos e a escada de convergência (IA + engenharia de software 3.779 → + processo 524 → + decisão humana 109 → + arquitetura 4 → + requisitos 0 → + BoKs 0). A série anual do eixo S1 não foi medida porque o OpenAlex atingiu o limite diário de consultas. A matriz de cobertura classifica os trabalhos só pelo título.

## Próximos passos

1. Importar os RIS de `exports/` no Rayyan ou no Zotero e deduplicar por DOI e título.
2. Triar por título e resumo, começando pelo `nucleo.csv`, e registrar o fluxo PRISMA.
3. Rodar um eixo de educação (PBL, ensino de engenharia de software), que ainda não foi buscado.
