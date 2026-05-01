---
tipo: norma
id: INMETRO-PORT-188-2021
titulo_pt: Portaria INMETRO nº 188/2021 — RTM Cromatógrafos a Gás em Linha
titulo_en: "INMETRO Ordinance No. 188/2021 — Metrological Technical Regulation for Online Gas Chromatographs"
orgao: INMETRO
codigo: PORT-188-2021
ano: 2021
revisao: ""
status: vigente
idioma: pt-BR
fluidos:
  - gas
tipos_medicao:
  - fiscal
  - apropriacao
  - transferencia
  - operacional
medidores:
  - cromatografo
temas:
  - RTM
  - cromatografo-gas-linha
  - aprovacao-modelo
  - verificacao-inicial
  - repetibilidade
  - exatidao
  - metrologia-legal
escopo: Regulamento Técnico Metrológico consolidado que estabelece condições mínimas para cromatógrafos a gás em linha (cromatógrafos de processo) utilizados em medição fiscal, apropriação, transferência de custódia e operacional de gás natural
aplicabilidade: Todos os cromatógrafos a gás em linha utilizados para: medição fiscal e de apropriação de gás natural; transferência de custódia, exportação e importação; medição operacional em transporte, transferência, acondicionamento, estocagem e unidades de processamento de gás natural
fonte_bruta: "[[Portaria INMETRO nº 188 2021 - Cromatógrafos.pdf]]"
arquivo_original: Portaria INMETRO nº 188 2021 - Cromatógrafos.pdf
data_ingestao: 2026-05-01
data_ultima_revisao: 2026-05-01
substitui:
  - INMETRO-PORT-272-2014
  - INMETRO-PORT-306-2019
substituida_por: []
requisitos_extraidos: true
confianca_extracao: baixa
criticidade: alta
tags:
  - norma
---

# INMETRO-PORT-188-2021 — RTM Cromatógrafos a Gás em Linha

## 1. Identificação

| Campo | Valor |
|---|---|
| Órgão | INMETRO |
| Código | Portaria nº 188, de 27/04/2021 |
| Vigência | 1º de junho de 2021 |
| Status | Vigente |
| Revoga | Portaria INMETRO nº 272/2014; Portaria INMETRO nº 306/2019 |
| Idioma | pt-BR |

## 2. Escopo

RTM consolidado para cromatógrafos a gás em linha, definindo requisitos metrológicos (unidade de medida, repetibilidade, exatidão), requisitos técnicos (componentes, controle de temperatura, materiais), inscrições obrigatórias, e procedimentos de controle legal (avaliação de modelo e verificação inicial).

## 3. Aplicabilidade

**Fluidos:** gás natural
**Tipos de medição:** fiscal (produção do campo e TLD), apropriação, transferência de custódia, operacional (transporte, processamento)
**Medidores:** cromatógrafo a gás em linha (cromatógrafo de processo)
**Instalações:** todas onde cromatógrafos são empregados nas finalidades acima

**Não se aplica:** medições com finalidades diversas das descritas no §1º do Art. 1º (ex.: medições de controle de processo sem fins metrológicos legais).

## 4. Resumo técnico

**Requisitos metrológicos (Seção 2 do Anexo):**
- Unidade: % molar (obrigatório)
- Compostos mínimos a identificar: C1 a C5 (individualmente), N₂, CO₂ e C6+ (hidrocarbonetos finais)
- Todos os ensaios com erros: materiais de referência certificados (MRC) obrigatórios
- Repetibilidade: variação máxima por faixa de % molar (Tabela 1) — de 0,01 % molar (faixa 0–0,09) a 0,10 % molar (acima de 10)
- Exatidão: erro máximo admissível por faixa (Tabela 2) — de 0,02 % molar (0–0,09) a 0,15 % molar (acima de 10)

**Controle legal (Seção 5 do Anexo):**
- Avaliação de modelo: obrigatória para comercialização (importado ou fabricado no Brasil)
- Verificação inicial: obrigatória antes de colocar em uso
- Periodicidade de calibração em uso: conforme Resolução Conjunta ANP/Inmetro nº 1/2013

**Inscrições obrigatórias (Seção 4):** nome do requerente, modelo, nº de série, ano de fabricação, tensão/frequência/potência, marca de aprovação de modelo.

## 5. Requisitos extraídos

```dataview
TABLE id, natureza, medidores, tipos_medicao, criticidade, confianca
FROM "02 - Wiki/Requisitos"
WHERE contains(normas, this.file.link)
SORT criticidade DESC
```

## 6. Normas relacionadas

- [[ANP-RES-52-2013]] — Análises físicoquímicas (o cromatógrafo é o instrumento para composição do gás)
- Resolução Conjunta ANP/Inmetro nº 1/2013 — RTM Petróleo e Gás; define periodicidade de calibração para analisadores em linha (Art. 7.2 do RTM)
- Portaria INMETRO nº 150/2016 — Vocabulário Internacional de Termos de Metrologia Legal (VIM Legal)
- Portaria INMETRO nº 232/2012 — VIM (Vocabulário Internacional de Metrologia)
- Portaria INMETRO nº 302/2019 — Procedimento para avaliação de modelo

## 7. Pontos de atenção

- Periodicidade de calibração NOT definida neste RTM — remete à Resolução Conjunta ANP/Inmetro nº 1/2013 (Art. 7.2)
- Verificação inicial é responsabilidade do requerente da aprovação de modelo, não do operador
- Ensaios de avaliação de modelo incluem faixa de temperatura (5 ºC a 35 ºC) e calor úmido (35 ºC, 93% UR)
- Verificação inicial usa 3 injeções (vs 10 na avaliação de modelo) para variação de área/altura de pico
- Manual de operação e manutenção deve estar em língua portuguesa (Art. 7.4)

## 8. Histórico

- Ingerida em: 2026-05-01
