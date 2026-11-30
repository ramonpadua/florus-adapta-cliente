# Estado atual — Adapta Cliente

- task_id: T-F4-004 (pagamento, pendência e conciliação com o Financeiro — SPEC-4-002, onda 4)
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-002-amostra-cobranca-conciliacao.md
- etapa: aguardando_teste_humano
- autorizacao_implementacao: confirmada 30/11/2026 — responded as quatro perguntas (vendedor confirma, comprovante opcional; Financeiro confere no sistema dele; divergência = pedido espera; desconto registrado e aplicado no fechamento). Correções do mesmo dia: formas são PIX, boleto e cartão — nunca dinheiro; boleto quem registra é o gestor; pagamento confirmado libera o envio; e o boleto NÃO tem ciclo no sistema (gerado no site do Banco).
- teste_humano: aprovado em 30/11 na primeira rodada ("Tudo está conforme você descreveu") + duas considerações incorporadas (formas/boleto e simplificação). Aguardando o teste final.
- verificacao_automatica: passou — simplificação de 30/11 provada em **9/9**: dinheiro recusado, vendedor não registra boleto (403), gestor registra o boleto em **um passo**, envio liberado, campos de ciclo do boleto e rota `/cobranca/emitir-boleto` removidos. Antes: TDD 54/54 e 17/17. v0.0.248 com QA verde; migrations 0052–0054 conferidas NO SCHEMA.
- aprendizado: pendente de captura ao concluir.
- ultima_acao: SIMPLIFICAÇÃO de 30/11 (v0.0.248) — o champion pediu: "não precisa fazer todo esse controle com o boleto. Basta apenas deixar um campo que o pagamento foi feito por boleto. Preciso da sua inteligência para criar um sistema funcional, com controle, mas simples e fácil de usar". Saíram os 5 campos de ciclo do boleto (emissão, vencimento, linha, envio) e a rota `/cobranca/emitir-boleto`; ficou a **forma de pagamento** (PIX · boleto · cartão) e a alçada de que boleto quem registra é o gestor, que vê o extrato. Formas `dinheiro`, `transferencia` e `outro` continuam fora. Pagamento confirmado segue liberando o envio da amostra.
- proxima_acao: aguardar o teste humano final da T-F4-004 para concluir e seguir para a T-F4-005
- atualizado_em: 2026-11-30T10:55:00-03:00

---
## Fechamento da Fase 3 (25/11)
- Revisão do consultor (Ramon Pádua): 8/8 evidências e aceites conferidos no repositório; ensaio do fluxo completo com caso real (Maria Erotides SA) aprovado etapa por etapa em 25/11; check-fase-3.md assinado com active-sha256=0e2f0042bd34b01654cb834d95a5852458c45a64069cd22991b51a0fc3e90199.
- Pendências com dono que seguem: P1 conteúdo dos 5 blocos do folder, P2 amostras reais da Maria, P3 idempotência de envio por texto livre (vira T-F4-007), P4 20 eventos de TDD sem referência (interno), P5 3 blocos complementares da proposta (alerta).
- Fase 3 arquivada em 05_entregas/fase-3/.
