# STATUS — Projeto Florus Brasil — Processo Comercial

> **Atualizado em:** 2026-11-30 (T-F4-004 concluída, v0.0.249) · **Por:** consultoria Adapta

**Repo do cliente:** https://github.com/fnavaar/florus-adapta-cliente
**Sistema:** https://florus-df143--preview.goskip.app (preview) · https://florus-df143.goskip.app (produção, só após publish)
**Projeto no Skip:** 51606

## Resumo

- **Fase atual:** 4 — Follow-up, amostra, cobrança, aceite e handoffs · **liberada em 2026-11-25** · **4 das 9 concluídas (44%)** · próxima: **T-F4-005** (handoff com pacote mínimo para as áreas)
- **30/11/2026 — T-F4-004 CONCLUÍDA (v0.0.242–249):** descrita abaixo.

## Detalhe das entregas recentes

(As entradas completas por data ficam no `changelog.md`. Aqui fica o que uma pessoa nova precisa saber.)

## Tabela de tasks concluídas

| Task | Data | O que entregou | Evidência |
|---|---|---|---|
| T-F4-004 | 30/11/2026 | Dinheiro da amostra em movimentos (pagamento, pendência, resolução, crédito, reembolso); formas PIX/boleto/cartão sem ciclo de boleto; divergência vira pendência com dono e prazo e o pedido espera; pagamento confirmado libera o envio; conciliação em leitura para gestor/admin | TDD 54/54 + 17/17 + 9/9 + revalidação 12/12, migrations 0052–0055 conferidas no schema, índice anti-duplicidade comprovado (`05_entregas/T-F4-004-pagamento-pendencia-conciliacao.md`) |
| T-F4-003 | 27/11/2026 | Aceite da amostra e cobrança observada: valor por amostra (kit), isenção por cliente/visita/estratégia, segunda amostra nunca cobrada, frete internacional registrado, reembolso previsto como desconto no projeto | TDD 31/31 + 18/18 PASS, migrations 0048–0051 conferidas no schema (`05_entregas/T-F4-003-aceite-amostra-cobranca.md`) |
