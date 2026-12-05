# Estado atual — Adapta Cliente

- task_id: **nenhuma ativa** (T-F4-006 concluída em 05/12/2026)
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-003-handoff-pacote-minimo.md
- etapa: **concluida**
- autorizacao_implementacao: confirmada 05/12/2026 13:59 — "Autorizo implementar a T-F4-006 com as respostas do formulário": escala gestor + dono da área; escalonamento 1 dia após o prazo; expiração 3 dias após o prazo; prazo único de 5 dias nas 10 áreas; reabertura por gestor/admin e pelo dono da área
- teste_humano: **APROVADO em 05/12/2026** — **"Funcionou"**, depois do roteiro em tela (atraso no cartão, escalada registrada para gestor + dono da área, histórico com os dois eventos)
- verificacao_automatica: passou — TDD **44/44** (`scripts/tf4006-tdd.py`, cenário próprio `PROVA-T6-*`); QA do Skip verde em 9 versões (v0.0.267–274); migrations **0061–0064 conferidas no schema**; prova em tela em `artifacts/tf4006-tela-encaminhamentos.png` e `artifacts/tf4006-pedido-encaminhamento.png`
- aprendizado: capturado:06_notas/aprendizado-continuo/AP-2026-12-05-1600-lista-fechada-do-lado-que-devia-ser-aberta.md
- ultima_acao: T-F4-006 CONCLUÍDA (v0.0.267–274). Fase 4 em **6/9 (67%)**. Demonstração da PCP (HND-2026-0023) arquivada depois do aceite; registros publicados (relatório, fase.md, STATUS, changelog).
- proxima_acao: T-F4-007 (idempotência de envio — chave estável de destinatário, pendência P3 da Fase 3) — aguardando autorização do champion; não abrir sozinho
- atualizado_em: 2026-12-05T16:20:00-03:00

---

## T-F4-006 — CONCLUÍDA (05/12/2026, v0.0.267–274)

**Respostas do champion (formulário de 05/12):** escala para gestor + dono da área · escalonamento 1 dia depois do prazo · expiração 3 dias depois do prazo · prazo único de 5 dias nas 10 áreas · reabre gestor/admin e o dono da área. Todas viraram parâmetro em `config_handoff`, com troca auditada.

**O que ficou:**
- Atraso calculado **no servidor** (`/handoff-atrasos` e dentro de `/handoff-pedido`); a tela não recalcula.
- Escalada registrada com motivo e destino (gestor + dono da área), na Trilha.
- Expiração sem resposta em 3 dias → estado `expirado`, que **libera a vaga** da área. Sem job em segundo plano: aplicada na leitura e no primeiro ato.
- Reabertura de recusado/concluído/expirado com motivo ≥10 e histórico preservado.
- Prova negativa: quem não é da área recebe 403 e a tentativa vai para a Trilha como `negado`.
- **Ajuste do prazo combinado** (`/handoff/ajustar-prazo`, gestor, motivo) — sem ele, encaminhamento já vencido não tinha como ser registrado.
- Tela **Encaminhamentos** no menu com contador, e o atraso/ações no cartão da área dentro do pedido.

**Migrations:** 0061 (estado + carimbos + config + alçadas + prazo 5) · 0062 (alçada de ajustar prazo) · 0063 (`users.areas` de select para texto) · 0064 (índice ignora arquivado).

**Defeitos reais corrigidos:** `users.areas` fechada · arquivado ocupando a vaga da área · Escalar habilitado antes do prazo. **Defeitos meus de tela:** prazo escrito errado no cabeçalho · `undefined` por `config_atraso` incompleto · JSX quebrado · área de ensaio visível.

**Resíduo declarado:** encaminhamentos e pedidos de ensaio (`PROVA-T6-*`) **arquivados**; áreas `teste_t6_*` **desativadas**; demonstração da PCP (HND-2026-0023) **arquivada** depois do aceite. Nada apagado.

**Relatório:** `05_entregas/T-F4-006-handoff-atraso-timeout-reabertura.md`.

---

## Aprendizado — T-F4-006

**A lista configurável de um lado e fechada do outro não é configurável.** `areas_handoff` aceitava área nova desde a T-F4-005, mas `users.areas` era `select` com as 10 semeadas: a área existia e **ninguém podia ser dela**. O TDD pegou porque a prova de permissão por área não podia ser montada. **Regra de bolso: quando uma lista é declarada configurável, procurar TODOS os lugares que copiam essa lista** — schema, `values` de select, enum de hook, validação de tela.

**Registro arquivado não pode segurar vaga.** A limpeza manda arquivar, nunca apagar — mas o índice de unicidade não sabia disso e um registro de ensaio arquivado bloqueou um envio real. **Regra de bolso: ao criar índice único parcial, perguntar quais estados E flags significam "fora de circulação".**

**A mesma regra em duas telas precisa ser a mesma regra.** O botão Escalar nasceu habilitado no cartão novo e desabilitado no antigo — mesma task, duas implementações. A regra do champion é 1 dia **depois** do prazo.

**Teste que falha pode estar certo sobre o sistema e errado sobre si mesmo.** 13 falhas na primeira rodada: 5 eram do meu teste (ajuste de prazo calculado sobre um prazo que ainda era futuro; token do vendedor carregando a área de antes da atribuição). Separar "o sistema está errado" de "o meu cenário está errado" antes de corrigir evitou consertar o que não estava quebrado.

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
| **T-F4-006 · atraso, timeout, escalonamento** | **concluída 05/12** |
| T-F4-007 · chave estável de destinatário | a iniciar |
| T-F4-008 · demonstração do ciclo real | a iniciar |
| T-F4-009 · revisão do consultor | a iniciar |

**Fase 4: 6 de 9 concluídas (67%).**

## Pendências abertas (com dono)

1. **Responsável de cada uma das 10 áreas** — o prazo já é 5 dias; sem dono o sistema não encaminha e mostra pendência nomeada. Dono: champion.
2. **Lote e validade da amostra ACE-2026-0037** em branco. Dono: champion.
3. Responsável do **HND-2026-0014** ainda com o texto de teste "Teste do nome da pessoa" — a coleção tem `updateRule: null`, então a troca é por migration ou pelo painel. Dono: champion (informar o nome).
