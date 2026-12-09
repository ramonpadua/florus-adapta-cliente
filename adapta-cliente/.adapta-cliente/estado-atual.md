# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas: `05_entregas/fase-4/check-fase-4.md`)
- task_id: **T-F5-06 — Avaliar qualidade comercial e regulatória** — **EM ANÁLISE**
- champion: Fábio
- spec: **SPEC-5-002 (Guardião de qualidade comercial e regulatória) — NÃO está em `04_fase-atual/specs/`**; lida da cópia de trabalho do consultor (`work/fase5/spec-5-002-guardiao-qualidade.md`). As três SPECs da Fase 5 estão ausentes do repositório do cliente — ver observação abaixo.
- etapa: **aguardando_autorizacao**
- autorizacao_implementacao: **ausente** — o pedido "Abrir a T-F5-06" é seleção de task, não autorização de implementação.
- teste_humano: pendente
- verificacao_automatica: pendente
- aprendizado: pendente
- ultima_acao: T-F5-06 analisada (09/12). Estado real medido: **13 blocos de conteúdo vivos** (5 aprovados com fonte e vigência; **8 com pendência** — os 5 blocos do folder `FOLD-0001-v2`…`FOLD-0005-v2` e os 3 complementos da proposta `PROP-0002` entendimento, `PROP-0021` procedimentos, `PROP-0023` matérias-primas), batendo com as pendências P1 e P5 já registradas. Nada implementado.
- proxima_acao: **aguardar a decisão do champion** sobre o que é pendência crítica e quem é o dono a quem mostrar (SPEC-5-002, pré-condição 2) e a autorização de implementação.
- regra: uma task por vez; a T-F5-06 é **candidata**: nada de rotina ativa, agente, conector, execução agendada ou envio. Sem essas decisões, só verificação **manual e só leitura**.
- continuidade: preservar a versão vigente (**0.0.315**); o código vinculado ao repositório é anterior.
- F4: encerrada com ressalvas por decisão do consultor em 07/12/2026, em `05_entregas/fase-4/check-fase-4.md`.
- atualizado_em: 2026-12-09T09:35:00-03:00

## T-F5-06 — a lacuna documental que preciso declarar

`04_fase-atual/specs/` contém **somente as SPECs da Fase 4** (`spec-4-001` a `spec-4-004`) e o
índice. As três SPECs da Fase 5 — **5-001 (fechamento e governança)**, **5-002 (guardião de
qualidade)** e **5-003 (validação transversal)** — **não estão no repositório**, embora a tabela de
tasks e o tutorial de cada uma as citem como fonte.

As tarefas T-F5-01 a T-F5-05 foram construídas a partir da cópia de trabalho do consultor
(`work/fase5/`), não do repositório. Isso significa que **quem abrir o projeto não consegue ler o
critério que eu segui**. Fica registrado como pendência do consultor (publicar as três SPECs e
atualizar `04_fase-atual/specs/00-INDICE.md`, que hoje se anuncia como "SPECs da Fase 4"). Não é
motivo para parar a T-F5-06, mas precisa de dono.

## T-F5-05 — o que ficou

| Item | Onde |
|---|---|
| Cálculo de horas úteis | `src/lib/baseline.ts` — `horasUteis(inicio, fim)`: seg–sex 9h–18h, fuso de Brasília, percorre **dia a dia** |
| Tela | `src/components/IndicadoresTempo.tsx` — menu **Indicadores**, só `podeVerTudo()` |
| Base corrigida | `src/components/RelatorioBaseline.tsx` — três filtros (arquivado, substituído, prefixo de ensaio) e a base declarada na tela, versão `v1.2` |
| Prova | `scripts/tf5005-tdd.py` **22/22** · `scripts/tf5005-prova-tela.py` **22/22** |
| Imagens | `artifacts/tf5005-como-1-menu.png`, `-2-tempo2.png`, `-3-tempo1.png`, `-4-lacunas.png` |
| Relatório | `05_entregas/T-F5-05-indicadores-tempo.md` |

### Regras duráveis que saíram desta task
- **O tempo 1 NÃO é tempo de atendimento.** O relógio começa no **registro do pedido** porque o sistema não guarda o atendimento; a tela é obrigada a nomeá-lo assim. Se o vendedor registra o pedido dias depois de falar com o cliente, o número sai menor que a realidade — e isso está declarado, não escondido.
- **A meta vai ao lado do medido**, nunca no lugar dele: 24 h úteis ±20% é linha de comparação.
- **Pedido de ensaio, arquivado ou substituído não entra em resultado real** — e a tela diz quantos ficaram fora e por quê, com parcelas que **somam o total lido**.
- **Envio marcado como DUPLICADO não conta** (o `ENV-2026-0011` do caso real): somar os dois duplicaria o fato.
- **Feriado não é descontado** do cálculo de horas úteis, e a tela declara esse limite em vez de apresentar o número como exato.

## T-F5-04 — o que ficou

| Item | Onde |
|---|---|
| Coleção e alçadas | `pocketbase/migrations/0068_create_fechamentos.js` |
| Escrita (aceite · encerrar · reabrir) | `pocketbase/hooks/fechamento.js` |
| Leitura da situação | `pocketbase/hooks/fechamento_situacao.js` |
| Bloco na tela | `src/components/FechamentoPedido.tsx` (ligado em `ProntidaoFechamento.tsx`) |
| Prova | TDD **37/37** · tela **33/33** · regressões **23/23** e **27/27** |
| Relatório | `05_entregas/T-F5-04-aceite-final-e-fechamento.md` |

**A trava não mora na tela nem na RLS:** `pedidos` aceita escrita de qualquer pessoa autenticada
desde a migration 0001, então a condição de encerrar é verificada no hook. A tela só repete o que o
servidor respondeu — esconder botão não é trava.

**Três defeitos meus corrigidos nesta task:** funções declaradas fora dos callbacks (o JSVM do
PocketBase executa cada callback em pool separado; tudo foi reescrito inline em dois arquivos); a
data-calendário convertida no fuso do Brasil, que fazia o aceite de 08/12 aparecer como **07/12**; e
"Valor conferido: R$ 0,00" em pedido sem proposta, que é afirmar zero.

## T-F5-03 — o que ficou

| Item | Onde |
|---|---|
| Campos novos | `areas_handoff.responsavel_cargo` e `responsavel_email` (migration 0067) |
| Desconto | linha **Desconto a abater** no grupo *Amostra e dinheiro*, lendo `cobrancas.reembolso_previsto` |
| Pendência | dono = cargo + e-mail do setor Financeiro, nunca o nome de quem registrou o pagamento |
| Prova | `scripts/tf5003-desconto-tdd.py` — **23/23** · regressão T-F5-02 **27/27** |
| Demonstração | pedido `CICLO-F5-03-32997` (amostra paga com desconto) · `scripts/tf5003-demonstracao.py` |
| Relatório | `05_entregas/T-F5-03-desconto-e-pendencias.md` |

## T-F5-02 — o que ficou

| Item | Onde |
|---|---|
| Rota de leitura | `pocketbase/hooks/prontidao_fechamento.js` — `/prontidao-fechamento` e `/prontidao-fechamento/pedidos` |
| Tela | `src/components/ProntidaoFechamento.tsx` — seletor de pedido, dados reais, exemplos fictícios preservados |
| Permissão | gestor/admin e vendedor dono veem valores; usuário de área **não** (403 + Trilha); pedido de outra área → 403 |
| Prova | `scripts/tf5002-prova-tela.py` — **27/27** · `artifacts/tf5002-1-dados-reais.png`, `tf5002-3-usuario-de-area.png`, `tf5002-4-negativa-valor.png` |
| Relatório | `05_entregas/T-F5-02-cartao-dados-reais.md` |

Nenhuma coleção, campo ou migration criada na T-F5-02. A rota de diagnóstico usada no
troubleshooting foi **removida** (v0.0.296) e a remoção foi conferida: responde 404.

## Correção visual pedida pelo champion (07/12/2026, 21:37)

**Causa medida:** o botão usava a variante `outline` do componente `Button` — `bg-transparent` +
`border-input`. No tema deste projeto `--input` é 91% de luminosidade: cinza quase branco sobre
cartão branco. Contraste da borda: **1,07:1** (mínimo legível para interface é 3:1). Não era o
monitor dele: o botão era praticamente invisível.

**Duas correções:** v0.0.297 — o botão apontado passou a sólido (`bg-primary`, negrito, ícone,
largura cheia no celular), contraste **19,3:1**. v0.0.298 — a causa raiz era o tema e o mesmo defeito
estava nos outros botões secundários da tela (*Exemplo A*, *Exemplo B*, *Atualizar*, *Voltar*);
corrigi a variante `outline` do componente (`bg-white` + `border-slate-400`), contraste **2,56:1**.
Corrigir no tema, e não só naquele botão, evita que o defeito reapareça em cada tela nova.

**Varredura:** Fila, Trilha, Folder, Conteúdos, Encaminhamentos, Envios, Catálogo e Lista de Pedidos
sem botão branco sobre fundo escuro nem regressão visual.

**Limite declarado:** medi em Chromium a 1280 px; a legibilidade final é a decisão dele na tela.