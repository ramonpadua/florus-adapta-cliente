# Estado atual — Adapta Cliente

- task_id: T-F4-005 (handoff com pacote mínimo para as áreas — SPEC-4-003, onda 5)
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-003-handoff-pacote-minimo.md
- etapa: aguardando_teste_humano
- autorizacao_implementacao: confirmada 04/12/2026 — "Faça a implementação de todas as áreas. Peça para mim as informações que faltaram para você concluir as tarefas." Ampliação autorizada sobre a SPEC-4-003: 10 áreas (não 4).
- teste_humano: pendente — roteiro de 5 passos entregue em 04/12/2026
- verificacao_automatica: passou — bateria **18/18** (envio, duplicidade, pendência nomeada, pacote e prazo, permissão por área, aceite, recusa com motivo, conclusão, trilha); migrations 0056–0058 conferidas **no schema** (2 coleções, 10 áreas, 4 alçadas, carimbos). v0.0.254 com QA verde.
- aprendizado: pendente
- ultima_acao: implementada a T-F4-005 (v0.0.250–254): coleções `areas_handoff` e `handoffs`, campo `users.areas`, 4 alçadas fail-closed, hook `handoff_areas.js` com 4 rotas e o bloco "Encaminhamento para as áreas" dentro do pedido. Prova de tela NÃO concluída (automação não abriu o detalhe do pedido).
- proxima_acao: receber do champion os responsáveis e prazos de cada área para o teste humano
- atualizado_em: 2026-12-04T17:10:00-03:00

---
## Defeitos meus encontrados nesta task (todos corrigidos)
1. `select areas` em `users` com `maxSelect: 20` e `values: []` — o PocketBase recusa: exige `maxSelect: 1` e valores. Passou a uma área por pessoa, com as 10 semeadas.
2. `matriz_alcadas` exige `superficie` — as 4 alçadas novas nasceram sem ela e a migration falhava. Corrigido com `superficie: 'handoff'`.
3. `sort '-created'` em coleções criadas sem carimbos: erro "invalid sort field created". **Esta é a lição da T-F4-003 voltando** — coleção nova precisa de `created`/`updated`; a 0058 os adiciona e a ordenação passou a usar `pedido_id`.
4. O índice único `(pedido_id, area)` funcionou, mas a mensagem ao gestor saía como "não foi possível gravar" em vez de "já existe encaminhamento". A mensagem clara vem da checagem antes da gravação, que também foi implementada.

---
## Aguardando do champion para concluir o teste
- **Responsável de cada uma das 10 áreas** (nome) e **e-mail** de quem for usar o sistema.
- **Prazo padrão por área** (em dias), ou um único provisório.
- Sem responsável, o sistema **não encaminha** e mostra a área como pendência nomeada — que é o desenho previsto pela SPEC (CA-4-015), não um remendo.

---
## Fechamento da T-F4-004 (30/11)
- Aceite: "Está no ponto, pode concluir a T-F4-004". Relatório em `05_entregas/T-F4-004-pagamento-pendencia-conciliacao.md`. Fase 4: 4/9.
- Defeitos corrigidos naquela task: índice único `idx_cobranca_por_amostra` que **nunca existiu**; ciclo do boleto construído sem necessidade e removido a pedido dele; tipo de movimento `boleto` sobrando.

---
## Fechamento da Fase 3 (25/11)
- Revisão do consultor (Ramon Pádua): 8/8 evidências e aceites conferidos; check-fase-3.md assinado; Fase 3 arquivada em 05_entregas/fase-3/.
