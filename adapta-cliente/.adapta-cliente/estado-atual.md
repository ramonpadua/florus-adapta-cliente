# Estado atual — Adapta Cliente

- task_id: T-F4-004 (pagamento, pendência e conciliação com o Financeiro — SPEC-4-002, onda 4)
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-002-amostra-cobranca-conciliacao.md
- etapa: aguardando_teste_humano
- autorizacao_implementacao: confirmada 30/11/2026 — "Autorizo implementar a T-F4-004 com estas respostas": (1) quem confirma o pagamento é o próprio vendedor, com comprovante OPCIONAL; (2) o Financeiro confere no sistema dele; (3) divergência: o pedido espera; (4) os R$ 300 são registrados no sistema e aplicados no fechamento
- teste_humano: pendente — roteiro de leitura de 5 passos entregue em 30/11
- verificacao_automatica: passou — TDD **54/54 PASS** (scripts/tf4004-tdd.py) em cenário de ensaio próprio; v0.0.245 com QA ok; migration 0052 conferida NO SCHEMA (coleção movimentos_cobranca criada, 5 campos de pagamento em cobrancas, índice único por amostra criado DE VERDADE, 6 alçadas de dinheiro). ACHADO: o índice único `idx_cobranca_por_amostra` da T-F4-003 NUNCA existia no banco — o save falhava com as 10 linhas excedentes (valor 0) e o índice era descartado em silêncio; a proteção contra cobrar duas vezes não estava valendo. Corrigido na 0052: as excedentes passaram ao estado próprio `excedente_modelo_antigo` (nada apagado) e o índice único agora existe, com filtro.
- aprendizado: pendente de captura ao concluir.
- ultima_acao: T-F4-004 implementada em 30/11 (v0.0.242→245). Entrega: coleção `movimentos_cobranca` (o livro do dinheiro — uma linha por ato), 5 campos de pagamento em `cobrancas`, lista configurada de confirmadores em `config_cobranca`, 6 alçadas novas, hook `cobranca_movimentos.js` com 5 rotas (leitura do dinheiro, confirmar pagamento, pendência, crédito/reembolso, conciliação) e o bloco "Dinheiro desta amostra" dentro do cartão da Fila, logo abaixo da amostra aprovada.
- proxima_acao: aguardar o teste humano do champion (roteiro de leitura de 5 passos) para concluir a T-F4-004
- atualizado_em: 2026-11-30T08:45:00-03:00

---
## Fechamento da Fase 3 (25/11)
- Revisão do consultor (Ramon Pádua): 8/8 evidências e aceites conferidos no repositório; ensaio do fluxo completo com caso real (Maria Erotides SA) aprovado etapa por etapa em 25/11; check-fase-3.md assinado com active-sha256=0e2f0042bd34b01654cb834d95a5852458c45a64069cd22991b51a0fc3e90199.
- Pendências com dono que seguem: P1 conteúdo dos 5 blocos do folder (champion/marketing/regulatório), P2 amostras reais da Maria (vendedor, no aceite), P3 idempotência de envio por texto livre (consultor + champion — vira T-F4-007), P4 20 eventos de TDD sem referência (interno), P5 3 blocos complementares da proposta (alerta).
- Fase 3 arquivada em 05_entregas/fase-3/ (fase.md, 4 SPECs com a emenda E-F3-20261030-01, README, manifesto adapta-phase-closure/v1 e check).
