# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas)
- task_id: **T-F5-08 — Revalidar proposta e encaminhamentos**
- champion: Fábio
- spec: **SPEC-5-003** (Validação transversal), lida da cópia `work/fase5/spec-5-003-validacao-transversal.md`
- etapa: **aguardando_teste_humano**
- autorizacao_implementacao: **confirmada 09/12/2026 11:00** — *"Pode implementar"*
- teste_humano: **pendente**
- verificacao_automatica: **passou** — v0.0.318→320. `tf5008-tdd` **20/20** (Trilha honesta), `tf5008-fila-tdd` **8/8** (Fila limpa), `tf5008-f3f4` **60/60** (matriz F3/F4 incl. atraso→escalonamento→timeout→reabertura no MESMO ciclo), `tf5008-prova-tela` **22/22**. Regressões: **44/44** (T-F4-006), **37/37** (T-F5-04), **23/23** (T-F5-03), **22/22** (T-F5-05 TDD), **22/22** (T-F5-06 TDD), **21/21** (T-F5-06 trava); telas **27/27**, **22/22**, **33/33**, **19/19**. QA do Skip verde em 318/319/320.
- aprendizado: pendente (capturar na conclusão)
- ultima_acao: T-F5-08 **implementada** (v0.0.320). Quatro defeitos reais corrigidos: (A) evento de sucesso da Trilha gravado ANTES de `e.next()` — 53 eventos × 41 envios, `2026-0094` com 2 eventos e 1 envio; agora só grava depois do envio existir; (B) consequência de A, 4 folders com evento de sucesso e zero envio; (C) Fila mostrava pedido arquivado e não reconhecia `CICLO` — 8 abertas, 6 de pedidos arquivados → agora 1 (a da Maria); (D) tela de Encaminhamentos não filtrava `CICLO` (9 registros de ensaio) e o menu somava `escalar`+`atrasados`, contando o mesmo caso duas vezes (menu 2 × tela 1) → agora união `para_atencao` e menu 1 = lista 1.
- proxima_acao: **aguardar o teste humano do champion** (4 passos) e o aceite; nada mais é alterado até lá.
- regra: T-F5-08 é **regressão**, não construção. Cada item da matriz termina PASS / FALHA / NÃO TESTADO / NÃO APLICÁVEL. **NÃO TESTADO declarado:** donos reais das 9 áreas (pendência do champion).
- continuidade: versão vigente **0.0.320**; o código no repositório de documentos é anterior.
- atualizado_em: 2026-12-09T11:40:00-03:00

## T-F5-08 — o que foi provado (matriz)

| Item | Resultado | Evidência |
|---|---|---|
| F3 proposta: montagem, revisão, envio | **PASS** | F3.1–F3.15 |
| F3 negativas: rascunho, duplicidade, substituído | **PASS** | F3.6, F3.13, F3.18, F3.19 |
| F4 próxima ação nasce do envio | **PASS** | F4.1–F4.3 |
| F4 amostra → cobrança observada → pagamento libera | **PASS** | F4.6–F4.12 |
| F4 áreas: encaminhar, recusar com motivo, concluir | **PASS** | F4.15–F4.20, F4.32–F4.34 |
| F4 **atraso → escalonamento → timeout → reabertura** no mesmo ciclo | **PASS** | F4.21–F4.31 — o que a T-F4-008 não percorreu |
| F4 acesso: outra área 403, papel sem posse negado | **PASS** | F4.35–F4.39 |
| Trilha: evento de sucesso == envio gravado | **PASS** | tf5008-tdd 11, 12, 16, 17, 18 |
| Fila: sem pedido arquivado, sem `CICLO`, menu == lista | **PASS** | tf5008-fila-tdd 1–8 |
| **Donos reais das 9 áreas** | **NÃO TESTADO** | pendência do champion; provado só com usuário de ensaio |

## Defeitos novos encontrados e corrigidos nesta task

1. **Trilha registrava envio que não houve** (`registro_envios.js`): evento de sucesso antes de `e.next()`. 53 eventos × 41 envios; `2026-0094` com 2 eventos e 1 envio; 4 folders (`FOLD-2026-0012/-0014/-0015/-0016`) com evento e zero envio.
2. **Fila com pedido arquivado e `CICLO`** (`fila_oportunidades.js`): 8 abertas, 6 de pedidos arquivados. Agora 1.
3. **Encaminhamentos sem filtro de demonstração** (`handoff_atraso.js`, `handoff_decisao.js`): 9 registros de ensaio na tela dele, com botões Escalar/Reabrir. Agora 1 real.
4. **Menu contava o mesmo caso duas vezes** (`Layout.tsx` + `handoff_atraso.js`): somava `escalar` + `atrasados`, que se sobrepõem — menu 2, tela 1. Agora união `para_atencao`, menu 1 = lista 1.

## Resíduos declarados (não apagados)

- 4 usuários `ENSAIO T508 (Área Técnica)` — **delete exige superusuário** (403); ficam declarados para o Fábio remover no painel.
- Pedidos `CICLO-T508-*` arquivados por ID (9 criados, 1 vivo arquivado agora).
- Propostas de ensaio marcadas `substituida` / `substituido_por='ENSAIO-T-F5-08'` (retenção de envio impede apagar).
- Diferença **histórica** da Trilha (13) **não foi reescrita** — as 53 linhas antigas ficam; a correção impede diferença NOVA.

## Lacuna documental do consultor (continua)

As três SPECs da Fase 5 (5-001, 5-002, 5-003) **não estão em `04_fase-atual/specs/`** — a pasta só tem as da Fase 4.
