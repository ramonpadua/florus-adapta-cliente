# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas: `05_entregas/fase-4/check-fase-4.md`)
- task_id: **T-F5-05 — Mostrar indicadores com fonte e cobertura** — **CONCLUÍDA**
- champion: Fábio
- spec: `04_fase-atual/specs/spec-5-001-fechamento-governanca.md`
- etapa: **concluida**
- autorizacao_implementacao: **confirmada 08/12/2026** — *"Abrir a T-F5-05"*, depois das duas decisões dele: (1) dois tempos, e ele corrigiu a régua no meio da análise (*"Precisamos medir 2 tempos: tempo em que o cliente foi atendido até quando o cliente preparou a proposta. Outro tempo é quando o vendedor cria a proposta e envia para o cliente."*); (2) *"Atendimento: usar o registro do pedido como referência e declarar na tela"* — **sem campo novo de atendimento**.
- teste_humano: **aprovado 09/12/2026 09:08** — *"Os 4 passos da T-F5-05 deram certo. Pode concluir."* (passo 1 menu; passo 2 tempo 2 com 15,09 h e n=1; passo 3 tempo 1 nomeado como registro do pedido, com as duas datas e 56 dias; passo 4 lacuna como "não calculável", nunca 0%).
- aceite: **"Os 4 passos da T-F5-05 deram certo. Pode concluir."** — 09/12/2026 09:08.
- verificacao_automatica: **passou, revalidada do zero em 09/12 antes da conclusão** — TDD `scripts/tf5005-tdd.py` **22/22**; prova em tela `scripts/tf5005-prova-tela.py` **22/22** (inclui contraste dos botões e ausência de erro de runtime); regressões **37/37** (T-F5-04), **23/23** (T-F5-03) e **27/27** (T-F5-02). QA do Skip verde da v0.0.308 à v0.0.315.
- aprendizado: capturado:06_notas/aprendizado-continuo/AP-2026-12-09-0908-horas-uteis-fuso-e-filtro-declarado.md
- ultima_acao: T-F5-05 **CONCLUÍDA** (v0.0.315). Fase 5 em **5/10 (50%)**. Tela nova **Indicadores** (gestor/admin) com os dois tempos; função `horasUteis` em `src/lib/baseline.ts`; Relatório de Baseline com a base corrigida (**2 pedidos reais de 186**, contra os 145 que contava antes). Nenhuma migration e nenhuma coleção nova — só leitura.
- decisoes_do_champion_08/12_TF5-05: (1) **dois tempos** — registro→proposta e proposta→envio; (2) o tempo 1 usa o **registro do pedido**, declarado na tela como tal, **sem campo de atendimento**; (3) meta de **24 h úteis ±20%** como linha de comparação, nunca no lugar do medido.
- proxima_acao: **aguardar autorização do champion** para abrir a próxima task — a **T-F5-06** (qualidade comercial e regulatória) é a seguinte na ordem e está condicionada; **T-F5-07 e T-F5-08** seguem elegíveis desde a T01. Nenhuma abre sozinha. **Pendentes com ele, sem bloquear:** arquivar os pedidos de demonstração `CICLO-F5-04-A/B/C` e `CICLO-F5-03-32997` quando quiser; preencher os responsáveis das 9 áreas restantes; nome correto no `HND-2026-0014`.
- regra: uma task por vez; não pedir de novo o prazo de 5 dias, o valor de R$ 300 por kit, o PDF 2026-0212 nem as definições de tempo já dadas.
- continuidade: preservar a versão vigente (**0.0.315**); o código vinculado ao repositório é anterior.
- F4: encerrada com ressalvas por decisão do consultor em 07/12/2026, em `05_entregas/fase-4/check-fase-4.md`.
- atualizado_em: 2026-12-09T09:20:00-03:00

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