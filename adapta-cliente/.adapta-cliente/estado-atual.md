# Estado atual — Adapta Cliente

- task_id: **T-F4-006** — atraso, timeout, escalonamento e reabertura de handoff (SPEC-4-003, onda 6)
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-003-handoff-pacote-minimo.md
- etapa: **aguardando_teste_humano**
- autorizacao_implementacao: confirmada 05/12/2026 13:59 — "Autorizo implementar a T-F4-006 com as respostas do formulário": escala gestor + dono da área; escalonamento 1 dia após o prazo; expiração 3 dias após o prazo; prazo único de 5 dias nas 10 áreas; reabertura por gestor/admin e pelo dono da área
- teste_humano: pendente — implementação entregue em 05/12/2026 (v0.0.267–274), aguardando o teste do Fábio
- verificacao_automatica: passou — TDD 44/44 (`scripts/tf4006-tdd.py`); QA do Skip verde em 9 versões (v0.0.267–274); migrations 0061–0064 conferidas no schema; prova em tela em `artifacts/tf4006-tela-encaminhamentos.png` e `artifacts/tf4006-pedido-encaminhamento.png`
- aprendizado: pendente (depois do aceite)
- ultima_acao: T-F4-006 implementada — atraso, escalonamento, timeout, reabertura, ajuste de prazo e a tela Encaminhamentos; 3 defeitos reais encontrados e corrigidos (users.areas fechada, arquivado ocupando a vaga da área, escalada antes do prazo)
- proxima_acao: Fábio executar o roteiro de teste humano e declarar o resultado — não concluir sem isso
- atualizado_em: 2026-12-05T14:30:00-03:00

---

## T-F4-006 — IMPLEMENTADA, AGUARDANDO TESTE (05/12/2026, v0.0.267–274)

**Respostas do champion (formulário de 05/12):** escala para gestor + dono da área · escalonamento 1 dia depois do prazo · expiração 3 dias depois do prazo · prazo único de 5 dias nas 10 áreas · reabre gestor/admin e o dono da área.

**O que entrou:**
- Migration 0061: estado `expirado`, carimbos (`escalado_em`, `escalado_para`, `motivo_escalonamento`, `escalonamentos`, `expira_em`, `expirado_em`, `reaberto_em`, `reaberto_por`, `motivo_reabertura`), coleção `config_handoff` semeada, `auditoria.handoff_id_ref`, prazo 5 nas 10 áreas, 3 alçadas.
- Migration 0062: alçada `ajustar_prazo_handoff` (gestor) — a 0061 já estava aplicada.
- Migration 0063: `users.areas` de `select` para `text` (a área é configurável; com select ninguém podia ser de área nova).
- Migration 0064: o índice do encaminhamento ativo ignora `arquivado`.
- Hooks: `handoff_atraso.js` (`/handoff-atrasos`, `/handoff/escalar`, `/handoff/reabrir`), `handoff_config.js` (`/handoff-config`, `/handoff/configurar`), `handoff_prazo.js` (`/handoff/ajustar-prazo`), `handoff_historico.js` (`/handoff-histórico`).
- `handoff_areas.js`: atraso calculado no servidor dentro de `/handoff-pedido`.
- Telas: `EncaminhamentosPainel` nova, no menu com contador; bloco de atraso/escalar/reabrir no cartão de cada área.

**Defeitos meus encontrados no caminho:** `users.areas` fechada em select; arquivado bloqueando novo encaminhamento da área; botão Escalar habilitado antes do prazo; cabeçalho dizendo que 3 dias era o prazo (é a expiração); área de ensaio ativa aparecendo na tela dele; JSX do bloco quebrado em três edições.

**Resíduo declarado:** encaminhamentos e pedidos de ensaio (`PROVA-T6-*`) arquivados; áreas `teste_t6_*` desativadas. Nada apagado.

**Relatório:** `05_entregas/T-F4-006-handoff-atraso-timeout-reabertura.md` (publicado).

---

## Publicação (estado em 05/12)

- **Publicado no repositório:** este estado e o relatório da task.
- **Atualizado no clone, AINDA NÃO publicado:** `04_fase-atual/fase.md` (marcação da T-F4-006 e as respostas dele), `STATUS.md` (bloco de 05/12) e `changelog.md` (entrada da task). Publicar **um arquivo por commit**, conferindo o `size` da resposta com o `wc -c` local.

---

## Histórico

- T-F4-005 concluída 05/12 (v0.0.250–266) — `05_entregas/T-F4-005-handoff-pacote-minimo.md`.
- T-F4-004 concluída 30/11 · T-F4-003 27/11 · T-F4-002 26/11 · T-F4-001 26/11.
- Fase 3 fechada 25/11 pelo consultor (Ramon Pádua), arquivada em `05_entregas/fase-3/`.

## Contagem da fase

| Task | Estado |
|---|---|
| T-F4-001 · próxima ação e fila | concluída 26/11 |
| T-F4-002 · lembrete, adiar, encerrar, reabrir | concluída 26/11 |
| T-F4-003 · aceite de amostra e cobrança | concluída 27/11 |
| T-F4-004 · pagamento e conciliação | concluída 30/11 |
| T-F4-005 · handoff com pacote mínimo | concluída 05/12 |
| **T-F4-006 · atraso, timeout, escalonamento** | **implementada, aguardando teste 05/12** |
| T-F4-007 · chave estável de destinatário | a iniciar |
| T-F4-008 · demonstração do ciclo real | a iniciar |
| T-F4-009 · revisão do consultor | a iniciar |

**Fase 4: 5 de 9 concluídas; a 6ª implementada e aguardando o teste.**
