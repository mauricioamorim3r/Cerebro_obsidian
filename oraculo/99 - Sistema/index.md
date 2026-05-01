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

## Normas supersedadas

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
