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
