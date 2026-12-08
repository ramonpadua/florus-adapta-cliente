# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas: `05_entregas/fase-4/check-fase-4.md`)
- task_id: **T-F5-03 — Conferir valores da amostra e recebimentos das áreas** — **CONCLUÍDA**
- champion: Fábio
- spec: `04_fase-atual/specs/spec-5-001-fechamento-governanca.md`
- etapa: **concluida**
- autorizacao_implementacao: **confirmada 08/12/2026 09:19** — "Enviar" no formulário do e-mail do setor, com as decisões: cargo + e-mail no lugar de nome de pessoa, e o desconto como em 30/11 (abatido no acerto final, antes da saída das mercadorias).
- teste_humano: **aprovado 08/12/2026 10:42** — "Fiz os 3 passos e deu certo. Pode concluir a T-F5-03", depois de conferir a linha do desconto no pedido de demonstração, a pendência com cargo+e-mail no pedido da Maria e a ausência da linha de desconto onde não há pagamento.
- aceite: **"Pode concluir a T-F5-03"** — 08/12/2026 10:42.
- verificacao_automatica: **passou, revalidada do zero em 08/12 antes da conclusão** — TDD `scripts/tf5003-desconto-tdd.py` **23/23** (desconto com pagamento, desconto sem pagamento, pagamento sem desconto, ausência de cobrança, dono com cargo+e-mail) e regressão da T-F5-02 **27/27** (`scripts/tf5002-prova-tela.py`, sem perda). QA do Skip verde na v0.0.299 e 0.0.300.
- aprendizado: capturado:06_notas/aprendizado-continuo/AP-2026-12-08-1045-bloco-de-dinheiro-dentro-da-amostra.md
- ultima_acao: T-F5-03 **CONCLUÍDA** (v0.0.300, build `bf11814`). Fase 5 em **3/10 (30%)**. Migration **0067** (`areas_handoff.responsavel_cargo` + `responsavel_email`; Financeiro com "Financeiro" e financeiro@florus.com.br). Hook da prontidão: linha **"Desconto a abater"**, pendência de dinheiro com cargo+e-mail do setor, e o bloco de dinheiro passou a rodar **fora** do bloco da amostra.
- decisoes_do_champion_08/12: (1) **sem nome de pessoa no Financeiro** — a pendência vai para **cargo + e-mail do setor**, para o sistema não parar quando o responsável mudar; (2) **desconto confirmado como em 30/11** — o valor pago nas amostras é **abatido no acerto final, antes da saída das mercadorias**; registrar o direito ao desconto não é abater, e a proposta enviada não é reescrita.
- proxima_acao: **aguardar autorização do champion** para abrir a **T-F5-04** (registrar aceite final e fechamento humano), que depende das regras dele: como chega o aceite, quem registra e quem pode encerrar. Não abrir sozinho. **Pendente com ele:** o pedido de demonstração `CICLO-F5-03-32997` fica vivo até ele decidir se arquiva.
- regra: uma task por vez; não pedir de novo o prazo de 5 dias, o valor de R$ 300 por kit nem o PDF 2026-0212.
- continuidade: preservar a versão vigente (**0.0.300**); o código vinculado ao repositório é anterior.
- F4: encerrada com ressalvas por decisão do consultor em 07/12/2026, em `05_entregas/fase-4/check-fase-4.md`.
- atualizado_em: 2026-12-08T10:48:00-03:00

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

Nenhuma coleção, campo ou migration criada. A rota de diagnóstico usada no troubleshooting foi
**removida** (v0.0.296) e a remoção foi conferida: responde 404.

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
