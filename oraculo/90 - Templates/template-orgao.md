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
