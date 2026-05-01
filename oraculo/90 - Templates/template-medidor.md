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
