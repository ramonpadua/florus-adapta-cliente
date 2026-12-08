# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas: `05_entregas/fase-4/check-fase-4.md`)
- task_id: **T-F5-04 — Registrar aceite final e fechamento humano** — **CONCLUÍDA**
- champion: Fábio
- spec: `04_fase-atual/specs/spec-5-001-fechamento-governanca.md`
- etapa: **concluida**
- autorizacao_implementacao: **confirmada 08/12/2026 14:47** — *"Autorizo implementar a T-F5-04 como proposto"*, depois das três definições dele: aceite por e-mail; registra vendedor dono e gestor; encerra vendedor dono e gestor.
- teste_humano: **aprovado 08/12/2026 15:42** — *"Os 3 passos da T-F5-04 deram certo. Pode concluir."* (passo 1: aceite pendente, sem botão de encerrar; passo 2: aceite registrado com quem confirmou e o trecho; passo 3: encerrado, com histórico e botão de reabrir).
- aceite: **"Pode concluir"** — 08/12/2026 15:42.
- verificacao_automatica: **passou, revalidada do zero antes da conclusão** — TDD `scripts/tf5004-fechamento-tdd.py` **37/37**; prova em tela `scripts/tf5004-prova-tela.py` **33/33** (contraste medido em 4 estados e data do aceite conferida); regressões **23/23** (T-F5-03) e **27/27** (T-F5-02, em 3 rodadas seguidas). QA do Skip verde da v0.0.302 à v0.0.307.
- aprendizado: capturado:06_notas/aprendizado-continuo/AP-2026-12-08-1545-data-calendario-e-o-fuso-que-recua-um-dia.md
- ultima_acao: T-F5-04 **CONCLUÍDA** (v0.0.307). Fase 5 em **4/10 (40%)**. Migration **0068** (coleção `fechamentos` + alçadas `registrar_aceite_final`, `encerrar_pedido`, `reabrir_fechamento`). Hooks `fechamento.js` (aceite, encerrar, reabrir) e `fechamento_situacao.js` (leitura). Bloco **Fechamento do pedido** no cartão de prontidão; as recusas são decididas no **servidor**.
- decisoes_do_champion_08/12: (1) **o cliente confirma o aceite por E-MAIL** — o sistema não lê caixa de e-mail; o registro guarda de quem veio, a data, o trecho e quem digitou; (2) **registra o aceite: vendedor dono do pedido e gestor**; (3) **encerra o pedido: vendedor dono do pedido e gestor**; (4) reabrir exige motivo ≥10 e não apaga o anterior. Do dia anterior seguem: Financeiro por **cargo + e-mail do setor**, e o desconto da amostra **abatido no acerto final**, antes da saída das mercadorias.
- proxima_acao: **aguardar autorização do champion** para abrir a **T-F5-05** (indicadores com fonte e cobertura). T-F5-07 e T-F5-08 seguem elegíveis desde a T01. Nenhuma abre sozinha. **Pendente com ele, sem bloquear:** arquivar os pedidos de demonstração `CICLO-F5-04-A/B/C` e `CICLO-F5-03-32997` quando quiser; preencher os responsáveis das 9 áreas restantes.
- regra: uma task por vez; não pedir de novo o prazo de 5 dias, o valor de R$ 300 por kit nem o PDF 2026-0212.
- continuidade: preservar a versão vigente (**0.0.307**); o código vinculado ao repositório é anterior.
- F4: encerrada com ressalvas por decisão do consultor em 07/12/2026, em `05_entregas/fase-4/check-fase-4.md`.
- atualizado_em: 2026-12-08T15:55:00-03:00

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
