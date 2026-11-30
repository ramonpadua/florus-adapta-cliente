# Estado atual — Adapta Cliente

- task_id: nenhuma (T-F4-004 concluída em 30/11/2026)
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-002-amostra-cobranca-conciliacao.md
- etapa: sem_task
- autorizacao_implementacao: confirmada 30/11/2026 — "Autorizo implementar a T-F4-004 com estas respostas": (1) quem confirma o pagamento é o próprio vendedor, com comprovante OPCIONAL; (2) o Financeiro confere no sistema dele; (3) divergência: o pedido espera; (4) os R$ 300 são registrados no sistema e aplicados no fechamento
- teste_humano: APROVADO em 30/11 — "Está no ponto, pode concluir a T-F4-004". Em duas rodadas: a primeira aprovou o bloco e trouxe a consideração das formas de pagamento (BOLETO, CARTÃO ou PIX — nunca dinheiro; boleto o GESTOR registra, que confere o extrato; pagamento confirmado LIBERA O ENVIO); a segunda pediu SIMPLIFICAÇÃO do boleto ("basta apenas deixar um campo que o pagamento foi feito por boleto... com controle, mas simples e fácil de usar") e aprovou o resultado.
- verificacao_automatica: passou — revalidação de fechamento do ciclo inteiro em **12/12** (cenário novo); TDD 54/54 + 17/17 (formas) + 9/9 (simplificação); migrations 0052–0055 conferidas **no schema**; índice anti-duplicidade comprovado no banco. v0.0.249 com QA verde.
- aprendizado: capturado:06_notas/aprendizado-continuo/AP-2026-11-30-1100-documento-nascido-fora-do-sistema.md
- ultima_acao: T-F4-004 CONCLUÍDA (v0.0.242–249). Relatório em `05_entregas/T-F4-004-pagamento-pendencia-conciliacao.md`. Caso real da Maria Erotides SA (COB-2026-0031) intocado: `observada`, sem pagamento, sem movimento.
- proxima_acao: T-F4-005 (handoff com pacote mínimo para P&D, Regulatório, PCP e Produção) — aguardando autorização do champion; não abrir sozinho
- atualizado_em: 2026-11-30T11:10:00-03:00

---
## Fechamento da Fase 3 (25/11)
- Revisão do consultor (Ramon Pádua): 8/8 evidências e aceites conferidos no repositório; ensaio do fluxo completo com caso real (Maria Erotides SA) aprovado etapa por etapa em 25/11; check-fase-3.md assinado com active-sha256=0e2f0042bd34b01654cb834d95a5852458c45a64069cd22991b51a0fc3e90199.
- Pendências com dono que seguem: P1 conteúdo dos 5 blocos do folder, P2 amostras reais da Maria, P3 idempotência de envio por texto livre (vira T-F4-007), P4 20 eventos de TDD sem referência (interno), P5 3 blocos complementares da proposta (alerta).
- Fase 3 arquivada em 05_entregas/fase-3/.

---
## Fechamento da T-F4-004 (30/11)
- Aceite: "Está no ponto, pode concluir a T-F4-004".
- Três defeitos meus corrigidos na execução: o índice único `idx_cobranca_por_amostra` da T-F4-003 **nunca existiu** no banco (gravações falhavam em silêncio) — agora existe e está conferido no schema; o ciclo do boleto foi construído sem necessidade e removido a pedido dele; o tipo de movimento `boleto` sobrou no schema e saiu na migration 0055.
- No fechamento, meu primeiro teste reprovou 4 critérios em cadeia porque rodei "resolver pendência" com o **vendedor** — a alçada é **gestor**. Sistema certo, teste errado: refeito 12/12.
