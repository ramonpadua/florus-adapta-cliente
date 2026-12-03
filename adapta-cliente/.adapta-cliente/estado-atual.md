# Estado atual — Adapta Cliente

- task_id: T-F4-005 (handoff com pacote mínimo para as áreas — SPEC-4-003, onda 5)
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-003-handoff-pacote-minimo.md
- etapa: aguardando_autorizacao
- autorizacao_implementacao: parcial — 03/12/2026 o champion decidiu "vou chamar os donos das áreas para responder o pacote": a implementação espera as respostas dos donos de P&D, Regulatório, PCP e Produção. Nada foi implementado.
- teste_humano: pendente
- verificacao_automatica: pendente
- aprendizado: pendente
- ultima_acao: 03/12/2026 — o champion optou por consultar os donos das áreas antes de definir o pacote mínimo; pedido de resposta por área preparado para ele encaminhar. Nenhuma alteração no produto.
- proxima_acao: receber as respostas dos donos das áreas; se demorarem, o champion pode liberar a construção com os campos do pedido e corrigir na tela depois
- atualizado_em: 2026-12-03T07:35:00-03:00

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
## Aguardando para a T-F4-005 (aberto em 03/12/2026)
- **Pacote mínimo de cada área** — pergunta encaminhada aos donos de P&D/Laboratório, Regulatório/Qualidade, PCP e Produção.
- **Responsável de cada área + e-mail** — para criar o acesso da pessoa com a área certa (não existe papel de área no sistema; o acesso será por lista no cadastro).
- **Prazo padrão por área** — ou um único enquanto não definirem.
- **Divisão com a T-F4-006** — atraso, escalonamento, timeout e reabertura ficam na próxima task.
- **Caminho alternativo se demorar:** construir com os campos que o pedido já tem e corrigir o texto na tela depois.
