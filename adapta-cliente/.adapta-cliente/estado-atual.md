# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas: `05_entregas/fase-4/check-fase-4.md`)
- task_id: **T-F5-01 — Mostrar o que falta para fechar uma oportunidade**
- champion: Fábio
- spec: `04_fase-atual/specs/spec-5-001-fechamento-governanca.md`
- etapa: **aguardando_teste_humano**
- autorizacao_implementacao: confirmada 07/12/2026 13:55 — "Autorizo implementar a T-F5-01 com os dois exemplos fictícios — pode seguir"
- teste_humano: **pendente**
- verificacao_automatica: passou — **17/17** em 07/12 (`scripts/tf5001-prova-tela.py`): cenário A mostra aceite "Não confirmado" e Regulatório "Responsável: não informado", com 2 pendências e prontidão "a confirmar"; cenário B mostra "R$ 50,00 a menos", "Não conciliado" e pendência com dono Financeiro; a ida e volta entre A e B devolve a tela idêntica; **zero requisição de gravação** (só o POST /api/realtime, canal de tempo real, que não grava dado). QA do Skip verde.
- aprendizado: pendente
- ultima_acao: implementada a tela **Prontidão para fechar** no menu do topo (v0.0.280 → **v0.0.281**, build `51c8ef6`), só leitura, com os dois cenários fictícios; defeito meu corrigido antes de entregar (o contador dizia "de 4 grupos" quando a SPEC prevê cinco — os quatro blocos e as pendências).
- proxima_acao: **aguardar o teste do Fábio** (4 passos de leitura, sem digitar); com o aceite dele, concluir a T-F5-01 e só então avaliar a T-F5-02.
- regra: uma task por vez; não pedir de novo o prazo de 5 dias, o valor de R$ 300 nem o PDF 2026-0212. Pendências detalhadas em `04_fase-atual/fase.md`.
- continuidade: preservar a versão vigente; o código vinculado ao repositório é anterior — não substituir nem publicar versão antiga.
- F4: encerrada com ressalvas por decisão do consultor em 07/12/2026, em `05_entregas/fase-4/check-fase-4.md`.
- atualizado_em: 2026-12-07T14:25:00-03:00

## T-F5-01 — o que foi entregue

| Item | Onde |
|---|---|
| Tela | `src/components/ProntidaoFechamento.tsx` · menu **Prontidão para fechar** (`src/components/Layout.tsx`, `src/App.tsx`) |
| Cenário A | pedido novo: aceite final não confirmado + Regulatório sem responsável → 2 pendências, prontidão "a confirmar" |
| Cenário B | pagamento divergente: cobrado R$ 300, recebido R$ 250 → "Não conciliado", pendência com dono Financeiro |
| Prova | `artifacts/tf5001-1-menu-e-cenario-a.png`, `tf5001-2-cenario-b.png`, `tf5001-3-voltou-para-a.png` |
| Teste automático | `scripts/tf5001-prova-tela.py` — 17/17 |
| Relatório | `05_entregas/T-F5-01-cartao-prontidao.md` |

Sem escrita no banco: o componente não importa o cliente do PocketBase. Nenhuma coleção, rota, hook
ou migration foi criada nesta task. A task segue **aberta** até o aceite do Fábio.
