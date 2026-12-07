# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas: `05_entregas/fase-4/check-fase-4.md`)
- task_id: **T-F5-02 — Ligar a visão às informações permitidas do sistema**
- champion: Fábio
- spec: `04_fase-atual/specs/spec-5-001-fechamento-governanca.md`
- etapa: **aguardando_teste_humano**
- autorizacao_implementacao: confirmada 07/12/2026 14:41 — "Autorizo implementar a T-F5-02: pedido da Maria e pode criar o usuário de ensaio"
- teste_humano: **pendente**
- verificacao_automatica: passou — **23/23** em 07/12 (`scripts/tf5002-prova-tela.py`), nos dois papéis. Administrador: pedido real da Maria com os 7 pontos conferidos. Usuário de área: vê só o pedido dele, **sem nenhum valor**, e o pedido de valores recebe **403** com a negativa em português. **Zero gravação** nas duas telas. QA do Skip verde na v0.0.296.
- aprendizado: pendente
- ultima_acao: T-F5-02 implementada (v0.0.283→**0.0.296**, build `95b6e24`): rota `/prontidao-fechamento` lendo dados reais, tela ligada a ela, usuário de ensaio de área criado. **Quatro defeitos meus corrigidos na execução** — hook grande demais não subia (404 silencioso), tela abria no pedido de demonstração, usuário de área recebia erro na lista, negativa de valor saía como "Something went wrong".
- proxima_acao: **aguardar o teste do Fábio** (4 passos de leitura); com o aceite, concluir a T-F5-02 e só então avaliar a T-F5-03.
- T-F5-01: concluída em 07/12 (aceite "Fiz os 4 passos e deu certo"), v0.0.282 — `05_entregas/T-F5-01-cartao-prontidao.md`.
- regra: uma task por vez; não pedir de novo o prazo de 5 dias, o valor de R$ 300 por kit nem o PDF 2026-0212. Pendências detalhadas em `04_fase-atual/fase.md`.
- continuidade: preservar a versão vigente (0.0.296); o código vinculado ao repositório é anterior.
- F4: encerrada com ressalvas por decisão do consultor em 07/12/2026, em `05_entregas/fase-4/check-fase-4.md`.
- atualizado_em: 2026-12-07T15:40:00-03:00

## T-F5-02 — o que ficou

| Item | Onde |
|---|---|
| Rota de leitura | `pocketbase/hooks/prontidao_fechamento.js` — `/prontidao-fechamento` e `/prontidao-fechamento/pedidos` |
| Tela | `src/components/ProntidaoFechamento.tsx` — seletor de pedido, dados reais, exemplos fictícios preservados |
| Permissão | gestor/admin e vendedor dono veem valores; usuário de área **não** (403 + Trilha); pedido de outra área → 403 |
| Prova | `scripts/tf5002-prova-tela.py` — 23/23 · `artifacts/tf5002-1-dados-reais.png`, `tf5002-3-usuario-de-area.png`, `tf5002-4-negativa-valor.png` |
| Relatório | `05_entregas/T-F5-02-cartao-dados-reais.md` |

Nenhuma coleção, campo ou migration criada. A rota de diagnóstico usada no troubleshooting foi
**removida** (v0.0.296) e a remoção foi conferida: responde 404.
