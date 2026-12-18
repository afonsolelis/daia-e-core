# Pesquisa bibliográfica DAIA-E — strings e métricas da busca

- **Data da busca:** 18/12/2026 (15h–17h, horário de Brasília)
- **Acesso:** Portal de Periódicos CAPES via CAFe (Mackenzie), proxy `ez347.periodicos.capes.gov.br`. A ACM DL foi acessada direto em dl.acm.org (acesso aberto), porque o link da ACM no proxy da CAPES aponta para um host desativado.
- **Objeto:** DAIA-E — Desenvolvimento Assistido por Inteligência Artificial Orientado por Especificação (repositório `afonsolelis/daia-e-core`): 5 sprints com baselines fechadas por decisão humana registrada; descrição arquitetural ISO/IEC/IEEE 42010; QAW/ATAM; BABOK, SWEBOK e SEBoK como pontos de checagem de cada sprint e fonte das ferramentas de modelagem.
- **Recorte:** 2020–2026; artigos de periódico e trabalhos completos de congresso.
- **Base prioritária:** Web of Science Core Collection.

## 1. Desenho da busca

Cada busca combina o bloco de IA generativa (**L**) com um eixo do método: `L AND Sx`. A busca principal é `L AND (S1 OR S2 OR S3 OR S4)`. O eixo **S5** (corpos de conhecimento e modelagem) foi rodado depois como busca complementar; dele se exportou só o que não estava na busca principal: `L AND (S5a OR S5b) NOT [L AND (S1 OR S2 OR S3 OR S4)]`.

| Bloco | Cobre no DAIA-E | Termos |
|---|---|---|
| L — IA generativa | assistência por IA em todas as sprints | `"large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT"` |
| S1 — Processo/método | sprints SP1–SP5, desenvolvimento orientado por especificação | `("software development" OR "software engineering") AND ("spec-driven" OR "specification-driven" OR "specification-based" OR "development process" OR "development method*" OR "development methodology" OR "process model" OR "software lifecycle" OR "software life cycle" OR "SDLC")` |
| S2 — Arquitetura | ISO/IEC/IEEE 42010, ADR, QAW/ATAM (SP3) | `"software architecture" OR "architecture description" OR "architectural decision*" OR "architecture decision record*" OR "ATAM" OR "architecture evaluation" OR "42010"` |
| S3 — Requisitos e rastreabilidade | SP2 e Art. IV (rastreabilidade) | `"requirements engineering" OR "requirements elicitation" OR "requirements specification" OR "requirements traceability" OR "traceability link*"` |
| S4 — Governança e decisão humana | baselines assinadas, Art. II | `("software engineering" OR "software development") AND ("human-in-the-loop" OR "human oversight" OR "human-AI collaboration" OR "human decision*" OR "human approval" OR "accountability" OR "governance")` |
| S5a — Corpos de conhecimento | pontos de checagem de cada sprint (Art. X) | `"BABOK" OR "SWEBOK" OR "SEBoK" OR "business analysis body of knowledge" OR "software engineering body of knowledge" OR "systems engineering body of knowledge" OR "business analysis" OR "systems engineering"` |
| S5b — Modelagem | BPMN, IDEF0, UML, SysML/MBSE usados nas sprints | `"BPMN" OR "IDEF0" OR "business process model*" OR "UML" OR "SysML" OR "model-based systems engineering" OR "MBSE" OR "domain model*" OR "goal model*"` |

## 2. Métricas

### 2.1 Busca principal (S1–S4)

| Base | Campo | S1 Processo | S2 Arquitetura | S3 Requisitos | S4 Governança | União | Exportados |
|---|---|---:|---:|---:|---:|---:|---:|
| **Web of Science** | TS (tópico) | 212 | 227 | 476 | 209 | 1.034 | 1.034 |
| **Scopus** | TITLE-ABS-KEY | 488 | 627 | 1.060 | 451 | 2.401 | 2.401 |
| **IEEE Xplore** | Título + Resumo + Palavras-chave | 180 | 162 | 354 | 161 | 780 | 780 |
| **ACM DL** | Abstract | 90 | 26 | 65 | 80 | 242 | 238 |
| **Total bruto** | | 970 | 1.042 | 1.955 | 901 | 4.457 | 4.453 |

### 2.2 Busca complementar (S5)

| Base | Campo | S5a BoKs | S5b Modelagem | S5 (S5a ∪ S5b) | Novos (fora de S1–S4) — exportados | IA × BABOK/SWEBOK/SEBoK pelo nome |
|---|---|---:|---:|---:|---:|---:|
| **Web of Science** | TS (tópico) | 183 | 522 | 624 | 544 | 4 |
| **Scopus** | TITLE-ABS-KEY | 362 | 822 | 1.046 | 860 | 7 |
| **IEEE Xplore** | Título + Resumo + Palavras-chave | 130 | 527 | 610 | 544 | 4 |
| **ACM DL** | Abstract | 15 | 74 | 80 | 76 | 0 |
| **Total bruto** | | 690 | 1.945 | 2.360 | 2.024 | 15 |

### 2.3 Totais e observações

- **Identificação (PRISMA), antes da deduplicação entre bases:** 4.453 (S1–S4) + 2.024 (novos do S5) = **6.477 registros exportados**.
- A coluna **União** já elimina duplicatas dentro de cada base. A sobreposição entre bases sai na deduplicação por DOI no Rayyan ou no Zotero.
- **Lacuna de pesquisa:** IA generativa combinada com BABOK, SWEBOK ou SEBoK citados pelo nome aparece em só **7** trabalhos no Scopus, **4** no WoS, **4** no IEEE e **0** na ACM (2020–2026). No Scopus, **107** trabalhos citam esses guias no mesmo período, com ou sem IA.
- **Cobertura do WoS sobre o núcleo da planilha:** 35 dos 63 artigos da primeira seleção (eixos S1–S4) estão no conjunto #5 do WoS. Verificação: `#5 AND DO=(<63 DOIs>)` → 35.
- ACM: 242 resultados na busca principal, 238 DOIs únicos exportados.
- O Scopus repete alguns registros (mesmo DOI duas vezes) dentro da própria lista.

## 3. Strings exatas por base

### 3.1 Web of Science Core Collection (base prioritária)

Pesquisa avançada, *Query Builder*, edições: todas. Histórico da sessão:

**#1 — S1** (212 resultados)
```
TS=(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("software development" OR "software engineering") AND ("spec-driven" OR "specification-driven" OR "specification-based" OR "development process" OR "development method*" OR "development methodology" OR "process model" OR "software lifecycle" OR "software life cycle" OR "SDLC")) AND PY=(2020-2026) AND DT=(Article OR Proceedings Paper)
```

**#2 — S2** (227 resultados)
```
TS=(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("software architecture" OR "architecture description" OR "architectural decision*" OR "architecture decision record*" OR "ATAM" OR "architecture evaluation" OR "42010")) AND PY=(2020-2026) AND DT=(Article OR Proceedings Paper)
```

**#3 — S3** (476 resultados)
```
TS=(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("requirements engineering" OR "requirements elicitation" OR "requirements specification" OR "requirements traceability" OR "traceability link*")) AND PY=(2020-2026) AND DT=(Article OR Proceedings Paper)
```

**#4 — S4** (209 resultados)
```
TS=(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("software engineering" OR "software development") AND ("human-in-the-loop" OR "human oversight" OR "human-AI collaboration" OR "human decision*" OR "human approval" OR "accountability" OR "governance")) AND PY=(2020-2026) AND DT=(Article OR Proceedings Paper)
```

**#5 — União S1–S4** (1.034 resultados, exportados)
```
#1 OR #2 OR #3 OR #4
```

**#6 — checagem do núcleo** (35 resultados; não é busca da revisão)
```
#5 AND DO=(<63 DOIs da aba Núcleo>)
```

**#7, #9, #10 — descartadas.** Versão inicial do S5a com o termo genérico `"body of knowledge"`, que puxava ruído ("contribui para o body of knowledge"). #7 = 308, #9 = #7 OR #8 = 748, #10 = #9 NOT #5 = 667. O arquivo exportado de #10 deve ser descartado.

**#8 — S5b Modelagem** (522 resultados)
```
TS=(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("BPMN" OR "IDEF0" OR "business process model*" OR "UML" OR "SysML" OR "model-based systems engineering" OR "MBSE" OR "domain model*" OR "goal model*")) AND PY=(2020-2026) AND DT=(Article OR Proceedings Paper)
```

**#11 — S5a Corpos de conhecimento** (183 resultados)
```
TS=(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("BABOK" OR "SWEBOK" OR "SEBoK" OR "business analysis body of knowledge" OR "software engineering body of knowledge" OR "systems engineering body of knowledge" OR "business analysis" OR "systems engineering")) AND PY=(2020-2026) AND DT=(Article OR Proceedings Paper)
```

**#12 — S5** (624 resultados)
```
#11 OR #8
```

**#13 — Novos do S5** (544 resultados, exportados)
```
#12 NOT #5
```

**#14 — Lacuna: IA × BoKs pelo nome** (4 resultados)
```
TS=(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("BABOK" OR "SWEBOK" OR "SEBoK" OR "business analysis body of knowledge" OR "software engineering body of knowledge" OR "systems engineering body of knowledge")) AND PY=(2020-2026) AND DT=(Article OR Proceedings Paper)
```

Exports: *RIS (other reference software)*, conteúdo **Full Record**. #5 em dois lotes (1–1000 e 1001–1034); #13 em um lote (1–544).

### 3.2 Scopus

**S1** (488 resultados)
```
TITLE-ABS-KEY(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("software development" OR "software engineering") AND ("spec-driven" OR "specification-driven" OR "specification-based" OR "development process" OR "development method*" OR "development methodology" OR "process model" OR "software lifecycle" OR "software life cycle" OR "SDLC")) AND PUBYEAR > 2019 AND PUBYEAR < 2027 AND (DOCTYPE(ar) OR DOCTYPE(cp))
```

**S2** (627 resultados)
```
TITLE-ABS-KEY(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("software architecture" OR "architecture description" OR "architectural decision*" OR "architecture decision record*" OR "ATAM" OR "architecture evaluation" OR "42010")) AND PUBYEAR > 2019 AND PUBYEAR < 2027 AND (DOCTYPE(ar) OR DOCTYPE(cp))
```

**S3** (1.060 resultados)
```
TITLE-ABS-KEY(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("requirements engineering" OR "requirements elicitation" OR "requirements specification" OR "requirements traceability" OR "traceability link*")) AND PUBYEAR > 2019 AND PUBYEAR < 2027 AND (DOCTYPE(ar) OR DOCTYPE(cp))
```

**S4** (451 resultados)
```
TITLE-ABS-KEY(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("software engineering" OR "software development") AND ("human-in-the-loop" OR "human oversight" OR "human-AI collaboration" OR "human decision*" OR "human approval" OR "accountability" OR "governance")) AND PUBYEAR > 2019 AND PUBYEAR < 2027 AND (DOCTYPE(ar) OR DOCTYPE(cp))
```

**União S1–S4** (2.401, exportados)
```
TITLE-ABS-KEY(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ((("software development" OR "software engineering") AND ("spec-driven" OR "specification-driven" OR "specification-based" OR "development process" OR "development method*" OR "development methodology" OR "process model" OR "software lifecycle" OR "software life cycle" OR "SDLC")) OR ("software architecture" OR "architecture description" OR "architectural decision*" OR "architecture decision record*" OR "ATAM" OR "architecture evaluation" OR "42010") OR ("requirements engineering" OR "requirements elicitation" OR "requirements specification" OR "requirements traceability" OR "traceability link*") OR (("software engineering" OR "software development") AND ("human-in-the-loop" OR "human oversight" OR "human-AI collaboration" OR "human decision*" OR "human approval" OR "accountability" OR "governance")))) AND PUBYEAR > 2019 AND PUBYEAR < 2027 AND (DOCTYPE(ar) OR DOCTYPE(cp))
```

**S5a** (362)
```
TITLE-ABS-KEY(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("BABOK" OR "SWEBOK" OR "SEBoK" OR "business analysis body of knowledge" OR "software engineering body of knowledge" OR "systems engineering body of knowledge" OR "business analysis" OR "systems engineering")) AND PUBYEAR > 2019 AND PUBYEAR < 2027 AND (DOCTYPE(ar) OR DOCTYPE(cp))
```

**S5b** (822)
```
TITLE-ABS-KEY(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("BPMN" OR "IDEF0" OR "business process model*" OR "UML" OR "SysML" OR "model-based systems engineering" OR "MBSE" OR "domain model*" OR "goal model*")) AND PUBYEAR > 2019 AND PUBYEAR < 2027 AND (DOCTYPE(ar) OR DOCTYPE(cp))
```

**Novos do S5** (860, exportados)
```
(TITLE-ABS-KEY(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND (("BABOK" OR "SWEBOK" OR "SEBoK" OR "business analysis body of knowledge" OR "software engineering body of knowledge" OR "systems engineering body of knowledge" OR "business analysis" OR "systems engineering") OR ("BPMN" OR "IDEF0" OR "business process model*" OR "UML" OR "SysML" OR "model-based systems engineering" OR "MBSE" OR "domain model*" OR "goal model*"))) AND PUBYEAR > 2019 AND PUBYEAR < 2027 AND (DOCTYPE(ar) OR DOCTYPE(cp))) AND NOT (TITLE-ABS-KEY(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ((("software development" OR "software engineering") AND ("spec-driven" OR "specification-driven" OR "specification-based" OR "development process" OR "development method*" OR "development methodology" OR "process model" OR "software lifecycle" OR "software life cycle" OR "SDLC")) OR ("software architecture" OR "architecture description" OR "architectural decision*" OR "architecture decision record*" OR "ATAM" OR "architecture evaluation" OR "42010") OR ("requirements engineering" OR "requirements elicitation" OR "requirements specification" OR "requirements traceability" OR "traceability link*") OR (("software engineering" OR "software development") AND ("human-in-the-loop" OR "human oversight" OR "human-AI collaboration" OR "human decision*" OR "human approval" OR "accountability" OR "governance")))) AND PUBYEAR > 2019 AND PUBYEAR < 2027 AND (DOCTYPE(ar) OR DOCTYPE(cp)))
```

**Lacuna** (7)
```
TITLE-ABS-KEY(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("BABOK" OR "SWEBOK" OR "SEBoK" OR "business analysis body of knowledge" OR "software engineering body of knowledge" OR "systems engineering body of knowledge")) AND PUBYEAR > 2019 AND PUBYEAR < 2027 AND (DOCTYPE(ar) OR DOCTYPE(cp))
```

**Referência: BoKs com ou sem IA** (107)
```
TITLE-ABS-KEY(("BABOK" OR "SWEBOK" OR "SEBoK" OR "business analysis body of knowledge" OR "software engineering body of knowledge" OR "systems engineering body of knowledge")) AND PUBYEAR > 2019 AND PUBYEAR < 2027 AND (DOCTYPE(ar) OR DOCTYPE(cp))
```

### 3.3 IEEE Xplore

Busca por comando. Cada termo é procurado em título, resumo e palavras-chave do autor: `("Document Title":"t" OR "Abstract":"t" OR "Author Keywords":"t")`. Filtros: ano 2020–2026; *Content Type* = Conferences + Journals. Uma primeira rodada usou *All Metadata* (união 1.257) e foi descartada porque esse campo também casa com o nome do evento.

**S1** (180)
```
(("Document Title":"large language model*" OR "Abstract":"large language model*" OR "Author Keywords":"large language model*" OR "Document Title":"LLM" OR "Abstract":"LLM" OR "Author Keywords":"LLM" OR "Document Title":"LLMs" OR "Abstract":"LLMs" OR "Author Keywords":"LLMs" OR "Document Title":"generative AI" OR "Abstract":"generative AI" OR "Author Keywords":"generative AI" OR "Document Title":"generative artificial intelligence" OR "Abstract":"generative artificial intelligence" OR "Author Keywords":"generative artificial intelligence" OR "Document Title":"AI-assisted" OR "Abstract":"AI-assisted" OR "Author Keywords":"AI-assisted" OR "Document Title":"AI assistant" OR "Abstract":"AI assistant" OR "Author Keywords":"AI assistant" OR "Document Title":"coding assistant" OR "Abstract":"coding assistant" OR "Author Keywords":"coding assistant" OR "Document Title":"AI agent" OR "Abstract":"AI agent" OR "Author Keywords":"AI agent" OR "Document Title":"agentic" OR "Abstract":"agentic" OR "Author Keywords":"agentic" OR "Document Title":"GitHub Copilot" OR "Abstract":"GitHub Copilot" OR "Author Keywords":"GitHub Copilot" OR "Document Title":"ChatGPT" OR "Abstract":"ChatGPT" OR "Author Keywords":"ChatGPT") AND ("Document Title":"software development" OR "Abstract":"software development" OR "Author Keywords":"software development" OR "Document Title":"software engineering" OR "Abstract":"software engineering" OR "Author Keywords":"software engineering") AND ("Document Title":"spec-driven" OR "Abstract":"spec-driven" OR "Author Keywords":"spec-driven" OR "Document Title":"specification-driven" OR "Abstract":"specification-driven" OR "Author Keywords":"specification-driven" OR "Document Title":"specification-based" OR "Abstract":"specification-based" OR "Author Keywords":"specification-based" OR "Document Title":"development process" OR "Abstract":"development process" OR "Author Keywords":"development process" OR "Document Title":"development method" OR "Abstract":"development method" OR "Author Keywords":"development method" OR "Document Title":"development methodology" OR "Abstract":"development methodology" OR "Author Keywords":"development methodology" OR "Document Title":"process model" OR "Abstract":"process model" OR "Author Keywords":"process model" OR "Document Title":"software lifecycle" OR "Abstract":"software lifecycle" OR "Author Keywords":"software lifecycle" OR "Document Title":"software life cycle" OR "Abstract":"software life cycle" OR "Author Keywords":"software life cycle" OR "Document Title":"SDLC" OR "Abstract":"SDLC" OR "Author Keywords":"SDLC"))
```

**S2** (162)
```
(("Document Title":"large language model*" OR "Abstract":"large language model*" OR "Author Keywords":"large language model*" OR "Document Title":"LLM" OR "Abstract":"LLM" OR "Author Keywords":"LLM" OR "Document Title":"LLMs" OR "Abstract":"LLMs" OR "Author Keywords":"LLMs" OR "Document Title":"generative AI" OR "Abstract":"generative AI" OR "Author Keywords":"generative AI" OR "Document Title":"generative artificial intelligence" OR "Abstract":"generative artificial intelligence" OR "Author Keywords":"generative artificial intelligence" OR "Document Title":"AI-assisted" OR "Abstract":"AI-assisted" OR "Author Keywords":"AI-assisted" OR "Document Title":"AI assistant" OR "Abstract":"AI assistant" OR "Author Keywords":"AI assistant" OR "Document Title":"coding assistant" OR "Abstract":"coding assistant" OR "Author Keywords":"coding assistant" OR "Document Title":"AI agent" OR "Abstract":"AI agent" OR "Author Keywords":"AI agent" OR "Document Title":"agentic" OR "Abstract":"agentic" OR "Author Keywords":"agentic" OR "Document Title":"GitHub Copilot" OR "Abstract":"GitHub Copilot" OR "Author Keywords":"GitHub Copilot" OR "Document Title":"ChatGPT" OR "Abstract":"ChatGPT" OR "Author Keywords":"ChatGPT") AND ("Document Title":"software architecture" OR "Abstract":"software architecture" OR "Author Keywords":"software architecture" OR "Document Title":"architecture description" OR "Abstract":"architecture description" OR "Author Keywords":"architecture description" OR "Document Title":"architectural decision" OR "Abstract":"architectural decision" OR "Author Keywords":"architectural decision" OR "Document Title":"architecture decision record" OR "Abstract":"architecture decision record" OR "Author Keywords":"architecture decision record" OR "Document Title":"ATAM" OR "Abstract":"ATAM" OR "Author Keywords":"ATAM" OR "Document Title":"architecture evaluation" OR "Abstract":"architecture evaluation" OR "Author Keywords":"architecture evaluation" OR "Document Title":"42010" OR "Abstract":"42010" OR "Author Keywords":"42010"))
```

**S3** (354)
```
(("Document Title":"large language model*" OR "Abstract":"large language model*" OR "Author Keywords":"large language model*" OR "Document Title":"LLM" OR "Abstract":"LLM" OR "Author Keywords":"LLM" OR "Document Title":"LLMs" OR "Abstract":"LLMs" OR "Author Keywords":"LLMs" OR "Document Title":"generative AI" OR "Abstract":"generative AI" OR "Author Keywords":"generative AI" OR "Document Title":"generative artificial intelligence" OR "Abstract":"generative artificial intelligence" OR "Author Keywords":"generative artificial intelligence" OR "Document Title":"AI-assisted" OR "Abstract":"AI-assisted" OR "Author Keywords":"AI-assisted" OR "Document Title":"AI assistant" OR "Abstract":"AI assistant" OR "Author Keywords":"AI assistant" OR "Document Title":"coding assistant" OR "Abstract":"coding assistant" OR "Author Keywords":"coding assistant" OR "Document Title":"AI agent" OR "Abstract":"AI agent" OR "Author Keywords":"AI agent" OR "Document Title":"agentic" OR "Abstract":"agentic" OR "Author Keywords":"agentic" OR "Document Title":"GitHub Copilot" OR "Abstract":"GitHub Copilot" OR "Author Keywords":"GitHub Copilot" OR "Document Title":"ChatGPT" OR "Abstract":"ChatGPT" OR "Author Keywords":"ChatGPT") AND ("Document Title":"requirements engineering" OR "Abstract":"requirements engineering" OR "Author Keywords":"requirements engineering" OR "Document Title":"requirements elicitation" OR "Abstract":"requirements elicitation" OR "Author Keywords":"requirements elicitation" OR "Document Title":"requirements specification" OR "Abstract":"requirements specification" OR "Author Keywords":"requirements specification" OR "Document Title":"requirements traceability" OR "Abstract":"requirements traceability" OR "Author Keywords":"requirements traceability" OR "Document Title":"traceability link" OR "Abstract":"traceability link" OR "Author Keywords":"traceability link"))
```

**S4** (161)
```
(("Document Title":"large language model*" OR "Abstract":"large language model*" OR "Author Keywords":"large language model*" OR "Document Title":"LLM" OR "Abstract":"LLM" OR "Author Keywords":"LLM" OR "Document Title":"LLMs" OR "Abstract":"LLMs" OR "Author Keywords":"LLMs" OR "Document Title":"generative AI" OR "Abstract":"generative AI" OR "Author Keywords":"generative AI" OR "Document Title":"generative artificial intelligence" OR "Abstract":"generative artificial intelligence" OR "Author Keywords":"generative artificial intelligence" OR "Document Title":"AI-assisted" OR "Abstract":"AI-assisted" OR "Author Keywords":"AI-assisted" OR "Document Title":"AI assistant" OR "Abstract":"AI assistant" OR "Author Keywords":"AI assistant" OR "Document Title":"coding assistant" OR "Abstract":"coding assistant" OR "Author Keywords":"coding assistant" OR "Document Title":"AI agent" OR "Abstract":"AI agent" OR "Author Keywords":"AI agent" OR "Document Title":"agentic" OR "Abstract":"agentic" OR "Author Keywords":"agentic" OR "Document Title":"GitHub Copilot" OR "Abstract":"GitHub Copilot" OR "Author Keywords":"GitHub Copilot" OR "Document Title":"ChatGPT" OR "Abstract":"ChatGPT" OR "Author Keywords":"ChatGPT") AND ("Document Title":"software engineering" OR "Abstract":"software engineering" OR "Author Keywords":"software engineering" OR "Document Title":"software development" OR "Abstract":"software development" OR "Author Keywords":"software development") AND ("Document Title":"human-in-the-loop" OR "Abstract":"human-in-the-loop" OR "Author Keywords":"human-in-the-loop" OR "Document Title":"human oversight" OR "Abstract":"human oversight" OR "Author Keywords":"human oversight" OR "Document Title":"human-AI collaboration" OR "Abstract":"human-AI collaboration" OR "Author Keywords":"human-AI collaboration" OR "Document Title":"human decision" OR "Abstract":"human decision" OR "Author Keywords":"human decision" OR "Document Title":"human approval" OR "Abstract":"human approval" OR "Author Keywords":"human approval" OR "Document Title":"accountability" OR "Abstract":"accountability" OR "Author Keywords":"accountability" OR "Document Title":"governance" OR "Abstract":"governance" OR "Author Keywords":"governance"))
```

**União S1–S4** (780, exportados)
```
(("Document Title":"large language model*" OR "Abstract":"large language model*" OR "Author Keywords":"large language model*" OR "Document Title":"LLM" OR "Abstract":"LLM" OR "Author Keywords":"LLM" OR "Document Title":"LLMs" OR "Abstract":"LLMs" OR "Author Keywords":"LLMs" OR "Document Title":"generative AI" OR "Abstract":"generative AI" OR "Author Keywords":"generative AI" OR "Document Title":"generative artificial intelligence" OR "Abstract":"generative artificial intelligence" OR "Author Keywords":"generative artificial intelligence" OR "Document Title":"AI-assisted" OR "Abstract":"AI-assisted" OR "Author Keywords":"AI-assisted" OR "Document Title":"AI assistant" OR "Abstract":"AI assistant" OR "Author Keywords":"AI assistant" OR "Document Title":"coding assistant" OR "Abstract":"coding assistant" OR "Author Keywords":"coding assistant" OR "Document Title":"AI agent" OR "Abstract":"AI agent" OR "Author Keywords":"AI agent" OR "Document Title":"agentic" OR "Abstract":"agentic" OR "Author Keywords":"agentic" OR "Document Title":"GitHub Copilot" OR "Abstract":"GitHub Copilot" OR "Author Keywords":"GitHub Copilot" OR "Document Title":"ChatGPT" OR "Abstract":"ChatGPT" OR "Author Keywords":"ChatGPT") AND ((("Document Title":"software development" OR "Abstract":"software development" OR "Author Keywords":"software development" OR "Document Title":"software engineering" OR "Abstract":"software engineering" OR "Author Keywords":"software engineering") AND ("Document Title":"spec-driven" OR "Abstract":"spec-driven" OR "Author Keywords":"spec-driven" OR "Document Title":"specification-driven" OR "Abstract":"specification-driven" OR "Author Keywords":"specification-driven" OR "Document Title":"specification-based" OR "Abstract":"specification-based" OR "Author Keywords":"specification-based" OR "Document Title":"development process" OR "Abstract":"development process" OR "Author Keywords":"development process" OR "Document Title":"development method" OR "Abstract":"development method" OR "Author Keywords":"development method" OR "Document Title":"development methodology" OR "Abstract":"development methodology" OR "Author Keywords":"development methodology" OR "Document Title":"process model" OR "Abstract":"process model" OR "Author Keywords":"process model" OR "Document Title":"software lifecycle" OR "Abstract":"software lifecycle" OR "Author Keywords":"software lifecycle" OR "Document Title":"software life cycle" OR "Abstract":"software life cycle" OR "Author Keywords":"software life cycle" OR "Document Title":"SDLC" OR "Abstract":"SDLC" OR "Author Keywords":"SDLC")) OR ("Document Title":"software architecture" OR "Abstract":"software architecture" OR "Author Keywords":"software architecture" OR "Document Title":"architecture description" OR "Abstract":"architecture description" OR "Author Keywords":"architecture description" OR "Document Title":"architectural decision" OR "Abstract":"architectural decision" OR "Author Keywords":"architectural decision" OR "Document Title":"architecture decision record" OR "Abstract":"architecture decision record" OR "Author Keywords":"architecture decision record" OR "Document Title":"ATAM" OR "Abstract":"ATAM" OR "Author Keywords":"ATAM" OR "Document Title":"architecture evaluation" OR "Abstract":"architecture evaluation" OR "Author Keywords":"architecture evaluation" OR "Document Title":"42010" OR "Abstract":"42010" OR "Author Keywords":"42010") OR ("Document Title":"requirements engineering" OR "Abstract":"requirements engineering" OR "Author Keywords":"requirements engineering" OR "Document Title":"requirements elicitation" OR "Abstract":"requirements elicitation" OR "Author Keywords":"requirements elicitation" OR "Document Title":"requirements specification" OR "Abstract":"requirements specification" OR "Author Keywords":"requirements specification" OR "Document Title":"requirements traceability" OR "Abstract":"requirements traceability" OR "Author Keywords":"requirements traceability" OR "Document Title":"traceability link" OR "Abstract":"traceability link" OR "Author Keywords":"traceability link") OR (("Document Title":"software engineering" OR "Abstract":"software engineering" OR "Author Keywords":"software engineering" OR "Document Title":"software development" OR "Abstract":"software development" OR "Author Keywords":"software development") AND ("Document Title":"human-in-the-loop" OR "Abstract":"human-in-the-loop" OR "Author Keywords":"human-in-the-loop" OR "Document Title":"human oversight" OR "Abstract":"human oversight" OR "Author Keywords":"human oversight" OR "Document Title":"human-AI collaboration" OR "Abstract":"human-AI collaboration" OR "Author Keywords":"human-AI collaboration" OR "Document Title":"human decision" OR "Abstract":"human decision" OR "Author Keywords":"human decision" OR "Document Title":"human approval" OR "Abstract":"human approval" OR "Author Keywords":"human approval" OR "Document Title":"accountability" OR "Abstract":"accountability" OR "Author Keywords":"accountability" OR "Document Title":"governance" OR "Abstract":"governance" OR "Author Keywords":"governance"))))
```

**S5a** (130)
```
(("Document Title":"large language model*" OR "Abstract":"large language model*" OR "Author Keywords":"large language model*" OR "Document Title":"LLM" OR "Abstract":"LLM" OR "Author Keywords":"LLM" OR "Document Title":"LLMs" OR "Abstract":"LLMs" OR "Author Keywords":"LLMs" OR "Document Title":"generative AI" OR "Abstract":"generative AI" OR "Author Keywords":"generative AI" OR "Document Title":"generative artificial intelligence" OR "Abstract":"generative artificial intelligence" OR "Author Keywords":"generative artificial intelligence" OR "Document Title":"AI-assisted" OR "Abstract":"AI-assisted" OR "Author Keywords":"AI-assisted" OR "Document Title":"AI assistant" OR "Abstract":"AI assistant" OR "Author Keywords":"AI assistant" OR "Document Title":"coding assistant" OR "Abstract":"coding assistant" OR "Author Keywords":"coding assistant" OR "Document Title":"AI agent" OR "Abstract":"AI agent" OR "Author Keywords":"AI agent" OR "Document Title":"agentic" OR "Abstract":"agentic" OR "Author Keywords":"agentic" OR "Document Title":"GitHub Copilot" OR "Abstract":"GitHub Copilot" OR "Author Keywords":"GitHub Copilot" OR "Document Title":"ChatGPT" OR "Abstract":"ChatGPT" OR "Author Keywords":"ChatGPT") AND ("Document Title":"BABOK" OR "Abstract":"BABOK" OR "Author Keywords":"BABOK" OR "Document Title":"SWEBOK" OR "Abstract":"SWEBOK" OR "Author Keywords":"SWEBOK" OR "Document Title":"SEBoK" OR "Abstract":"SEBoK" OR "Author Keywords":"SEBoK" OR "Document Title":"business analysis body of knowledge" OR "Abstract":"business analysis body of knowledge" OR "Author Keywords":"business analysis body of knowledge" OR "Document Title":"software engineering body of knowledge" OR "Abstract":"software engineering body of knowledge" OR "Author Keywords":"software engineering body of knowledge" OR "Document Title":"systems engineering body of knowledge" OR "Abstract":"systems engineering body of knowledge" OR "Author Keywords":"systems engineering body of knowledge" OR "Document Title":"business analysis" OR "Abstract":"business analysis" OR "Author Keywords":"business analysis" OR "Document Title":"systems engineering" OR "Abstract":"systems engineering" OR "Author Keywords":"systems engineering"))
```

**S5b** (527)
```
(("Document Title":"large language model*" OR "Abstract":"large language model*" OR "Author Keywords":"large language model*" OR "Document Title":"LLM" OR "Abstract":"LLM" OR "Author Keywords":"LLM" OR "Document Title":"LLMs" OR "Abstract":"LLMs" OR "Author Keywords":"LLMs" OR "Document Title":"generative AI" OR "Abstract":"generative AI" OR "Author Keywords":"generative AI" OR "Document Title":"generative artificial intelligence" OR "Abstract":"generative artificial intelligence" OR "Author Keywords":"generative artificial intelligence" OR "Document Title":"AI-assisted" OR "Abstract":"AI-assisted" OR "Author Keywords":"AI-assisted" OR "Document Title":"AI assistant" OR "Abstract":"AI assistant" OR "Author Keywords":"AI assistant" OR "Document Title":"coding assistant" OR "Abstract":"coding assistant" OR "Author Keywords":"coding assistant" OR "Document Title":"AI agent" OR "Abstract":"AI agent" OR "Author Keywords":"AI agent" OR "Document Title":"agentic" OR "Abstract":"agentic" OR "Author Keywords":"agentic" OR "Document Title":"GitHub Copilot" OR "Abstract":"GitHub Copilot" OR "Author Keywords":"GitHub Copilot" OR "Document Title":"ChatGPT" OR "Abstract":"ChatGPT" OR "Author Keywords":"ChatGPT") AND ("Document Title":"BPMN" OR "Abstract":"BPMN" OR "Author Keywords":"BPMN" OR "Document Title":"IDEF0" OR "Abstract":"IDEF0" OR "Author Keywords":"IDEF0" OR "Document Title":"business process model*" OR "Abstract":"business process model*" OR "Author Keywords":"business process model*" OR "Document Title":"UML" OR "Abstract":"UML" OR "Author Keywords":"UML" OR "Document Title":"SysML" OR "Abstract":"SysML" OR "Author Keywords":"SysML" OR "Document Title":"model-based systems engineering" OR "Abstract":"model-based systems engineering" OR "Author Keywords":"model-based systems engineering" OR "Document Title":"MBSE" OR "Abstract":"MBSE" OR "Author Keywords":"MBSE" OR "Document Title":"domain model*" OR "Abstract":"domain model*" OR "Author Keywords":"domain model*" OR "Document Title":"goal model*" OR "Abstract":"goal model*" OR "Author Keywords":"goal model*"))
```

**Novos do S5** (544, exportados)
```
((("Document Title":"large language model*" OR "Abstract":"large language model*" OR "Author Keywords":"large language model*" OR "Document Title":"LLM" OR "Abstract":"LLM" OR "Author Keywords":"LLM" OR "Document Title":"LLMs" OR "Abstract":"LLMs" OR "Author Keywords":"LLMs" OR "Document Title":"generative AI" OR "Abstract":"generative AI" OR "Author Keywords":"generative AI" OR "Document Title":"generative artificial intelligence" OR "Abstract":"generative artificial intelligence" OR "Author Keywords":"generative artificial intelligence" OR "Document Title":"AI-assisted" OR "Abstract":"AI-assisted" OR "Author Keywords":"AI-assisted" OR "Document Title":"AI assistant" OR "Abstract":"AI assistant" OR "Author Keywords":"AI assistant" OR "Document Title":"coding assistant" OR "Abstract":"coding assistant" OR "Author Keywords":"coding assistant" OR "Document Title":"AI agent" OR "Abstract":"AI agent" OR "Author Keywords":"AI agent" OR "Document Title":"agentic" OR "Abstract":"agentic" OR "Author Keywords":"agentic" OR "Document Title":"GitHub Copilot" OR "Abstract":"GitHub Copilot" OR "Author Keywords":"GitHub Copilot" OR "Document Title":"ChatGPT" OR "Abstract":"ChatGPT" OR "Author Keywords":"ChatGPT") AND (("Document Title":"BABOK" OR "Abstract":"BABOK" OR "Author Keywords":"BABOK" OR "Document Title":"SWEBOK" OR "Abstract":"SWEBOK" OR "Author Keywords":"SWEBOK" OR "Document Title":"SEBoK" OR "Abstract":"SEBoK" OR "Author Keywords":"SEBoK" OR "Document Title":"business analysis body of knowledge" OR "Abstract":"business analysis body of knowledge" OR "Author Keywords":"business analysis body of knowledge" OR "Document Title":"software engineering body of knowledge" OR "Abstract":"software engineering body of knowledge" OR "Author Keywords":"software engineering body of knowledge" OR "Document Title":"systems engineering body of knowledge" OR "Abstract":"systems engineering body of knowledge" OR "Author Keywords":"systems engineering body of knowledge" OR "Document Title":"business analysis" OR "Abstract":"business analysis" OR "Author Keywords":"business analysis" OR "Document Title":"systems engineering" OR "Abstract":"systems engineering" OR "Author Keywords":"systems engineering") OR ("Document Title":"BPMN" OR "Abstract":"BPMN" OR "Author Keywords":"BPMN" OR "Document Title":"IDEF0" OR "Abstract":"IDEF0" OR "Author Keywords":"IDEF0" OR "Document Title":"business process model*" OR "Abstract":"business process model*" OR "Author Keywords":"business process model*" OR "Document Title":"UML" OR "Abstract":"UML" OR "Author Keywords":"UML" OR "Document Title":"SysML" OR "Abstract":"SysML" OR "Author Keywords":"SysML" OR "Document Title":"model-based systems engineering" OR "Abstract":"model-based systems engineering" OR "Author Keywords":"model-based systems engineering" OR "Document Title":"MBSE" OR "Abstract":"MBSE" OR "Author Keywords":"MBSE" OR "Document Title":"domain model*" OR "Abstract":"domain model*" OR "Author Keywords":"domain model*" OR "Document Title":"goal model*" OR "Abstract":"goal model*" OR "Author Keywords":"goal model*"))) NOT (("Document Title":"large language model*" OR "Abstract":"large language model*" OR "Author Keywords":"large language model*" OR "Document Title":"LLM" OR "Abstract":"LLM" OR "Author Keywords":"LLM" OR "Document Title":"LLMs" OR "Abstract":"LLMs" OR "Author Keywords":"LLMs" OR "Document Title":"generative AI" OR "Abstract":"generative AI" OR "Author Keywords":"generative AI" OR "Document Title":"generative artificial intelligence" OR "Abstract":"generative artificial intelligence" OR "Author Keywords":"generative artificial intelligence" OR "Document Title":"AI-assisted" OR "Abstract":"AI-assisted" OR "Author Keywords":"AI-assisted" OR "Document Title":"AI assistant" OR "Abstract":"AI assistant" OR "Author Keywords":"AI assistant" OR "Document Title":"coding assistant" OR "Abstract":"coding assistant" OR "Author Keywords":"coding assistant" OR "Document Title":"AI agent" OR "Abstract":"AI agent" OR "Author Keywords":"AI agent" OR "Document Title":"agentic" OR "Abstract":"agentic" OR "Author Keywords":"agentic" OR "Document Title":"GitHub Copilot" OR "Abstract":"GitHub Copilot" OR "Author Keywords":"GitHub Copilot" OR "Document Title":"ChatGPT" OR "Abstract":"ChatGPT" OR "Author Keywords":"ChatGPT") AND ((("Document Title":"software development" OR "Abstract":"software development" OR "Author Keywords":"software development" OR "Document Title":"software engineering" OR "Abstract":"software engineering" OR "Author Keywords":"software engineering") AND ("Document Title":"spec-driven" OR "Abstract":"spec-driven" OR "Author Keywords":"spec-driven" OR "Document Title":"specification-driven" OR "Abstract":"specification-driven" OR "Author Keywords":"specification-driven" OR "Document Title":"specification-based" OR "Abstract":"specification-based" OR "Author Keywords":"specification-based" OR "Document Title":"development process" OR "Abstract":"development process" OR "Author Keywords":"development process" OR "Document Title":"development method" OR "Abstract":"development method" OR "Author Keywords":"development method" OR "Document Title":"development methodology" OR "Abstract":"development methodology" OR "Author Keywords":"development methodology" OR "Document Title":"process model" OR "Abstract":"process model" OR "Author Keywords":"process model" OR "Document Title":"software lifecycle" OR "Abstract":"software lifecycle" OR "Author Keywords":"software lifecycle" OR "Document Title":"software life cycle" OR "Abstract":"software life cycle" OR "Author Keywords":"software life cycle" OR "Document Title":"SDLC" OR "Abstract":"SDLC" OR "Author Keywords":"SDLC")) OR ("Document Title":"software architecture" OR "Abstract":"software architecture" OR "Author Keywords":"software architecture" OR "Document Title":"architecture description" OR "Abstract":"architecture description" OR "Author Keywords":"architecture description" OR "Document Title":"architectural decision" OR "Abstract":"architectural decision" OR "Author Keywords":"architectural decision" OR "Document Title":"architecture decision record" OR "Abstract":"architecture decision record" OR "Author Keywords":"architecture decision record" OR "Document Title":"ATAM" OR "Abstract":"ATAM" OR "Author Keywords":"ATAM" OR "Document Title":"architecture evaluation" OR "Abstract":"architecture evaluation" OR "Author Keywords":"architecture evaluation" OR "Document Title":"42010" OR "Abstract":"42010" OR "Author Keywords":"42010") OR ("Document Title":"requirements engineering" OR "Abstract":"requirements engineering" OR "Author Keywords":"requirements engineering" OR "Document Title":"requirements elicitation" OR "Abstract":"requirements elicitation" OR "Author Keywords":"requirements elicitation" OR "Document Title":"requirements specification" OR "Abstract":"requirements specification" OR "Author Keywords":"requirements specification" OR "Document Title":"requirements traceability" OR "Abstract":"requirements traceability" OR "Author Keywords":"requirements traceability" OR "Document Title":"traceability link" OR "Abstract":"traceability link" OR "Author Keywords":"traceability link") OR (("Document Title":"software engineering" OR "Abstract":"software engineering" OR "Author Keywords":"software engineering" OR "Document Title":"software development" OR "Abstract":"software development" OR "Author Keywords":"software development") AND ("Document Title":"human-in-the-loop" OR "Abstract":"human-in-the-loop" OR "Author Keywords":"human-in-the-loop" OR "Document Title":"human oversight" OR "Abstract":"human oversight" OR "Author Keywords":"human oversight" OR "Document Title":"human-AI collaboration" OR "Abstract":"human-AI collaboration" OR "Author Keywords":"human-AI collaboration" OR "Document Title":"human decision" OR "Abstract":"human decision" OR "Author Keywords":"human decision" OR "Document Title":"human approval" OR "Abstract":"human approval" OR "Author Keywords":"human approval" OR "Document Title":"accountability" OR "Abstract":"accountability" OR "Author Keywords":"accountability" OR "Document Title":"governance" OR "Abstract":"governance" OR "Author Keywords":"governance")))))
```

**Lacuna** (4)
```
(("Document Title":"large language model*" OR "Abstract":"large language model*" OR "Author Keywords":"large language model*" OR "Document Title":"LLM" OR "Abstract":"LLM" OR "Author Keywords":"LLM" OR "Document Title":"LLMs" OR "Abstract":"LLMs" OR "Author Keywords":"LLMs" OR "Document Title":"generative AI" OR "Abstract":"generative AI" OR "Author Keywords":"generative AI" OR "Document Title":"generative artificial intelligence" OR "Abstract":"generative artificial intelligence" OR "Author Keywords":"generative artificial intelligence" OR "Document Title":"AI-assisted" OR "Abstract":"AI-assisted" OR "Author Keywords":"AI-assisted" OR "Document Title":"AI assistant" OR "Abstract":"AI assistant" OR "Author Keywords":"AI assistant" OR "Document Title":"coding assistant" OR "Abstract":"coding assistant" OR "Author Keywords":"coding assistant" OR "Document Title":"AI agent" OR "Abstract":"AI agent" OR "Author Keywords":"AI agent" OR "Document Title":"agentic" OR "Abstract":"agentic" OR "Author Keywords":"agentic" OR "Document Title":"GitHub Copilot" OR "Abstract":"GitHub Copilot" OR "Author Keywords":"GitHub Copilot" OR "Document Title":"ChatGPT" OR "Abstract":"ChatGPT" OR "Author Keywords":"ChatGPT") AND ("Document Title":"BABOK" OR "Abstract":"BABOK" OR "Author Keywords":"BABOK" OR "Document Title":"SWEBOK" OR "Abstract":"SWEBOK" OR "Author Keywords":"SWEBOK" OR "Document Title":"SEBoK" OR "Abstract":"SEBoK" OR "Author Keywords":"SEBoK" OR "Document Title":"business analysis body of knowledge" OR "Abstract":"business analysis body of knowledge" OR "Author Keywords":"business analysis body of knowledge" OR "Document Title":"software engineering body of knowledge" OR "Abstract":"software engineering body of knowledge" OR "Author Keywords":"software engineering body of knowledge" OR "Document Title":"systems engineering body of knowledge" OR "Abstract":"systems engineering body of knowledge" OR "Author Keywords":"systems engineering body of knowledge"))
```

### 3.4 ACM Digital Library

Pesquisa avançada no campo **Abstract**; AfterYear=2020, BeforeYear=2026; escopo *ACM Full-Text Collection*.

**S1** (90)
```
("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("software development" OR "software engineering") AND ("spec-driven" OR "specification-driven" OR "specification-based" OR "development process" OR "development method*" OR "development methodology" OR "process model" OR "software lifecycle" OR "software life cycle" OR "SDLC")
```

**S2** (26)
```
("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("software architecture" OR "architecture description" OR "architectural decision*" OR "architecture decision record*" OR "ATAM" OR "architecture evaluation" OR "42010")
```

**S3** (65)
```
("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("requirements engineering" OR "requirements elicitation" OR "requirements specification" OR "requirements traceability" OR "traceability link*")
```

**S4** (80)
```
("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("software engineering" OR "software development") AND ("human-in-the-loop" OR "human oversight" OR "human-AI collaboration" OR "human decision*" OR "human approval" OR "accountability" OR "governance")
```

**União S1–S4** (242)
```
("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ((("software development" OR "software engineering") AND ("spec-driven" OR "specification-driven" OR "specification-based" OR "development process" OR "development method*" OR "development methodology" OR "process model" OR "software lifecycle" OR "software life cycle" OR "SDLC")) OR ("software architecture" OR "architecture description" OR "architectural decision*" OR "architecture decision record*" OR "ATAM" OR "architecture evaluation" OR "42010") OR ("requirements engineering" OR "requirements elicitation" OR "requirements specification" OR "requirements traceability" OR "traceability link*") OR (("software engineering" OR "software development") AND ("human-in-the-loop" OR "human oversight" OR "human-AI collaboration" OR "human decision*" OR "human approval" OR "accountability" OR "governance")))
```

**S5a** (15)
```
("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("BABOK" OR "SWEBOK" OR "SEBoK" OR "business analysis body of knowledge" OR "software engineering body of knowledge" OR "systems engineering body of knowledge" OR "business analysis" OR "systems engineering")
```

**S5b** (74)
```
("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("BPMN" OR "IDEF0" OR "business process model*" OR "UML" OR "SysML" OR "model-based systems engineering" OR "MBSE" OR "domain model*" OR "goal model*")
```

**Novos do S5** (76, exportados)
```
(("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND (("BABOK" OR "SWEBOK" OR "SEBoK" OR "business analysis body of knowledge" OR "software engineering body of knowledge" OR "systems engineering body of knowledge" OR "business analysis" OR "systems engineering") OR ("BPMN" OR "IDEF0" OR "business process model*" OR "UML" OR "SysML" OR "model-based systems engineering" OR "MBSE" OR "domain model*" OR "goal model*"))) NOT (("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ((("software development" OR "software engineering") AND ("spec-driven" OR "specification-driven" OR "specification-based" OR "development process" OR "development method*" OR "development methodology" OR "process model" OR "software lifecycle" OR "software life cycle" OR "SDLC")) OR ("software architecture" OR "architecture description" OR "architectural decision*" OR "architecture decision record*" OR "ATAM" OR "architecture evaluation" OR "42010") OR ("requirements engineering" OR "requirements elicitation" OR "requirements specification" OR "requirements traceability" OR "traceability link*") OR (("software engineering" OR "software development") AND ("human-in-the-loop" OR "human oversight" OR "human-AI collaboration" OR "human decision*" OR "human approval" OR "accountability" OR "governance"))))
```

**Lacuna** (0)
```
("large language model*" OR "LLM" OR "LLMs" OR "generative AI" OR "generative artificial intelligence" OR "AI-assisted" OR "AI assistant*" OR "coding assistant*" OR "AI agent*" OR "agentic" OR "GitHub Copilot" OR "ChatGPT") AND ("BABOK" OR "SWEBOK" OR "SEBoK" OR "business analysis body of knowledge" OR "software engineering body of knowledge" OR "systems engineering body of knowledge")
```

## 4. Arquivos exportados (pasta Downloads)

| Base | Arquivo | Registros | Usar? |
|---|---|---:|---|
| Web of Science | `savedrecs.ris` (#5, 1–1000) | 1.000 | ✅ |
| Web of Science | `savedrecs (1).ris` (#5, 1001–1034) | 34 | ✅ |
| Web of Science | `savedrecs (2).ris` (#10, 667 registros) | 667 | ❌ descartar (S5a com ruído) |
| Web of Science | `savedrecs (3).ris` (#13, 544 registros) | 544 | ✅ |
| Scopus | `daiae_scopus_2401.ris` / `.csv` | 2.401 | ✅ |
| Scopus | `daiae_S5_scopus_1045.ris` / `.csv` | 1.045 | ❌ descartar (S5a com ruído) |
| Scopus | `daiae_S5_scopus_860.ris` / `.csv` | 860 | ✅ |
| IEEE Xplore | `daiae_ieee_1257.ris` / `.csv` | 1.257 | ❌ descartar (All Metadata) |
| IEEE Xplore | `daiae_ieee_TAK_780.ris` / `.csv` | 780 | ✅ |
| IEEE Xplore | `daiae_S5_ieee_544.ris` / `.csv` | 544 | ✅ |
| ACM DL | `daiae_acm_238.ris` / `.csv` | 238 | ✅ |
| ACM DL | `daiae_S5_acm_76.ris` / `.csv` | 76 | ✅ |

Os nomes `savedrecs (n).ris` dependem da ordem em que o navegador salvou os arquivos; confira pelo número de registros. O Scopus exige conta Elsevier pessoal para o botão de export, então os arquivos do Scopus, do IEEE e da ACM foram montados a partir das respostas da própria busca (título, autores, fonte, ano, DOI, resumo; no Scopus, até 5 autores + et al.). Os CSVs trazem a coluna `score_daiae`, uma ordenação automática por termos no título e resumo, que serve para priorizar a leitura, não para incluir ou excluir.

## 5. Limitações e próximos passos

- **Deduplicação entre bases:** importar os RIS marcados ✅ no Rayyan ou no Zotero e deduplicar por DOI e título antes da triagem.
- **ACM só no Abstract:** contagens menores que nas outras bases.
- **Ruído conhecido no S5:** `"systems engineering"` também traz engenharia de processos químicos e de energia; `"domain model*"` traz alguns trabalhos de aprendizado de máquina multidomínio. Saem na triagem por título e resumo.
- **Eixo ainda não buscado:** educação (PBL/Inteli).
