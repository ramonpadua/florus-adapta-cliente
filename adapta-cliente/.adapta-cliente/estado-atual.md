# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas: `05_entregas/fase-4/check-fase-4.md`)
- task_id: **T-F5-02 — Ligar a visão às informações permitidas do sistema**
- champion: Fábio
- spec: `04_fase-atual/specs/spec-5-001-fechamento-governanca.md`
- etapa: **aguardando_teste_humano**
- autorizacao_implementacao: confirmada 07/12/2026 14:41 — "Autorizo implementar a T-F5-02: pedido da Maria e pode criar o usuário de ensaio"
- teste_humano: **em correção visual**, sem aceite declarado. Em 07/12 21:37 ele relatou: "o botão 'Pedir os valores ao servidor' não parece botão: ele está transparente e o contorno, no meu monitor, não dá para ver. No mais, tudo funcionou conforme você descreveu." Correção nas v0.0.297–298; conferência reenviada; **aceite ainda não dado**.
- verificacao_automatica: passou — **27/27** em 07/12 (`scripts/tf5002-prova-tela.py`), nos dois papéis, com 4 critérios novos de legibilidade do botão (fundo próprio, contraste 19,3:1, opacidade 1, borda visível nos secundários a 2,56:1). Administrador: pedido real da Maria com os 7 pontos conferidos. Usuário de área: vê só o pedido dele, **sem nenhum valor**, e o pedido de valores recebe **403** com a negativa em português. **Zero gravação** nas duas telas. QA do Skip verde na v0.0.298.
- aprendizado: pendente
- ultima_acao: correção visual da v0.0.297 (botão sólido) e v0.0.298 (variante `outline` do componente com `border-slate-400` em vez da borda do tema, quase branca). Antes: T-F5-02 implementada (v0.0.283→**0.0.296**, build `95b6e24`): rota `/prontidao-fechamento` lendo dados reais, tela ligada a ela, usuário de ensaio de área criado. **Quatro defeitos meus corrigidos na execução** — hook grande demais não subia (404 silencioso), tela abria no pedido de demonstração, usuário de área recebia erro na lista, negativa de valor saía como "Something went wrong".
- proxima_acao: **receber a conferência dele sobre o botão corrigido**; com o aceite declarado, concluir a T-F5-02 e só então avaliar a T-F5-03. Não abrir a T-F5-03 sozinho.
- T-F5-01: concluída em 07/12 (aceite "Fiz os 4 passos e deu certo"), v0.0.282 — `05_entregas/T-F5-01-cartao-prontidao.md`.
- regra: uma task por vez; não pedir de novo o prazo de 5 dias, o valor de R$ 300 por kit nem o PDF 2026-0212. Pendências detalhadas em `04_fase-atual/fase.md`.
- continuidade: preservar a versão vigente (**0.0.298**); o código vinculado ao repositório é anterior.
- F4: encerrada com ressalvas por decisão do consultor em 07/12/2026, em `05_entregas/fase-4/check-fase-4.md`.
- atualizado_em: 2026-12-07T21:58:00-03:00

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
