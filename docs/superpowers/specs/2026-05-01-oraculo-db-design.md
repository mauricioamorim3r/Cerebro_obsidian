# Oráculo DB — Design Spec

**Date:** 2026-05-01  
**Domain:** Regulatory knowledge base — measurement systems (oil, gas, water)  
**Platform:** Obsidian vault + Claude Code (LLM Wiki pattern)

---

## 1. Purpose

Persistent, compounding wiki for ~200 regulatory norms (ANP, ABNT, ISO, AGA, API, OIML, ASTM, IEC, ILAC, INMETRO). Organized around measurement systems, not issuing bodies. Claude maintains the wiki; user curates sources and asks questions.

Primary use cases:
- Quick lookup: "qual norma rege calibração de coriolis em medição fiscal de gás?"
- Comparative analysis: "quais normas conflitam sobre incerteza para medição de óleo?"
- Requirement traceability: "todos os requisitos de rastreabilidade para medidores ultrassônicos"
- Equipment management: calibration expiry tracking, non-conformance records

The requirement is the core unit of knowledge. Norms are containers; requirements are the actionable content.

---

## 2. Directory Structure

Vault root is flat — no subdirectory wrapper. The Obsidian vault IS `ORACULO_OB/oraculo/` (no accent, ASCII-safe for scripts, Git, and Claude Code).

> Note: existing vault folder is `oráculo/` (with accent). Rename to `oraculo/` before scaffold.

```
ORACULO_OB/
├── CLAUDE.md                        ← LLM operating schema (auto-loaded by Claude Code)
└── oraculo/                         ← Obsidian vault root (ASCII, no accent)
    ├── 00 - Entrada/                ← staging: new sources before processing
    ├── 01 - Fontes Brutas/          ← immutable raw sources, never modified by LLM
    │   ├── ANP/
    │   ├── ABNT/
    │   ├── ISO/
    │   ├── AGA/
    │   ├── API/
    │   ├── OIML/
    │   ├── ASTM/
    │   ├── IEC/
    │   ├── ILAC/
    │   ├── INMETRO/
    │   └── Outros/
    ├── 02 - Wiki/                   ← LLM-maintained knowledge pages
    │   ├── Normas/
    │   ├── Requisitos/
    │   ├── Medidores/
    │   ├── Fluidos/
    │   ├── Tipos de Medicao/
    │   ├── Orgaos/
    │   ├── Ensaios e Calibracoes/
    │   ├── Incerteza/
    │   └── Sinteses/
    ├── 03 - Matrizes/               ← cross-reference tables (norma×medidor, norma×fluido)
    ├── 04 - Equipamentos/
    │   └── Instrumentos/            ← per-instrument metrological cards
    ├── 05 - Auditoria/              ← non-conformances, lint reports, decisions
    ├── 90 - Templates/              ← Obsidian templates (never modified by LLM)
    └── 99 - Sistema/
        ├── index.md                 ← master index + Dataview dashboards
        ├── vocabulario-controlado.md
        ├── regras-do-oraculo.md
        ├── glossario.md
        └── log.md                   ← append-only operation log
```

---

## 3. Controlled Vocabulary

All frontmatter values MUST use exact strings from this list. No free-form values except `temas` and `aplicavel_a`.

| Field | Allowed values |
|---|---|
| `fluidos` | `oleo`, `gas`, `agua`, `multifasico`, `condensado`, `glp`, `derivados` |
| `tipos_medicao` | `fiscal`, `apropriacao`, `alocacao`, `custodia`, `operacional`, `transferencia`, `controle-processo`, `laboratorio` |
| `medidores` | `coriolis`, `ultrassonico`, `placa-orificio`, `turbina`, `vortex`, `venturi`, `rotametro`, `magnetico`, `deslocamento-positivo`, `diferencial-pressao`, `nivel`, `temperatura`, `pressao`, `densidade`, `cromatografo`, `provador`, `tanque` |
| `orgao` | `ANP`, `ABNT`, `ISO`, `AGA`, `API`, `OIML`, `ASTM`, `IEC`, `ILAC`, `INMETRO` |
| `status` (norma) | `vigente`, `supersedada`, `retirada`, `em-revisao`, `desconhecido` |
| `natureza` (requisito) | `calibracao`, `verificacao`, `inspecao`, `instalacao`, `operacao`, `incerteza`, `erro-maximo`, `rastreabilidade`, `periodicidade`, `criterio-aceitacao`, `ensaio`, `amostragem`, `documentacao` |
| `criticidade` | `alta`, `media`, `baixa` |
| `idioma` | `pt-BR`, `en`, `ambos` |
| `confianca` | `alta`, `media`, `baixa` |
| `resultado_calibracao` | `aprovado`, `reprovado`, `condicional` |
| `situacao_metrologica` | `em-dia`, `vencida`, `pendente`, `interditado` |

**Distinção `apropriacao` vs `alocacao`:**
- `apropriacao`: termo preferencial para medição de produção/apropriação no contexto brasileiro (ANP, produção de campo)
- `alocacao`: usar somente quando o documento-fonte emprega "allocation" explicitamente (contexto internacional ou contratual)

**Spelling obrigatório:** `ultrassonico` (dois s). Nunca: `ultrasonico`, `ultrasonic`, `ultrassônico`.

---

## 4. Page Schemas

### 4.1 Norm page (`02 - Wiki/Normas/`)

```yaml
---
tipo: norma
id: AGA-7
titulo_pt: Medição de Gás por Medidores Ultrassônicos
titulo_en: Measurement of Gas by Ultrasonic Meters
orgao: AGA
codigo: AGA-7
ano: 2006
revisao: "2nd Ed"
status: vigente
idioma: en
fluidos:
  - gas
tipos_medicao:
  - fiscal
  - custodia
medidores:
  - ultrassonico
temas:
  - medicao-gas
  - incerteza
  - calibracao
  - fator-k
escopo: medicao-gas-natural
aplicabilidade: sistemas de medição de gás com medidores ultrassônicos
fonte_bruta: "[[AGA-7.pdf]]"
arquivo_original: AGA-7.pdf
data_ingestao: 2026-05-01
data_ultima_revisao: 2026-05-01
substitui: []
substituida_por: []
requisitos_extraidos: false
confianca_extracao: baixa
criticidade: alta
tags:
  - norma
---
```

### 4.2 Requirement page (`02 - Wiki/Requisitos/`)

```yaml
---
tipo: requisito
id: REQ-0001
titulo: Calibração de medidor ultrassônico para medição fiscal de gás
natureza: calibracao
normas:
  - "[[AGA-7]]"
orgao_origem:
  - AGA
item_normativo: "Section 6.2"
pagina: ""
transcricao_curta: ""
interpretacao: ""
fluidos:
  - gas
tipos_medicao:
  - fiscal
medidores:
  - ultrassonico
sistemas: []
aplicavel_a:
  - sistema-medicao-fiscal-gas
nao_aplicavel_a: []
condicao: ""
valor_limite: ""
unidade: ""
criterio_aceitacao: ""
periodicidade: ""
evidencia_requerida:
  - certificado de calibração rastreável ao INMETRO
risco_nao_conformidade: ""
criticidade: alta
status: ativo
confianca: baixa
extraido_por: ""
validado_por: ""
fonte_bruta: "[[AGA-7.pdf]]"
data_extracao: 2026-05-01
tags:
  - requisito
---
```

### 4.3 Instrument page (`04 - Equipamentos/Instrumentos/`)

```yaml
---
tipo: instrumento
tag: FT-101
descricao: Medidor ultrassônico de gás — linha de exportação
instalacao: P-XX
sistema_medicao: SMF-gas-exportacao
fluido: gas
tipo_medicao: fiscal
medidor_tipo: ultrassonico
fabricante: ""
modelo: ""
numero_serie: ""
faixa_medicao: ""
unidade: ""
ultima_calibracao: 2025-11-01
proxima_calibracao: 2026-11-01
periodicidade_meses: 12
erro_encontrado: ""
erro_maximo_permitido: ""
incerteza_expandida: ""
fator_k: ""
resultado_calibracao: aprovado
criterio_aceitacao: ""
situacao_metrologica: em-dia
certificado: "[[CERT-FT-101-2025-11-01.pdf]]"
normas_aplicaveis:
  - "[[AGA-7]]"
  - "[[OIML-R117]]"
status: ativo
tags:
  - instrumento
---
```

**Convenção de nomes de certificados:** `CERT-<TAG>-<AAAA-MM-DD>.pdf` e nota correspondente `CERT-<TAG>-<AAAA-MM-DD>.md`.

---

## 5. LLM Operating Schema (CLAUDE.md)

### 5.1 Ingest workflow

Triggered: user moves file to `00 - Entrada/` or `01 - Fontes Brutas/` and says "ingerir `<arquivo>`".

Steps (structure first, discussion after):
1. Confirm file location in `01 - Fontes Brutas/<orgao>/`
2. Create preliminary norm page in `02 - Wiki/Normas/` — fill all fields possible, mark `requisitos_extraidos: false`, `confianca_extracao: baixa`
3. Extract scope and applicability (`escopo`, `aplicabilidade`, `fluidos`, `tipos_medicao`, `medidores`)
4. Extract candidate requirements — create individual pages in `02 - Wiki/Requisitos/`, mark `confianca: baixa`
5. Flag ambiguous requirements (multiple interpretations, conditions unclear, conflicting with existing requirements)
6. Discuss flagged points with user — promote validated requirements to `confianca: media` or `alta`
7. Update related pages: `Medidores/`, `Fluidos/`, `Tipos de Medicao/`, `Orgaos/`
8. Set `requisitos_extraidos: true` on norm page after extraction complete
9. Update `99 - Sistema/index.md` entry
10. Append to `log.md`: `## [YYYY-MM-DD] ingest | <id> | <titulo>`

### 5.2 Query workflow

Triggered: user asks a technical question.

Steps:
1. Read `99 - Sistema/index.md` to identify relevant pages
2. Read identified norm and requirement pages
3. Synthesize answer with explicit citations: `norma | item normativo | arquivo | página`
4. Flag any conflicts found between norms during synthesis
5. Offer to save answer as new page in `02 - Wiki/Sinteses/` if non-trivial

### 5.3 Matrix workflow

Triggered: "gerar matriz norma×medidor" or "gerar matriz norma×fluido" or similar.

Steps:
1. Read all pages in `02 - Wiki/Normas/`
2. Build cross-reference markdown table
3. Save to `03 - Matrizes/<tipo>-<YYYY-MM-DD>.md`
4. Append to log: `## [YYYY-MM-DD] matrix | <tipo> | <arquivo>`

### 5.4 Lint workflow

Triggered: user says "lint" or "verificar saúde do oráculo". Also run automatically after each ingest.

Checks:
1. Pages in `02 - Wiki/` missing frontmatter
2. Required fields empty (`id`, `tipo`, `status`, `fonte_bruta`)
3. Values outside controlled vocabulary
4. Norm pages with `requisitos_extraidos: false` (ingested but not extracted)
5. Requirement pages with `normas: []` (no source)
6. Requirement pages with `item_normativo: ""` (no section reference)
7. Requirement pages with `aplicavel_a: []` (no applicability scope)
8. Requirement pages where two norms define conflicting limits on same `natureza` + `medidor` + `fluido`
9. Norm pages with `status: supersedada` still referenced as active in requirements
10. Instruments with `proxima_calibracao` < today (`situacao_metrologica` should be `vencida`)
11. Instruments with `proxima_calibracao` within 30 days (alert)
12. Pages in `02 - Wiki/` with no inbound links (orphans)
13. Broken internal links

Report saved to `05 - Auditoria/lint-<YYYY-MM-DD>.md`. Append to log.

Run lint when:
- New norm ingested
- New requirement created
- Controlled vocabulary changed
- Before any formal audit

---

## 6. Bilingual Conventions

- `titulo_pt` + `titulo_en` required on all norm pages
- Body text: PT-BR for summaries and extracted requirements
- `transcricao_curta`: verbatim quote from source in original language
- `interpretacao`: PT-BR paraphrase of the requirement
- Tags and frontmatter field values: always controlled vocabulary (no accents, lowercase, hyphens)

---

## 7. Log Format

`log.md` is append-only. Each entry:

```
## [YYYY-MM-DD] <operacao> | <id> | <descricao>
```

Operations: `ingest`, `query`, `matrix`, `lint`, `update`, `delete`

Parse last 10 entries: `grep "^## \[" log.md | tail -10`

---

## 8. Obsidian Plugins

Required (Community plugins):
- **Dataview** — dynamic queries across frontmatter
- **Templater** — template engine for new pages
- **Tasks** — calibration/action tracking
- **Linter** — enforce frontmatter consistency
- **Omnisearch** — full-text search across vault

Core plugins (enable in Settings → Core plugins):
- Properties, Templates, Backlinks, Graph view, Search, Page preview, Outgoing links, File recovery

Templater config: folder `90 - Templates`.

---

## 9. Index Structure (`99 - Sistema/index.md`)

Contains Dataview dashboards:

```dataview
TABLE orgao, codigo, ano, status, fluidos, medidores
FROM "02 - Wiki/Normas"
WHERE status = "vigente"
SORT orgao ASC, codigo ASC
```

```dataview
TABLE natureza, normas, medidores, fluidos, criticidade
FROM "02 - Wiki/Requisitos"
WHERE criticidade = "alta"
SORT natureza ASC
```

```dataview
TABLE tag, instalacao, medidor_tipo, proxima_calibracao
FROM "04 - Equipamentos/Instrumentos"
WHERE proxima_calibracao < date(today)
SORT proxima_calibracao ASC
```

```dataview
TABLE tag, instalacao, medidor_tipo, proxima_calibracao
FROM "04 - Equipamentos/Instrumentos"
WHERE proxima_calibracao >= date(today)
AND proxima_calibracao <= date(today) + dur(30 days)
SORT proxima_calibracao ASC
```

Links to: `vocabulario-controlado`, `regras-do-oraculo`, `glossario`, `03 - Matrizes/`

---

## 10. Implementation Phases

**Phase 1 — Scaffold**
- Rename vault folder `oráculo/` → `oraculo/`
- Create all directories per section 2
- Create `CLAUDE.md` at `ORACULO_OB/` root with full section 5 content
- Create system files: `index.md`, `vocabulario-controlado.md`, `regras-do-oraculo.md`, `glossario.md`, `log.md`
- Create all templates in `90 - Templates/`
- Install and configure Obsidian plugins

**Phase 2 — Pilot ingest (5 norms)**
- Ingest 1 ANP + 1 ABNT + 1 ISO + 1 AGA + 1 INMETRO
- Validate: cross-references correct, Dataview queries return results, lint passes clean
- Adjust `CLAUDE.md` based on real ingestion friction

**Phase 3 — Full ingest (~195 remaining norms)**
- Batch ingest with user supervision on ambiguous requirements
- Generate initial matrices: norma×medidor, norma×fluido, norma×tipo_medicao
- Run first full lint pass, save report to `05 - Auditoria/`

**Phase 4 — Equipment layer**
- Add real instruments to `04 - Equipamentos/Instrumentos/`
- Fill metrological fields from calibration certificates
- Verify calibration dashboards in `index.md` work correctly
