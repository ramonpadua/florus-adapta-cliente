# STATUS — Projeto Florus Brasil — Processo Comercial

> **Atualizado em:** 2026-12-05 (T-F4-006 concluída, v0.0.274) · **Por:** consultoria Adapta

**Repo do cliente:** https://github.com/fnavaar/florus-adapta-cliente

## Onde estamos

- **Fase atual:** 4 — Follow-up, amostra, cobrança, aceite e handoffs · **liberada em 2026-11-25** · **6 das 9 concluídas (67%)** · próxima: **T-F4-007** (idempotência de envio — chave estável de destinatário)
- **05/12/2026 — T-F4-006 CONCLUÍDA (v0.0.267–274):** o encaminhamento às áreas passou a **cobrar sozinho**. O **atraso é calculado no servidor** e aparece em destaque; o que passou do prazo **escala para gestor + dono da área**, com motivo; o que ninguém respondeu **expira** em vez de ficar parado (e expirar **libera a vaga** da área); recusado, concluído ou expirado volta ao trabalho com **motivo e Trilha**. Tela nova **Encaminhamentos** no menu, com contador. **As cinco respostas dele, todas parametrizadas em `config_handoff` (troca com motivo e Trilha):** escala gestor + dono · **1 dia** depois do prazo · expira em **3 dias** · prazo **único de 5 dias** nas 10 áreas · reabre gestor/admin e o dono da área. **Aceite: "Funcionou"**, depois do roteiro em tela. **Três defeitos reais encontrados e corrigidos:** `users.areas` era lista **fechada** e ninguém podia ser de área nova; encaminhamento **arquivado ocupava a vaga** da área e bloqueava envio novo; **Escalar aparecia antes do prazo**. TDD **44/44**, migrations **0061–0064 conferidas no schema**. Detalhe: `05_entregas/T-F4-006-handoff-atraso-timeout-reabertura.md`.
- **05/12/2026 — T-F4-005 CONCLUÍDA (v0.0.250–266):** o pedido passou a ser **encaminhado às 10 áreas** com pacote mínimo, responsável, prazo e **aceite obrigatório**; a **proposta vai no pacote** e o valor é travado **no servidor** (Vendas, Financeiro e gestor veem; as outras 8 não). Defeitos graves achados no teste dele e corrigidos: R$ 34.000 e R$ 8.500 vazavam no bloco de CONDIÇÕES para o Regulatório, o marcador `{{amostras_aprovadas}}` saía cru, e a correção furou a numeração do escopo e deixou título órfão. Aceite em duas rodadas. Detalhe: `05_entregas/T-F4-005-handoff-pacote-minimo.md`.
- **30/11/2026 — T-F4-004 CONCLUÍDA:** dinheiro da amostra em movimentos (pagamento, pendência, resolução, crédito, reembolso), formas **PIX/boleto/cartão** (boleto quem registra é o gestor), divergência vira pendência com dono, pagamento confirmado libera o envio. Achado: o índice anti-duplicidade da T-F4-003 **nunca existiu** — criado e conferido. Detalhe: `05_entregas/T-F4-004-pagamento-pendencia-conciliacao.md`.
- **27/11/2026 — T-F4-003 CONCLUÍDA:** aceite da amostra e cobrança — **valor por amostra (kit), não por produto**; isenção por cliente/visita/estratégia; **segunda amostra nunca cobrada**; frete internacional registrado, não calculado; reembolso como desconto. Detalhe: `05_entregas/T-F4-003-aceite-amostra-cobranca.md`.
- **26/11/2026 — T-F4-002 e T-F4-001 CONCLUÍDAS:** lembrete **só na tela**, adiar/encerrar/reabrir com motivo ≥10 e histórico preservado; próxima ação nascida do envio e **fila de oportunidades** com SLA de **3 dias configurável** (gestor vê tudo, vendedor vê as dele). Detalhe: `05_entregas/T-F4-002-lembrete-adiar-encerrar-reabrir.md` e `05_entregas/T-F4-001-proxima-acao-fila-oportunidades.md`.
- **25/11/2026 — FASE 3 FECHADA + FASE 4 LIBERADA:** revisão do consultor (Ramon Pádua) com 8/8 evidências conferidas; Fase 3 arquivada em `05_entregas/fase-3/`; Fase 4 com 9 tasks e 4 SPECs.
- **Pendências herdadas (com dono):** conteúdo dos 5 blocos do folder (P1); amostras reais da Maria (P2); **idempotência de envio por texto livre (P3 — vira T-F4-007)**; 20 eventos de TDD sem referência (P4, interno); 3 blocos complementares da proposta (P5).
- **Decisões confirmadas:** ordem do processo comercial (proposta → valores → amostra → teste → aceite); envio manual registrado; confirmação como ato único; DataCrazy desativado quando o Skip estiver pronto.
- **Regras da Fase 4 ditas pelo escopo:** follow-up não envia mensagem, não negocia, não desqualifica e não fecha sozinho; amostra só avança com aceite e registro financeiro; handoff recusado retorna ao responsável; estados de área só entram quando os donos confirmarem o fluxo; integração com CRM/Financeiro/ERP é gate do consultor.
- **Pendências herdadas da Fase 2:** política de faturamento mínimo (segue em `revisao_de_preco`) e exceção de piso POR PEDIDO (entra com a política I6).
- Executar uma task por vez com prova e teste humano do champion antes de avançar.

## Travas ativas

| Trava | Desde | Quem resolve | Ação em curso |
|---|---|---|---|
| Precondições específicas de canal, CRM, papéis, eventos, fontes e métricas | 2026-08-20 | Responsáveis indicados nas SPECs | Confirmar antes da execução de cada task; parar sem inventar regra ou acesso |
| Sistema travado até "Necessidade de investimento para esse projeto" | 2026-08-26 | Fábio (champion) | Não alterar Dados do Cliente, Endereço, Contato, Avaliação do Pedido e Resumo de Investimento sem ordem direta |
| Lógica da Cotação congelada | 2026-09-16 | Fábio (champion) | Não alterar filtro por categoria, bloqueio por ambiguidade, alertas e cálculo do custo unitário sem ordem direta |

## Últimas entregas concluídas

| Task | Data | Entrega | Evidência |
|---|---|---|---|
| T-F4-006 | 05/12/2026 | Atraso, timeout, escalonamento e reabertura do handoff: atraso calculado no servidor, escalada para gestor + dono da área com motivo, expiração sem resposta que libera a vaga da área, reabertura com trilha, ajuste do prazo combinado e tela Encaminhamentos no menu com contador | TDD 44/44 PASS, migrations 0061–0064 conferidas no schema, aceite em tela ("Funcionou") (`05_entregas/T-F4-006-handoff-atraso-timeout-reabertura.md`) |
| T-F4-005 | 05/12/2026 | Encaminhamento do pedido às 10 áreas com pacote mínimo, responsável, prazo e aceite; a proposta vai no pacote e o valor é travado no servidor (Vendas, Financeiro e gestor); documento sem valor com limpeza de dinheiro em todo bloco e marcador de amostras preenchido | Revalidação 11/11 + 13/13 PASS, migrations 0056–0060 conferidas no schema, prova em tela dos dois botões (`05_entregas/T-F4-005-handoff-pacote-minimo.md`) |
| T-F4-004 | 30/11/2026 | Dinheiro da amostra em movimentos (pagamento, pendência, resolução, crédito, reembolso); formas PIX/boleto/cartão sem ciclo de boleto; divergência vira pendência com dono e prazo e o pedido espera; pagamento confirmado libera o envio | TDD 54/54 + 17/17 + 9/9 + revalidação 12/12, migrations 0052–0055 conferidas no schema (`05_entregas/T-F4-004-pagamento-pendencia-conciliacao.md`) |
| T-F4-003 | 27/11/2026 | Aceite da amostra e cobrança observada: valor por amostra (kit), isenção por cliente/visita/estratégia, segunda amostra nunca cobrada, frete internacional registrado, reembolso previsto como desconto no projeto | TDD 31/31 + 18/18 PASS, migrations 0048–0051 conferidas no schema (`05_entregas/T-F4-003-aceite-amostra-cobranca.md`) |
| T-F4-002 | 26/11/2026 | Lembrete só na tela; concluir, adiar, encerrar e reabrir a oportunidade com motivo ≥10, alçada, posse e histórico preservado | TDD 31/31 PASS, migrations 0046/0047 conferidas no schema (`05_entregas/T-F4-002-lembrete-adiar-encerrar-reabrir.md`) |
| T-F4-001 | 26/11/2026 | Próxima ação nascida do envio e fila de oportunidades com idade, prazo e destaque de atraso; SLA de 3 dias configurável | Revalidação 21/21 + TDD 18/18 PASS, migration 0045 conferida no schema (`05_entregas/T-F4-001-proxima-acao-fila-oportunidades.md`) |
| T-F3-008 | 25/11/2026 | Demonstração do fluxo completo com caso real (Maria Erotides SA) e trilha em planilha | Migrations 0043/0044 conferidas + trilha 14 eventos (`05_entregas/T-F3-008-demonstracao-fluxo-completo.md`) |
| T-F3-007 | 23/11/2026 | Trilha de auditoria consultável com filtros e CSV sanitizado | TDD 27/27 + revalidação 13/13 PASS (`05_entregas/T-F3-007-permissao-auditoria.md`) |
| T-F3-006 | 23/11/2026 | Envio registrado com confirmação de recebimento como ato único | TDD 38/38 PASS (`05_entregas/T-F3-006-envio.md`) |
| T-F3-005 | 23/11/2026 | Folder montado dos blocos aprovados, com versão, linhagem, pendências nomeadas e rollback | TDD 25/25 + rollback 21/21 + revalidação 15/15 (`05_entregas/T-F3-005-folder.md`) |
| T-F3-004 | 10/11/2026 | Revisão, versão e rollback da proposta com histórico por linhagem | TDD 32/32 PASS + QA OK v0.0.189 (`05_entregas/T-F3-004-versoes-proposta.md`) |
