# Log do Oráculo

Arquivo append-only. Cada entrada: `## [YYYY-MM-DD] <operacao> | <id> | <descricao>`

Operações: `ingest` | `query` | `matrix` | `lint` | `update` | `delete`

Parse últimas 10: `grep "^## \[" log.md | tail -10`

---

## [2026-05-01] init | oraculo-db | Vault scaffolded — estrutura criada, pronto para ingestão

## [2026-05-01] ingest | ANP-RES-806-2020 | Resolução ANP nº 806/2020 — Controle de Queima e Perda de Petróleo e Gás Natural | REQ-0001 a REQ-0010 extraídos (confiança: baixa)

## [2026-05-01] ingest | INMETRO-PORT-188-2021 | Portaria INMETRO nº 188/2021 — RTM Cromatógrafos a Gás em Linha | REQ-0011 a REQ-0016 extraídos (confiança: baixa)

## [2026-05-01] lint | 4 normas / 16 requisitos | 0 críticos; 6 aplicavel_a a validar; 2 normas revogadas não ingeridas (informativo)

## [2026-05-01] update | REQ-0006 | Ambiguidade resolvida: unidade marítima pode se enquadrar em REQ-0004/0005 E REQ-0006 simultaneamente; confianca→media

## [2026-05-01] update | REQ-0010 | Definição de fluxo franco incorporada (pós-limpeza de poço); referência ANP-RES-817-2020 adicionada; confianca→media

## [2026-05-01] update | REQ-0012 | Lacuna C6+ confirmada: não ensaiado explicitamente no RTM; confianca→media

## [2026-05-01] update | REQ-0001..0005,0007..0009,0011,0013..0016 | Auto-review contra PDF fonte; confianca→media (13 requisitos)
