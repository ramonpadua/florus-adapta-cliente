# Estado atual — Adapta Cliente

- task_id: T-F4-004 (pagamento, pendência e conciliação com o Financeiro — SPEC-4-002, onda 4)
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-002-amostra-cobranca-conciliacao.md
- etapa: aguardando_teste_humano
- autorizacao_implementacao: confirmada 30/11/2026 — "Autorizo implementar a T-F4-004 com estas respostas" (vendedor confirma, comprovante opcional; Financeiro confere no sistema dele; divergência = pedido espera; desconto registrado e aplicado no fechamento). CORREÇÃO do mesmo dia: formas de pagamento são PIX, BOLETO e CARTÃO DE CRÉDITO — nunca dinheiro; no boleto o gestor confere o extrato e registra; pagamento confirmado libera o envio da amostra.
- teste_humano: aprovado em 30/11 na primeira rodada ("Tudo está conforme você descreveu") COM a consideração que corrigiu a regra de dinheiro; aguardando o teste da correção
- verificacao_automatica: passou — correção de 30/11 provada em **17/17** (scripts/tf4004b-formas-boleto.py): dinheiro e transferência recusados, vendedor emite e envia o boleto mas NÃO confirma, gestor confirma o boleto, envio liberado ao confirmar, PIX e cartão aceitos. Anterior: TDD 54/54 em cenário próprio; v0.0.246 com QA ok; migrations 0052 e 0053 conferidas NO SCHEMA (movimentos_cobranca, campos de boleto e envio, formas pix/boleto/cartao_credito, índice único por amostra criado DE VERDADE, 6 alçadas de dinheiro).
- aprendizado: pendente de captura ao concluir.
- ultima_acao: correção da consideração de 30/11 implementada (v0.0.246). Formas de pagamento passaram a PIX, boleto e cartão de crédito — `dinheiro`, `transferencia` e `outro` saíram do sistema. Boleto ganhou caminho próprio: o vendedor emite e registra o envio, o gestor confere o extrato e registra o pagamento (vendedor tentando confirmar boleto recebe 403 com o motivo). Pagamento confirmado grava `envio_liberado` e a rota `/cobranca/envio-amostra` responde se a amostra pode ser enviada.
- proxima_acao: aguardar o teste humano da correção (formas de pagamento e caminho do boleto) para concluir a T-F4-004
- atualizado_em: 2026-11-30T10:35:00-03:00

---
## Fechamento da Fase 3 (25/11)
- Revisão do consultor (Ramon Pádua): 8/8 evidências e aceites conferidos no repositório; ensaio do fluxo completo com caso real (Maria Erotides SA) aprovado etapa por etapa em 25/11; check-fase-3.md assinado com active-sha256=0e2f0042bd34b01654cb834d95a5852458c45a64069cd22991b51a0fc3e90199.
- Pendências com dono que seguem: P1 conteúdo dos 5 blocos do folder (champion/marketing/regulatório), P2 amostras reais da Maria (vendedor, no aceite), P3 idempotência de envio por texto livre (consultor + champion — vira T-F4-007), P4 20 eventos de TDD sem referência (interno), P5 3 blocos complementares da proposta (alerta).
- Fase 3 arquivada em 05_entregas/fase-3/ (fase.md, 4 SPECs com a emenda E-F3-20261030-01, README, manifesto adapta-phase-closure/v1 e check).
