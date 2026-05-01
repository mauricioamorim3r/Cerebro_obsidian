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
