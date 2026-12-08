# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas: `05_entregas/fase-4/check-fase-4.md`)
- task_id: **T-F5-03 — Conferir valores da amostra e recebimentos das áreas**
- champion: Fábio
- spec: `04_fase-atual/specs/spec-5-001-fechamento-governanca.md`
- etapa: **aguardando_autorizacao**
- autorizacao_implementacao: **ausente** — análise entregue em 08/12; nada implementado.
- teste_humano: pendente
- verificacao_automatica: pendente
- aprendizado: pendente
- ultima_acao: análise da T-F5-03 contra a SPEC e o sistema real (08/12). Levantado o que já existe da F4: `cobrancas` (valor, valor_pago, estado, reembolso_previsto/forma, dono_pendencia), `movimentos_cobranca` (tipo, divergência, dono), `/cobranca/confirmar-pagamento` (abre pendência com dono e prazo quando o valor não bate) e a tela `DinheiroAmostra`. **Achados:** (1) o hook `/prontidao-fechamento` tem **zero** referência a reembolso/desconto — o cartão de prontidão não mostra o desconto registrado; (2) **27 cobranças** com `reembolso_previsto=true` e `valor_pago=0`, todas de pedidos de ensaio (`20261124-9001`) — nenhum pedido real tem desconto registrado, então o caminho do desconto **nunca foi percorrido com dado real**; (3) a pendência de divergência tem dono "Financeiro" como texto, e `config_cobranca.confirmadores` está vazio — não resolve para uma pessoa; (4) a cobrança real COB-2026-0031 está `observada`, sem pagamento e sem desconto previsto.
- decisoes_do_champion_08/12: (1) **sem nome de pessoa no Financeiro** — a pendência vai para **cargo + e-mail do setor**, para o sistema não parar quando o responsável mudar; (2) **desconto confirmado como em 30/11** — o valor pago nas amostras é **abatido no acerto final, antes da saída das mercadorias**; registrar o direito ao desconto não é abater, e a proposta enviada não é reescrita.
- proxima_acao: **aguardar a confirmação do e-mail do setor** e a autorização para implementar (mostrar o desconto no cartão de prontidão + pendência com cargo/e-mail em vez de nome genérico). Não implementar antes.
- regra: uma task por vez; não pedir de novo o prazo de 5 dias, o valor de R$ 300 por kit nem o PDF 2026-0212.
- continuidade: preservar a versão vigente (**0.0.298**); o código vinculado ao repositório é anterior.
- F4: encerrada com ressalvas por decisão do consultor em 07/12/2026, em `05_entregas/fase-4/check-fase-4.md`.
- atualizado_em: 2026-12-08T09:15:00-03:00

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
