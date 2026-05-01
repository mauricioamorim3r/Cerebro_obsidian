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

Ver CLAUDE.md para workflows completos.
