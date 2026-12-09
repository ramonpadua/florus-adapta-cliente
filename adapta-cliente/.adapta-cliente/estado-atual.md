# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas: `05_entregas/fase-4/check-fase-4.md`)
- task_id: **T-F5-06 — Avaliar qualidade comercial e regulatória** — **CONCLUÍDA**
- champion: Fábio
- spec: **SPEC-5-002** (Guardião de qualidade). Continua **ausente de `04_fase-atual/specs/`** — as três SPECs da Fase 5 não estão no repositório do cliente (ver observação abaixo).
- etapa: **concluida**
- autorizacao_implementacao: **confirmada 09/12/2026 09:22** — *"T-F5-06: pendência crítica bloqueia o envio e a lista vai para gestor e Regulatório. Autorizo implementar."* As duas definições são dele: **(1) pendência crítica BLOQUEIA o envio; (2) a lista é do gestor e do Regulatório.**
- teste_humano: **aprovado 09/12/2026 09:39** — *"Os 4 passos da T-F5-06 deram certo. Pode concluir."* (passo 1 menu; passo 2 a regra em vigor; passo 3 os números 24/2/22; passo 4 a lista dos bloqueados com dono)
- aceite: **"Os 4 passos da T-F5-06 deram certo. Pode concluir."** — 09/12/2026 09:39.
- verificacao_automatica: **passou, revalidada do zero antes da conclusão** — `scripts/tf5006-tdd.py` **22/22** (lista, acesso por papel, só leitura); `scripts/tf5006-trava-tdd.py` **21/21** (RED bloqueia / GREEN passa, na proposta montada pelo motor real); `scripts/tf5006-prova-tela.py` **19/19** (gestor, Regulatório e vendedor na tela real, contraste e zero erro de runtime). Regressões: **22/22** (T-F5-05 TDD), **22/22** (T-F5-05 tela), **37/37** (T-F5-04), **23/23** (T-F5-03), **27/27** (T-F5-02). QA do Skip verde na v0.0.317.
- aprendizado: capturado:06_notas/aprendizado-continuo/AP-2026-12-09-0939-registro-sem-propriedades-e-limpeza-por-criterio.md
- ultima_acao: T-F5-06 **CONCLUÍDA** (v0.0.317). Fase 5 em **6/10 (60%)**. Tela **Qualidade** (só leitura), rota `/guardiao-qualidade` (gestor+admin e área Regulatório; vendedor 403) e trava no CREATE de `envios` reavaliando o conteúdo no dia do envio. Primeira leitura: 24 documentos, 2 com pendência, 22 limpos. Nenhuma migration.
- proxima_acao: **aguardar autorização do champion** para abrir a próxima task — a **T-F5-07** (revalidar entrada, catálogo e cálculo) é a seguinte na ordem e está elegível; **T-F5-08** também. **T-F5-09** e **T-F5-10** seguem condicionadas. Nenhuma abre sozinha. **Pendentes com ele, sem bloquear:** arquivar os pedidos de demonstração quando quiser; preencher os responsáveis das 9 áreas restantes; nome correto no `HND-2026-0014`; conteúdo dos 5 blocos do folder (é o que mantém os 2 folders bloqueados no guardião).
- regra: uma task por vez; a T-F5-06 é **candidata**: não há rotina, agente, agendamento nem conector. Sem fonte acessível, a verificação **falha** — nunca diz "tudo certo".
- continuidade: preservar a versão vigente (**0.0.317**); o código vinculado ao repositório é anterior.
- F4: encerrada com ressalvas por decisão do consultor em 07/12/2026, em `05_entregas/fase-4/check-fase-4.md`.
- atualizado_em: 2026-12-09T09:55:00-03:00

## T-F5-06 — a lacuna documental que preciso declarar

`04_fase-atual/specs/` contém **somente as SPECs da Fase 4** (`spec-4-001` a `spec-4-004`) e o
índice. As três SPECs da Fase 5 — **5-001**, **5-002** e **5-003** — **não estão no repositório**,
embora a tabela de tasks e o tutorial de cada uma as citem como fonte. As tarefas T-F5-01 a T-F5-06
foram construídas a partir da cópia de trabalho do consultor (`work/fase5/`). Quem abrir o projeto
não consegue ler o critério que eu segui. Pendência do consultor: publicar as três SPECs e corrigir
`04_fase-atual/specs/00-INDICE.md`, que se anuncia como "SPECs da Fase 4".

## T-F5-06 — o que ficou

| Item | Onde |
|---|---|
| Lista (leitura) | `pocketbase/hooks/guardiao_qualidade.js` — rota `/guardiao-qualidade` |
| Trava no envio | `pocketbase/hooks/guardiao_envio.js` — nega o CREATE de `envios` com pendência crítica |
| Tela | `src/components/QualidadeConteudo.tsx` — menu **Qualidade** |
| Prova | `scripts/tf5006-tdd.py` **22/22** · `scripts/tf5006-trava-tdd.py` **21/21** · `scripts/tf5006-prova-tela.py` **19/19** · relatório `05_entregas/T-F5-06-guardiao-qualidade.md` |
| Imagens | `artifacts/tf5006-como-1-menu.png`, `-2-resumo.png`, `-3-bloqueiam.png` |

### Regras duráveis que saíram desta task
- **A trava reavalia no dia do envio, não confia no carimbo.** `pendencias_envio` foi gravado na montagem; entre montar e enviar um bloco pode vencer. O hook lê o conteúdo de novo.
- **Falha de leitura não vira "tudo certo".** Se a base de conteúdo não responde, a verificação falha com motivo — nunca devolve lista vazia.
- **Não avaliado ≠ aprovado.** Bloco sem registro de conteúdo, ou com conteúdo em `pendente_aprovacao`, é **crítico** — nunca ausência.
- **A área Regulatório não tem papel próprio** (não existe papel de área): o acesso é decidido pelo servidor entre gestor/admin e `areas='regulatorio'`, e o vendedor recebe 403 em português.
- **O folder só mostra os 5 blocos oficiais** (`capa`, `linhas`, `produtos_destaque`, `alegacoes`, `contato`) e recusa conteúdo com falta de texto/fonte/vigência na própria montagem — o guardião não substitui essa regra, ele a confere no envio.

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
| Prova | `scripts/tf5002-prova-tela.py` — **27/27** |
| Relatório | `05_entregas/T-F5-02-cartao-dados-reais.md` |

## Correção visual pedida pelo champion (07/12/2026, 21:37)

**Causa medida:** o botão usava a variante `outline` do componente `Button` — `bg-transparent` +
`border-input`. No tema deste projeto `--input` é 91% de luminosidade: cinza quase branco sobre
cartão branco. Contraste da borda: **1,07:1**. Não era o monitor dele.

**Duas correções:** v0.0.297 — o botão apontado passou a sólido, contraste **19,3:1**. v0.0.298 — a
causa raiz era a variante `outline` do componente; corrigi com `bg-white` + `border-slate-400`,
contraste **2,56:1**. Corrigir no tema evita que o defeito reapareça em cada tela nova.