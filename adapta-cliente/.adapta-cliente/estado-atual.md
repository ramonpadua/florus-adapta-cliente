# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas: `05_entregas/fase-4/check-fase-4.md`)
- task_id: **T-F5-01 — Mostrar o que falta para fechar uma oportunidade** — **CONCLUÍDA**
- champion: Fábio
- spec: `04_fase-atual/specs/spec-5-001-fechamento-governanca.md`
- etapa: **concluida**
- autorizacao_implementacao: confirmada 07/12/2026 13:55 — "Autorizo implementar a T-F5-01 com os dois exemplos fictícios — pode seguir"
- teste_humano: **aprovado 07/12/2026 14:25** — "Fiz os 4 passos e deu certo. Pode concluir a T-F5-01", depois do roteiro reescrito em 4 passos de leitura com uma imagem de tela inteira por passo (o primeiro roteiro falhou: o botão que eu mandei clicar estava fora da tela — defeito meu, corrigido).
- aceite: **"Pode concluir a T-F5-01"** — 07/12/2026 14:25.
- verificacao_automatica: passou — revalidação do zero **17/17** em 07/12 (`scripts/tf5001-prova-tela.py`): cenário A com aceite "Não confirmado" e Regulatório "Responsável: não informado", 2 pendências e prontidão "a confirmar"; cenário B com "R$ 50,00 a menos", "Não conciliado" e pendência com dono Financeiro; ida e volta idêntica; **zero requisição de gravação**. Menu medido em 1440/1280/1024 com **0 px** de estouro (`scripts/tf5001-mede-menu.py`). QA do Skip verde na v0.0.280, 281 e 282.
- aprendizado: capturado:06_notas/aprendizado-continuo/AP-2026-12-07-1425-menu-de-uma-linha-esconde-item.md
- ultima_acao: T-F5-01 CONCLUÍDA (v0.0.282, build `9c8266e`). Fase 5 em **1/10 (10%)**. Nada apagado; nenhuma coleção, rota, hook ou migration criada nesta task.
- proxima_acao: **aguardar autorização do champion** para abrir a T-F5-02 (ligar a visão às informações permitidas do sistema) — não abrir sozinho. Pendências com dono seguem abertas (responsáveis das 10 áreas, conteúdo dos 5 blocos do folder, complementos da proposta, lote/validade da ACE-2026-0037).
- regra: uma task por vez; não pedir de novo o prazo de 5 dias, o valor de R$ 300 por kit nem o PDF 2026-0212. Pendências detalhadas em `04_fase-atual/fase.md`.
- continuidade: preservar a versão vigente (0.0.282); o código vinculado ao repositório é anterior — não substituir nem publicar versão antiga.
- F4: encerrada com ressalvas por decisão do consultor em 07/12/2026, em `05_entregas/fase-4/check-fase-4.md`.
- atualizado_em: 2026-12-07T14:35:00-03:00

## T-F5-01 — o que ficou entregue

| Item | Onde |
|---|---|
| Tela | `src/components/ProntidaoFechamento.tsx` · menu **Prontidão para fechar** (`src/components/Layout.tsx`, `src/App.tsx`) |
| Cenário A | pedido novo: aceite final não confirmado + Regulatório sem responsável → 2 pendências, prontidão "a confirmar" |
| Cenário B | pagamento divergente: cobrado R$ 300, recebido R$ 250 → "Não conciliado", pendência com dono Financeiro |
| Prova em tela | `artifacts/tp1-menu.png`, `tp2-aceite-e-areas.png`, `tp3-pendencias-e-prontidao.png`, `tp4-divergencia.png`, `tf5001-1-menu-e-cenario-a.png`, `tf5001-2-cenario-b.png` |
| Teste automático | `scripts/tf5001-prova-tela.py` — 17/17 · `scripts/tf5001-mede-menu.py` — 0 px de estouro em 3 larguras |
| Relatório | `05_entregas/T-F5-01-cartao-prontidao.md` |

Só leitura: o componente não importa o cliente do PocketBase. **Limite declarado:** protótipo não é
integração e visualização não prova RLS — a ligação com os dados reais e a prova negativa de
permissão são a T-F5-02, pendentes.
