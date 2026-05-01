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
