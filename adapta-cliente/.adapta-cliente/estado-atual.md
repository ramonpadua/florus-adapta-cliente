# Estado atual — Adapta Cliente

- task_id: T-F4-005 (handoff com pacote mínimo para as áreas — SPEC-4-003, onda 5)
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-003-handoff-pacote-minimo.md
- etapa: aguardando_autorizacao
- autorizacao_implementacao: ausente — análise entregue em 30/11/2026, aguardando "posso implementar"
- teste_humano: pendente
- verificacao_automatica: pendente
- aprendizado: pendente
- ultima_acao: análise da T-F4-005 concluída e entregue (30/11) — 6 achados de estado real: não existe coleção de handoff, não existe papel de área (só vendedor/gestor/admin), nenhum usuário pertence a área, 33 alçadas e nenhuma de handoff, 129 aceites e todos de ensaio, 1 cobrança real (COB-2026-0031)
- proxima_acao: aguardar autorização para implementar
- atualizado_em: 2026-11-30T12:30:00-03:00

---
## Fechamento da Fase 3 (25/11)
- Revisão do consultor (Ramon Pádua): 8/8 evidências e aceites conferidos no repositório; ensaio do fluxo completo com caso real (Maria Erotides SA) aprovado etapa por etapa em 25/11; check-fase-3.md assinado com active-sha256=0e2f0042bd34b01654cb834d95a5852458c45a64069cd22991b51a0fc3e90199.
- Pendências com dono que seguem: P1 conteúdo dos 5 blocos do folder, P2 amostras reais da Maria, P3 idempotência de envio por texto livre (vira T-F4-007), P4 20 eventos de TDD sem referência (interno), P5 3 blocos complementares da proposta (alerta).
- Fase 3 arquivada em 05_entregas/fase-3/.

---
## Fechamento da T-F4-004 (30/11)
- Aceite: "Está no ponto, pode concluir a T-F4-004". Relatório em `05_entregas/T-F4-004-pagamento-pendencia-conciliacao.md`. Fase 4: 4/9.
- Três defeitos meus corrigidos na execução: o índice único `idx_cobranca_por_amostra` da T-F4-003 **nunca existiu** no banco (gravações falhavam em silêncio) — agora existe e está conferido no schema; o ciclo do boleto foi construído sem necessidade e removido a pedido dele; o tipo de movimento `boleto` sobrou no schema e saiu na migration 0055.
- No fechamento, meu primeiro teste reprovou 4 critérios em cadeia porque rodei "resolver pendência" com o **vendedor** — a alçada é **gestor**. Sistema certo, teste errado: refeito 12/12.

---
## Decisões abertas da T-F4-005 (perguntadas ao champion em 30/11)
- Pacote mínimo por área (P&D/Laboratório, Regulatório/Qualidade, PCP, Produção): rascunho montado a partir do que o sistema já tem, aguardando correção dele.
- Responsáveis de cada área e e-mail de cada um, para criar o acesso com a área certa.
- Prazo padrão por área (ou um único enquanto não definirem).
- Divisão de escopo com a T-F4-006: atraso, escalonamento, timeout e reabertura ficam na próxima task.
