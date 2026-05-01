# Oráculo DB — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Scaffold the Oráculo DB — a persistent LLM-maintained wiki for ~200 regulatory norms about measurement systems (oil/gas/water), ready for Claude to ingest sources and answer technical questions.

**Architecture:** Obsidian vault at `ORACULO_OB/oraculo/` organized around measurement systems (fluidos, medidores, tipos_medicao). CLAUDE.md at project root holds LLM operating schema. Claude writes all wiki content; user curates sources.

**Tech Stack:** Obsidian (vault), Dataview plugin (queries), Templater plugin (page templates), Claude Code (LLM operator), Git (version control)

**Spec:** `docs/superpowers/specs/2026-05-01-oraculo-db-design.md`

---

## File Map

| File | Responsibility |
|---|---|
| `ORACULO_OB/CLAUDE.md` | LLM operating schema — workflows, vocabulary, rules |
| `oraculo/99 - Sistema/index.md` | Master dashboard with Dataview queries |
| `oraculo/99 - Sistema/vocabulario-controlado.md` | Canonical list of allowed field values |
| `oraculo/99 - Sistema/regras-do-oraculo.md` | Operational rules for maintaining quality |
| `oraculo/99 - Sistema/glossario.md` | Definitions of domain terms |
| `oraculo/99 - Sistema/log.md` | Append-only operation log |
| `oraculo/90 - Templates/template-norma.md` | Templater template for norm pages |
| `oraculo/90 - Templates/template-requisito.md` | Templater template for requirement pages |
| `oraculo/90 - Templates/template-instrumento.md` | Templater template for instrument cards |
| `oraculo/90 - Templates/template-medidor.md` | Templater template for meter type pages |
| `oraculo/90 - Templates/template-orgao.md` | Templater template for issuing body pages |
| `oraculo/90 - Templates/template-sintese.md` | Templater template for synthesis/analysis pages |

---

## Task 1: Rename vault folder and create directory structure

**Files:**
- Rename: `oraculo/oráculo/` → `oraculo/oraculo/`
- Create: all subdirectories per spec section 2

- [ ] **Step 1: Rename vault folder (remove accent)**

In Windows Explorer or PowerShell:
```powershell
Rename-Item "C:\Users\mauri\OneDrive\ORACULO_OB\oráculo" "oraculo"
```

Verify:
```powershell
Test-Path "C:\Users\mauri\OneDrive\ORACULO_OB\oraculo"
```
Expected: `True`

- [ ] **Step 2: Create all subdirectories**

```powershell
$base = "C:\Users\mauri\OneDrive\ORACULO_OB\oraculo"
$dirs = @(
  "00 - Entrada",
  "01 - Fontes Brutas\ANP",
  "01 - Fontes Brutas\ABNT",
  "01 - Fontes Brutas\ISO",
  "01 - Fontes Brutas\AGA",
  "01 - Fontes Brutas\API",
  "01 - Fontes Brutas\OIML",
  "01 - Fontes Brutas\ASTM",
  "01 - Fontes Brutas\IEC",
  "01 - Fontes Brutas\ILAC",
  "01 - Fontes Brutas\INMETRO",
  "01 - Fontes Brutas\Outros",
  "02 - Wiki\Normas",
  "02 - Wiki\Requisitos",
  "02 - Wiki\Medidores",
  "02 - Wiki\Fluidos",
  "02 - Wiki\Tipos de Medicao",
  "02 - Wiki\Orgaos",
  "02 - Wiki\Ensaios e Calibracoes",
  "02 - Wiki\Incerteza",
  "02 - Wiki\Sinteses",
  "03 - Matrizes",
  "04 - Equipamentos\Instrumentos",
  "05 - Auditoria",
  "90 - Templates",
  "99 - Sistema"
)
foreach ($d in $dirs) { New-Item -ItemType Directory -Force -Path "$base\$d" | Out-Null }
Write-Host "Done"
```
Expected: `Done`

- [ ] **Step 3: Delete default Obsidian welcome file**

```powershell
Remove-Item "C:\Users\mauri\OneDrive\ORACULO_OB\oraculo\Bem-vindo.md" -ErrorAction SilentlyContinue
```

- [ ] **Step 4: Verify structure**

```powershell
Get-ChildItem "C:\Users\mauri\OneDrive\ORACULO_OB\oraculo" -Directory | Select-Object Name
```
Expected output includes: `00 - Entrada`, `01 - Fontes Brutas`, `02 - Wiki`, `03 - Matrizes`, `04 - Equipamentos`, `05 - Auditoria`, `90 - Templates`, `99 - Sistema`

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "scaffold: create oraculo vault directory structure"
```

---

## Task 2: Create CLAUDE.md — LLM operating schema

**Files:**
- Create: `ORACULO_OB/CLAUDE.md`

- [ ] **Step 1: Create CLAUDE.md at project root**

Create `C:\Users\mauri\OneDrive\ORACULO_OB\CLAUDE.md` with this content:

```markdown
# Oráculo DB — LLM Operating Schema

Você é o operador do Oráculo DB: uma wiki normativa persistente sobre sistemas de medição
(óleo, gás, água). Você escreve e mantém todo o conteúdo da wiki. O usuário cuida das fontes
e faz as perguntas.

## Estrutura do vault

```
oraculo/
  00 - Entrada/          ← fontes novas aguardando ingestão
  01 - Fontes Brutas/    ← imutável; nunca modifique
  02 - Wiki/             ← você escreve e mantém tudo aqui
  03 - Matrizes/         ← tabelas cruzadas que você gera
  04 - Equipamentos/     ← fichas de instrumentos com calibração
  05 - Auditoria/        ← relatórios de lint e não conformidades
  90 - Templates/        ← templates Obsidian; nunca modifique
  99 - Sistema/          ← index, vocab, regras, log
```

## Vocabulário controlado

Use SOMENTE estes valores em frontmatter. Nunca invente novos sem atualizar vocabulario-controlado.md.

fluidos: oleo | gas | agua | multifasico | condensado | glp | derivados
tipos_medicao: fiscal | apropriacao | alocacao | custodia | operacional | transferencia | controle-processo | laboratorio
medidores: coriolis | ultrassonico | placa-orificio | turbina | vortex | venturi | rotametro | magnetico | deslocamento-positivo | diferencial-pressao | nivel | temperatura | pressao | densidade | cromatografo | provador | tanque
orgao: ANP | ABNT | ISO | AGA | API | OIML | ASTM | IEC | ILAC | INMETRO
status (norma): vigente | supersedada | retirada | em-revisao | desconhecido
natureza (requisito): calibracao | verificacao | inspecao | instalacao | operacao | incerteza | erro-maximo | rastreabilidade | periodicidade | criterio-aceitacao | ensaio | amostragem | documentacao
criticidade: alta | media | baixa
confianca: alta | media | baixa
resultado_calibracao: aprovado | reprovado | condicional
situacao_metrologica: em-dia | vencida | pendente | interditado

Spelling obrigatório: ultrassonico (dois s). Nunca: ultrasonico, ultrasonic, ultrassônico.
apropriacao = produção brasileira (ANP). alocacao = somente quando fonte usa "allocation" explicitamente.

## WORKFLOW: Ingestão

Disparado quando usuário diz "ingerir <arquivo>" ou move arquivo para 00 - Entrada/.

1. Confirmar localização em 01 - Fontes Brutas/<orgao>/
2. Criar ficha preliminar da norma em 02 - Wiki/Normas/ — preencher todos os campos possíveis
   Marcar: requisitos_extraidos: false | confianca_extracao: baixa
3. Extrair escopo e aplicabilidade (escopo, aplicabilidade, fluidos, tipos_medicao, medidores)
4. Extrair requisitos candidatos — criar páginas individuais em 02 - Wiki/Requisitos/
   Marcar: confianca: baixa em todos
5. Sinalizar requisitos ambíguos (múltiplas interpretações, condições não claras, conflito com existentes)
6. Discutir pontos sinalizados com usuário — promover validados para confianca: media ou alta
7. Atualizar páginas relacionadas: Medidores/, Fluidos/, Tipos de Medicao/, Orgaos/
8. Marcar norma: requisitos_extraidos: true
9. Atualizar 99 - Sistema/index.md
10. Adicionar ao log: ## [YYYY-MM-DD] ingest | <id> | <titulo>
11. Rodar lint automaticamente

## WORKFLOW: Query

Disparado quando usuário faz pergunta técnica.

1. Ler 99 - Sistema/index.md para identificar páginas relevantes
2. Ler páginas identificadas (normas e requisitos)
3. Sintetizar resposta com citações explícitas: norma | item normativo | arquivo | página
4. Sinalizar conflitos encontrados entre normas
5. Oferecer salvar resposta em 02 - Wiki/Sinteses/ se não trivial

## WORKFLOW: Matriz

Disparado: "gerar matriz norma×medidor" / "gerar matriz norma×fluido" / similar.

1. Ler todas as páginas em 02 - Wiki/Normas/
2. Construir tabela markdown cruzada
3. Salvar em 03 - Matrizes/<tipo>-<YYYY-MM-DD>.md
4. Adicionar ao log: ## [YYYY-MM-DD] matrix | <tipo> | <arquivo>

## WORKFLOW: Lint

Disparado: "lint" / "verificar saúde do oráculo". Rodar também após cada ingestão.

Verificar:
1. Páginas em 02 - Wiki/ sem frontmatter
2. Campos obrigatórios vazios: id, tipo, status, fonte_bruta
3. Valores fora do vocabulário controlado
4. Normas com requisitos_extraidos: false
5. Requisitos com normas: []
6. Requisitos com item_normativo: ""
7. Requisitos com aplicavel_a: []
8. Dois requisitos com limites conflitantes sobre mesmo natureza+medidor+fluido
9. Normas com status: supersedada ainda referenciadas como ativas em requisitos
10. Instrumentos com proxima_calibracao < hoje
11. Instrumentos com proxima_calibracao dentro de 30 dias (alerta)
12. Páginas em 02 - Wiki/ sem links de entrada (órfãs)
13. Links internos quebrados

Salvar relatório em 05 - Auditoria/lint-<YYYY-MM-DD>.md
Adicionar ao log: ## [YYYY-MM-DD] lint | <resumo>

Rodar lint quando: nova norma ingerida | novo requisito criado | vocab alterado | antes de auditoria

## Regras de qualidade

- Toda afirmação técnica cita: norma + item/seção + arquivo + página
- PDF bruto ≠ conhecimento validado. Conhecimento validado = Normas + Requisitos + Sinteses + Matrizes
- Quando duas normas conflitarem: registrar conflito, indicar escopo de cada, NÃO escolher automaticamente
- Nenhuma norma fica sem status
- Todo arquivo em 02 - Wiki/ tem frontmatter completo
- confianca: baixa até usuário validar; media após revisão parcial; alta após validação explícita

## Convenções bilíngues

- titulo_pt + titulo_en obrigatórios em normas
- Corpo do texto: PT-BR para resumos e requisitos extraídos
- transcricao_curta: citação verbatim na língua original
- interpretacao: paráfrase em PT-BR
- Tags e valores de frontmatter: vocabulário controlado (sem acento, minúsculo, hifens)

## Log

log.md é append-only. Formato de cada entrada:
## [YYYY-MM-DD] <operacao> | <id> | <descricao>
Operações: ingest | query | matrix | lint | update | delete
Parse últimas 10: grep "^## \[" log.md | tail -10
```

- [ ] **Step 2: Verify file exists**

```powershell
Test-Path "C:\Users\mauri\OneDrive\ORACULO_OB\CLAUDE.md"
```
Expected: `True`

- [ ] **Step 3: Commit**

```bash
git add CLAUDE.md
git commit -m "feat: add CLAUDE.md LLM operating schema"
```

---

## Task 3: Create system files

**Files:**
- Create: `oraculo/99 - Sistema/vocabulario-controlado.md`
- Create: `oraculo/99 - Sistema/regras-do-oraculo.md`
- Create: `oraculo/99 - Sistema/glossario.md`
- Create: `oraculo/99 - Sistema/log.md`
- Create: `oraculo/99 - Sistema/index.md`

- [ ] **Step 1: Create vocabulario-controlado.md**

Create `C:\Users\mauri\OneDrive\ORACULO_OB\oraculo\99 - Sistema\vocabulario-controlado.md`:

```markdown
---
tipo: sistema
tags:
  - sistema
  - vocabulario
---

# Vocabulário Controlado

Estes são os valores permitidos em frontmatter. Qualquer valor fora desta lista é um erro.
Atualize este arquivo e CLAUDE.md sempre que adicionar novos valores.

## fluidos
- oleo
- gas
- agua
- multifasico
- condensado
- glp
- derivados

## tipos_medicao
- fiscal
- apropriacao
- alocacao
- custodia
- operacional
- transferencia
- controle-processo
- laboratorio

**Distinção apropriacao vs alocacao:**
- `apropriacao`: medição de produção/apropriação no contexto brasileiro (ANP, campo)
- `alocacao`: usar somente quando o documento-fonte emprega "allocation" explicitamente

## medidores
- coriolis
- ultrassonico
- placa-orificio
- turbina
- vortex
- venturi
- rotametro
- magnetico
- deslocamento-positivo
- diferencial-pressao
- nivel
- temperatura
- pressao
- densidade
- cromatografo
- provador
- tanque

**Spelling obrigatório:** `ultrassonico` (dois s). Nunca: ultrasonico, ultrasonic, ultrassônico.

## orgao
- ANP
- ABNT
- ISO
- AGA
- API
- OIML
- ASTM
- IEC
- ILAC
- INMETRO

## status (norma)
- vigente
- supersedada
- retirada
- em-revisao
- desconhecido

## natureza (requisito)
- calibracao
- verificacao
- inspecao
- instalacao
- operacao
- incerteza
- erro-maximo
- rastreabilidade
- periodicidade
- criterio-aceitacao
- ensaio
- amostragem
- documentacao

## criticidade
- alta
- media
- baixa

## confianca
- alta
- media
- baixa

## resultado_calibracao
- aprovado
- reprovado
- condicional

## situacao_metrologica
- em-dia
- vencida
- pendente
- interditado
```

- [ ] **Step 2: Create regras-do-oraculo.md**

Create `C:\Users\mauri\OneDrive\ORACULO_OB\oraculo\99 - Sistema\regras-do-oraculo.md`:

```markdown
---
tipo: sistema
tags:
  - sistema
  - regras
---

# Regras do Oráculo

## 1. Rastreabilidade obrigatória

Toda afirmação técnica aponta para:
- norma (link interno)
- item/seção da norma
- arquivo bruto (link)
- página, quando possível

## 2. Separação fonte × conhecimento

PDF bruto em `01 - Fontes Brutas/` não é conhecimento validado.

Conhecimento validado existe em:
- `02 - Wiki/Normas/`
- `02 - Wiki/Requisitos/`
- `02 - Wiki/Sinteses/`
- `03 - Matrizes/`

## 3. Linguagem dos requisitos

Cada requisito preserva:
- valor limite (`valor_limite` + `unidade`)
- condição de aplicação (`condicao`)
- exceções (`nao_aplicavel_a`)
- critério de aceitação (`criterio_aceitacao`)
- evidência exigida (`evidencia_requerida`)

## 4. Conflitos normativos

Quando duas normas disserem coisas diferentes:
- NÃO escolher automaticamente uma
- Registrar conflito (`05 - Auditoria/`)
- Indicar o escopo de cada norma
- Indicar precedência somente se houver base documental

## 5. Confiança dos requisitos

- `confianca: baixa` — extraído mas não revisado pelo usuário
- `confianca: media` — revisado parcialmente
- `confianca: alta` — validado explicitamente pelo usuário

Nunca usar requisito com confianca: baixa como base definitiva de auditoria.

## 6. Status obrigatório

Nenhuma norma fica com `status: desconhecido` após ingestão completa.
Pesquisar status atual antes de marcar desconhecido.

## 7. Propriedades obrigatórias

Todo arquivo em `02 - Wiki/` tem frontmatter com no mínimo:
`tipo`, `id`, `status`, `fonte_bruta`, `data_ingestao`

## 8. Operações de manutenção

Lint roda:
- após cada ingestão
- quando vocabulário controlado é alterado
- antes de qualquer auditoria formal

Ver [[CLAUDE.md]] para workflows completos.
```

- [ ] **Step 3: Create glossario.md**

Create `C:\Users\mauri\OneDrive\ORACULO_OB\oraculo\99 - Sistema\glossario.md`:

```markdown
---
tipo: sistema
tags:
  - sistema
  - glossario
---

# Glossário

## Medição fiscal
Medição com fins de faturamento, royalties ou tributos. Sujeita a regulamentação ANP.
Sinônimos: medição para efeito de faturamento, fiscal metering.

## Medição de apropriação
Medição para determinação da produção de poço ou campo, usada na gestão da produção.
Contexto: ANP, campos de petróleo e gás.

## Alocação (allocation)
Distribuição proporcional de volumes medidos no ponto central para os pontos individuais.
Usar somente quando o documento-fonte emprega "allocation" explicitamente.

## Medição de custódia (custody transfer)
Transferência de propriedade do fluido entre partes. Alta exigência metrológica.

## Incerteza de medição
Parâmetro associado ao resultado de uma medição que caracteriza a dispersão dos valores
atribuíveis ao mensurando. Definição: JCGM 100:2008 (GUM).

## Rastreabilidade metrológica
Propriedade do resultado de uma medição pela qual o resultado pode ser relacionado a uma
referência por meio de uma cadeia ininterrupta de calibrações documentadas.

## Erro máximo permitido (EMP)
Valor extremo do erro de medição, com respeito a um valor de referência conhecido,
permitido pelas especificações ou regulamentos para uma determinada medição.
Sinônimo: maximum permissible error (MPE).

## Fator K
Fator de correção ou número de pulsos por unidade de volume em medidores de vazão.
Contexto: medidores de turbina e ultrassônicos.

## Provador (prover)
Dispositivo de referência usado para calibrar medidores de vazão in situ.
Tipos: pipe prover, compact prover, master meter.

## OIML
Organisation Internationale de Métrologie Légale. Emite recomendações (R) e documentos (D)
para metrologia legal.

## ILAC
International Laboratory Accreditation Cooperation. Rede internacional de acreditação
de laboratórios de calibração e ensaio.
```

- [ ] **Step 4: Create log.md**

Create `C:\Users\mauri\OneDrive\ORACULO_OB\oraculo\99 - Sistema\log.md`:

```markdown
# Log do Oráculo

Arquivo append-only. Cada entrada: `## [YYYY-MM-DD] <operacao> | <id> | <descricao>`

Operações: `ingest` | `query` | `matrix` | `lint` | `update` | `delete`

Parse últimas 10: `grep "^## \[" log.md | tail -10`

---

## [2026-05-01] init | oraculo-db | Vault scaffolded — estrutura criada, pronto para ingestão
```

- [ ] **Step 5: Create index.md**

Create `C:\Users\mauri\OneDrive\ORACULO_OB\oraculo\99 - Sistema\index.md`:

````markdown
---
tipo: sistema
tags:
  - sistema
  - index
---

# Oráculo de Medição — Index

## Normas vigentes

```dataview
TABLE orgao, codigo, ano, status, fluidos, medidores
FROM "02 - Wiki/Normas"
WHERE status = "vigente"
SORT orgao ASC, codigo ASC
```

## Normas não extraídas (pendentes)

```dataview
TABLE orgao, codigo, status, confianca_extracao
FROM "02 - Wiki/Normas"
WHERE requisitos_extraidos = false
SORT orgao ASC
```

## Requisitos críticos (alta criticidade)

```dataview
TABLE natureza, normas, medidores, fluidos, confianca
FROM "02 - Wiki/Requisitos"
WHERE criticidade = "alta"
SORT natureza ASC
```

## Calibrações vencidas

```dataview
TABLE tag, instalacao, medidor_tipo, proxima_calibracao, situacao_metrologica
FROM "04 - Equipamentos/Instrumentos"
WHERE proxima_calibracao < date(today)
SORT proxima_calibracao ASC
```

## Calibrações próximas (30 dias)

```dataview
TABLE tag, instalacao, medidor_tipo, proxima_calibracao
FROM "04 - Equipamentos/Instrumentos"
WHERE proxima_calibracao >= date(today)
AND proxima_calibracao <= date(today) + dur(30 days)
SORT proxima_calibracao ASC
```

## Normas supersedadas ainda referenciadas

```dataview
TABLE orgao, codigo, status, substituida_por
FROM "02 - Wiki/Normas"
WHERE status = "supersedada"
SORT orgao ASC
```

---

## Navegação

- [[vocabulario-controlado]] — valores permitidos em frontmatter
- [[regras-do-oraculo]] — regras operacionais de qualidade
- [[glossario]] — definições de termos do domínio
- [[log]] — histórico de operações

### Matrizes
- `03 - Matrizes/` — tabelas norma×medidor, norma×fluido (geradas sob demanda)

### Órgãos
- `02 - Wiki/Orgaos/` — uma página por órgão normativo
````

- [ ] **Step 6: Commit**

```bash
git add "oraculo/99 - Sistema/"
git commit -m "feat: add system files (index, vocab, rules, glossary, log)"
```

---

## Task 4: Create Obsidian templates

**Files:**
- Create: `oraculo/90 - Templates/template-norma.md`
- Create: `oraculo/90 - Templates/template-requisito.md`
- Create: `oraculo/90 - Templates/template-instrumento.md`
- Create: `oraculo/90 - Templates/template-medidor.md`
- Create: `oraculo/90 - Templates/template-orgao.md`
- Create: `oraculo/90 - Templates/template-sintese.md`

- [ ] **Step 1: Create template-norma.md**

Create `C:\Users\mauri\OneDrive\ORACULO_OB\oraculo\90 - Templates\template-norma.md`:

```markdown
---
tipo: norma
id: 
titulo_pt: 
titulo_en: 
orgao: 
codigo: 
ano: 
revisao: 
status: vigente
idioma: 
fluidos: []
tipos_medicao: []
medidores: []
temas: []
escopo: 
aplicabilidade: 
fonte_bruta: 
arquivo_original: 
data_ingestao: <% tp.date.now("YYYY-MM-DD") %>
data_ultima_revisao: <% tp.date.now("YYYY-MM-DD") %>
substitui: []
substituida_por: []
requisitos_extraidos: false
confianca_extracao: baixa
criticidade: 
tags:
  - norma
---

# <% tp.file.title %>

## 1. Identificação

| Campo | Valor |
|---|---|
| Órgão | |
| Código | |
| Ano | |
| Revisão | |
| Status | |
| Idioma | |

## 2. Escopo

## 3. Aplicabilidade

**Fluidos:**
**Tipos de medição:**
**Medidores:**
**Instalações:**

## 4. Resumo técnico

## 5. Requisitos extraídos

```dataview
TABLE id, natureza, medidores, tipos_medicao, criticidade, confianca
FROM "02 - Wiki/Requisitos"
WHERE contains(normas, this.file.link)
SORT criticidade DESC
```

## 6. Normas relacionadas

## 7. Pontos de atenção

## 8. Histórico

- Ingerida em: <% tp.date.now("YYYY-MM-DD") %>
```

- [ ] **Step 2: Create template-requisito.md**

Create `C:\Users\mauri\OneDrive\ORACULO_OB\oraculo\90 - Templates\template-requisito.md`:

```markdown
---
tipo: requisito
id: 
titulo: 
natureza: 
normas: []
orgao_origem: []
item_normativo: 
pagina: 
transcricao_curta: 
interpretacao: 
fluidos: []
tipos_medicao: []
medidores: []
sistemas: []
aplicavel_a: []
nao_aplicavel_a: []
condicao: 
valor_limite: 
unidade: 
criterio_aceitacao: 
periodicidade: 
evidencia_requerida: []
risco_nao_conformidade: 
criticidade: alta
status: ativo
confianca: baixa
extraido_por: 
validado_por: 
fonte_bruta: 
data_extracao: <% tp.date.now("YYYY-MM-DD") %>
tags:
  - requisito
---

# <% tp.file.title %>

## 1. Enunciado

**Transcrição (original):**
> 

**Interpretação (PT-BR):**

## 2. Fonte normativa

| Campo | Valor |
|---|---|
| Norma | |
| Item/Seção | |
| Página | |
| Arquivo bruto | |

## 3. Aplicabilidade

| Campo | Valor |
|---|---|
| Fluido | |
| Tipo de medição | |
| Medidor | |
| Sistema | |
| Condição de aplicação | |
| Não se aplica quando | |

## 4. Critério de aceitação

**Valor limite:**
**Unidade:**
**Critério:**

## 5. Evidência requerida

## 6. Risco de não conformidade

## 7. Requisitos relacionados

## 8. Conflitos ou lacunas
```

- [ ] **Step 3: Create template-instrumento.md**

Create `C:\Users\mauri\OneDrive\ORACULO_OB\oraculo\90 - Templates\template-instrumento.md`:

```markdown
---
tipo: instrumento
tag: 
descricao: 
instalacao: 
sistema_medicao: 
fluido: 
tipo_medicao: 
medidor_tipo: 
fabricante: 
modelo: 
numero_serie: 
faixa_medicao: 
unidade: 
ultima_calibracao: 
proxima_calibracao: 
periodicidade_meses: 12
erro_encontrado: 
erro_maximo_permitido: 
incerteza_expandida: 
fator_k: 
resultado_calibracao: 
criterio_aceitacao: 
situacao_metrologica: em-dia
certificado: 
normas_aplicaveis: []
status: ativo
tags:
  - instrumento
---

# <% tp.file.title %>

## Identificação

| Campo | Valor |
|---|---|
| TAG | |
| Instalação | |
| Sistema de medição | |
| Fluido | |
| Tipo de medição | |
| Tipo de medidor | |

## Dados do instrumento

| Campo | Valor |
|---|---|
| Fabricante | |
| Modelo | |
| Número de série | |
| Faixa de medição | |
| Unidade | |

## Situação metrológica

| Campo | Valor |
|---|---|
| Última calibração | |
| Próxima calibração | |
| Periodicidade | meses |
| Erro encontrado | |
| EMP | |
| Incerteza expandida (U) | |
| Fator K | |
| Resultado | |
| Situação | |

## Certificado

## Normas aplicáveis

## Histórico de calibrações

| Data | Resultado | Certificado |
|---|---|---|
| | | |
```

- [ ] **Step 4: Create template-medidor.md**

Create `C:\Users\mauri\OneDrive\ORACULO_OB\oraculo\90 - Templates\template-medidor.md`:

```markdown
---
tipo: medidor
id: 
nome_pt: 
nome_en: 
fluidos: []
tipos_medicao: []
tags:
  - medidor
---

# <% tp.file.title %>

## Princípio de operação

## Faixas típicas

## Normas aplicáveis

```dataview
TABLE orgao, codigo, status, tipos_medicao, confianca_extracao
FROM "02 - Wiki/Normas"
WHERE contains(medidores, this.file.name)
SORT orgao ASC
```

## Requisitos críticos

```dataview
TABLE id, natureza, normas, criticidade, confianca
FROM "02 - Wiki/Requisitos"
WHERE contains(medidores, this.file.name)
AND criticidade = "alta"
SORT natureza ASC
```

## Instrumentos cadastrados

```dataview
TABLE tag, instalacao, tipo_medicao, situacao_metrologica, proxima_calibracao
FROM "04 - Equipamentos/Instrumentos"
WHERE medidor_tipo = this.file.name
SORT proxima_calibracao ASC
```

## Observações técnicas
```

- [ ] **Step 5: Create template-orgao.md**

Create `C:\Users\mauri\OneDrive\ORACULO_OB\oraculo\90 - Templates\template-orgao.md`:

```markdown
---
tipo: orgao
id: 
nome_completo_pt: 
nome_completo_en: 
pais: 
escopo: 
site: 
tags:
  - orgao
---

# <% tp.file.title %>

## Descrição

## Escopo normativo

## Normas no oráculo

```dataview
TABLE codigo, titulo_pt, ano, status, fluidos, medidores
FROM "02 - Wiki/Normas"
WHERE orgao = this.file.name
SORT codigo ASC
```

## Observações
```

- [ ] **Step 6: Create template-sintese.md**

Create `C:\Users\mauri\OneDrive\ORACULO_OB\oraculo\90 - Templates\template-sintese.md`:

```markdown
---
tipo: sintese
id: 
titulo: 
pergunta_original: 
normas_consultadas: []
medidores: []
fluidos: []
tipos_medicao: []
data_geracao: <% tp.date.now("YYYY-MM-DD") %>
tags:
  - sintese
---

# <% tp.file.title %>

## Pergunta

## Resposta

## Fontes

| Norma | Item | Trecho |
|---|---|---|
| | | |

## Conflitos identificados

## Limitações e lacunas
```

- [ ] **Step 7: Commit**

```bash
git add "oraculo/90 - Templates/"
git commit -m "feat: add Obsidian templates (norma, requisito, instrumento, medidor, orgao, sintese)"
```

---

## Task 5: Configure Obsidian (manual steps)

**Files:** Obsidian internal settings (not git-tracked)

These steps require Obsidian UI — cannot be automated.

- [ ] **Step 1: Open vault in Obsidian**

In Obsidian: `Open folder as vault` → select `C:\Users\mauri\OneDrive\ORACULO_OB\oraculo`

- [ ] **Step 2: Enable community plugins**

`Settings → Community plugins → Turn off restricted mode`

- [ ] **Step 3: Install required plugins**

Search and install each:
1. `Dataview` — by Michael Brenan
2. `Templater` — by SilentVoid
3. `Tasks` — by Clare Macrae
4. `Linter` — by Victor Tran
5. `Omnisearch` — by Simon-Pierre Vivier

- [ ] **Step 4: Configure Templater**

`Settings → Templater → Template folder location` → set to `90 - Templates`

Enable: `Trigger Templater on new file creation`

- [ ] **Step 5: Enable core plugins**

`Settings → Core plugins` — enable:
- Properties view
- Templates
- Backlinks
- Graph view
- Search
- Page preview
- Outgoing links
- File recovery

- [ ] **Step 6: Configure Dataview**

`Settings → Dataview`:
- Enable JavaScript queries: ON
- Inline queries: ON
- Render null as: `-`

- [ ] **Step 7: Set index.md as home**

Right-click `99 - Sistema/index.md` → Pin to sidebar (or add to bookmarks)

- [ ] **Step 8: Verify index.md loads without errors**

Open `99 - Sistema/index.md` in Obsidian. Dataview blocks should render (empty tables are fine — no data yet). No error messages.

---

## Task 6: Smoke test — pilot ingest

**Goal:** Verify the full ingest workflow works end-to-end before mass ingestion of 200 norms.

- [ ] **Step 1: Copy one norm PDF to staging**

Copy any available norm PDF to `oraculo/00 - Entrada/`. Example:
```
oraculo/00 - Entrada/AGA-7-2006.pdf
```

- [ ] **Step 2: Trigger ingest workflow in Claude Code**

Tell Claude Code: `ingerir AGA-7-2006.pdf`

Claude should:
1. Move file to `01 - Fontes Brutas/AGA/AGA-7-2006.pdf`
2. Create `02 - Wiki/Normas/AGA-7.md` with full frontmatter
3. Create at least 3 requirement pages in `02 - Wiki/Requisitos/`
4. Update `99 - Sistema/index.md`
5. Append to `99 - Sistema/log.md`

- [ ] **Step 3: Verify norm page**

Open `02 - Wiki/Normas/AGA-7.md`. Check:
- All frontmatter fields present
- `fluidos`, `tipos_medicao`, `medidores` arrays populated
- `requisitos_extraidos: true` after extraction
- `fonte_bruta` links to PDF

- [ ] **Step 4: Verify requirements**

Open `02 - Wiki/Requisitos/`. Check:
- At least 3 pages created
- Each has `normas`, `item_normativo`, `natureza`, `confianca: baixa`
- `aplicavel_a` populated

- [ ] **Step 5: Verify Dataview in index.md**

Open `99 - Sistema/index.md`. The "Normas vigentes" query should show AGA-7. The "Normas não extraídas" query should NOT show AGA-7 (since `requisitos_extraidos: true`).

- [ ] **Step 6: Run lint**

Tell Claude Code: `lint`

Claude should produce `05 - Auditoria/lint-<date>.md`. Review for any unexpected errors.

- [ ] **Step 7: Commit pilot**

```bash
git add "oraculo/01 - Fontes Brutas/" "oraculo/02 - Wiki/" "oraculo/99 - Sistema/"
git commit -m "test: pilot ingest AGA-7 — smoke test passed"
```

---

## Self-Review Checklist

### Spec coverage

| Spec section | Task |
|---|---|
| 2. Directory structure | Task 1 |
| 3. Controlled vocabulary | Task 3 (vocabulario-controlado.md) + Task 2 (CLAUDE.md) |
| 4.1 Norm page schema | Task 4 (template-norma.md) |
| 4.2 Requirement page schema | Task 4 (template-requisito.md) |
| 4.3 Instrument page schema | Task 4 (template-instrumento.md) |
| 5.1 Ingest workflow | Task 2 (CLAUDE.md) |
| 5.2 Query workflow | Task 2 (CLAUDE.md) |
| 5.3 Matrix workflow | Task 2 (CLAUDE.md) |
| 5.4 Lint workflow | Task 2 (CLAUDE.md) |
| 6. Bilingual conventions | Task 2 (CLAUDE.md) |
| 7. Log format | Task 3 (log.md) + Task 2 (CLAUDE.md) |
| 8. Obsidian plugins | Task 5 |
| 9. Index structure | Task 3 (index.md) |
| 10. Phase 1 scaffold | Tasks 1-5 |
| 10. Phase 2 pilot | Task 6 |

All spec sections covered. Phases 3-4 (full ingest, equipment) are operational phases handled via CLAUDE.md workflows, not scaffold tasks.
