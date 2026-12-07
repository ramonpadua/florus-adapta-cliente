# SPEC-5-001 — Fechamento comercial e governança

**Estado:** liberada em 07/12/2026 para execução por tarefa; não é autorização para acesso da consultoria ao ambiente. **Fase:** 5. **Dono de execução:** @Maestro. **Validação de negócio:** Fábio e responsáveis das áreas aplicáveis. **Fonte:** escopo definitivo F5; SPECs 4-001 a 004; relatórios `05_entregas/T-F4-004-pagamento-pendencia-conciliacao.md` a `T-F4-008-demonstracao-ciclo.md` e `STATUS.md`.

## Degrau da solução e ponto de partida

Evoluir o sistema existente sem reconstruir as fases anteriores: primeiro, uma visão demonstrável e de leitura do que existe e do que impede o fechamento; em seguida, somente após definir regras e alçadas, registrar aceite final e fechamento humano; depois consolidar indicadores comprováveis. O F4 registra pagamento, pendências, crédito/reembolso e handoffs; conferência do Financeiro é fora do sistema, sem integração presumida. O pacote às áreas já prevê proposta com valores só para Vendas, Financeiro e gestor/admin. A fonte F4 registra demonstração em pedido de teste, não o ciclo F5 nem prova de produção.

## Resultado desejado e fronteira

Fábio abre uma oportunidade e distingue o que está pronto, o que depende de dados/aceites, o que diverge e quem precisa agir; mais adiante, registra decisão de fechamento por pessoa autorizada, com aceite final e conciliação coerentes, sem reescrever o histórico. A ausência de evidência nunca vira “aprovado” nem “pago”. O sistema não executa cobrança, envio, reembolso financeiro, entrega nem ação de terceiros em seu lugar.

## Contrato executável da primeira entrega: cartão de prontidão de fechamento

**Entrada:** um cenário sintético, identificador de oportunidade e resumo de cinco grupos: proposta/versão e envio, aceite final, amostra e dinheiro, recebimento pelas áreas pertinentes, pendências. Cada informação só aparece como presente quando sustentada pela fonte; sem evidência, exibir “não informado/não confirmado”. Estado desconhecido não é “regular”.

**Ação:** oferecer na superfície aprovada do sistema ou, se ainda não houver acesso/contrato, protótipo visual local com cenário explicitamente fictício. O cartão é de consulta; não cria, altera ou encerra registro; não dispara mensagem. Exibir origem ou indicar “fonte não verificada”, sem expor nomes/valores ao papel sem permissão. Onde o sistema já tiver a informação e o acesso for autorizado para a task, aproveitar os registros existentes, sem conectores novos. **Não simular dados reais nem chamar protótipo de integração.**

**Dois cenários mínimos:** (A) faltando confirmação final e responsável de área: o cartão lista os dois como não confirmados; (B) pagamento com divergência: mostra pendência, sem dizer conciliado. O estado “apto para fechar” só pode existir depois de política/alçada de fechamento confirmadas; nesta entrega mostrar “prontidão a confirmar”, não um semáforo de aprovação inferida. Na ausência de decisões, a tela mostra informações, não prescreve condições.

**Comportamento seguro:** usuário sem permissão para visualizar valores não os vê em nenhuma parte; o direito de visualização, incluindo Vendas conforme T-F4-005, é distinto da alçada para executar ações financeiras; se o controle do servidor não puder ser demonstrado, não integrar valores e mostrar somente cenário sintético. Não alterar cotação nem campos travados. Visualização de protótipo não prova RLS. Ator não autenticado ou sem direito de ver a oportunidade é bloqueado na implementação real; não basta esconder botão.

**TDD demonstrável:** RED: preparar A/B e mostrar que, sem cartão de prontidão, a informação está dispersa ou que faltas são identificadas na referência; não inventar defeito se já existir. GREEN: abrir A e B; conferir visualmente as faltas e divergência, nenhuma ação gravadora. REGRESSÃO: trocar de cenário e retornar: nada alterado; tentar ver valores com papel operacional somente em ambiente de teste autorizado e controlado; na ausência dele marcar teste de permissão como pendente, não PASS. Evidência: prints sintéticos, lista do cenário, resultado e aceite de Fábio.

## Fechamento e financeiro — implementação posterior bloqueada até decisão

**Entradas conhecidas:** proposta aprovada, envio manual registrado, amostra, pagamento e handoff. Fábio determinou que o pagamento da amostra retorna como desconto no projeto, aplicado no fechamento, sem reescrever a proposta já enviada (T-F4-004). Em caso de valor divergente, pedido espera e pendência tem responsável; não corrigir valor silenciosamente. Reembolso/crédito exigem motivo e preservação do original segundo a F4. Boleto é apenas forma registrada, não um ciclo de emissão/controle. Comprovante é opcional nessa decisão de F4. A ordem comercial é proposta → aprovação dos valores → amostra → teste → aceite, sem exigir lote/validade para gerar proposta.

**Bloqueios reais antes de implementar:**
- Fábio/Financeiro precisam definir documento ou forma que comprova o aceite final, quem registra e que referência retorna à proposta assinada; falta definir estados e regra para ausência de aceite, pagamento e recebimentos por área, sem inferir que todas as 10 áreas se aplicam a todo pedido.
- Fábio/Financeiro devem explicar como o desconto já decidido será aplicado e reconciliado no valor final em cada situação, incluindo isenção, pendência ou crédito/reembolso, com exemplos sem dados reais; não deduzir fórmula, nem presumir que todo pagamento terá devolução. Como o Financeiro confirma divergência e responsável/canal devem ser confirmados com ele.
- Fábio e áreas precisam definir quais áreas recebem cada pedido, responsáveis e pacote/fluxo por área; situação não confirmada é pendência nomeada, não recibo. Já existe prazo único de 5 dias para as 10 áreas; escalonamento gestor + dono depois de 1 dia do prazo, expiração depois de 3, reabertura gestor/admin e dono. São dias conforme decisão registrada; não reclassificar em úteis/corridos sem confirmação. Troca não reescreve prazos já combinados.
- Definir alçada para concluir, reabrir ou desfazer fechamento e o procedimento seguro de contingência; sem regra, negar a ação de fechamento, preservar registro e pedir decisão humana.

**Fluxo a detalhar após insumos:** mostrar fontes e exceções → registrar aceite final comprovado → demonstrar conciliação e aplicação de desconto confirmada → confirmar recebimento das áreas pertinentes → pessoa autorizada fecha por ato explícito e auditado. Idempotência, motivo, autor, data, versão e antes/depois devem seguir padrões já existentes e compatíveis com as decisões do cliente; a ação não altera registros financeiros passados. Sem evidência ou em divergência, mostrar pendência, não fechar. Não criar rota/coleção/superfície nem atribuir nome de campo por hipótese; inspecionar primeiro a versão autorizada.

**Critérios futuros:** com cenário autorizado e dados coerentes, registro do fechamento possui vínculo com aceite e valores conciliados; falta de aceite ou informação financeira aplicável impede afirmar sucesso; divergência continua com dono; papel não autorizado é negado no servidor; repetir ação não cria dois fechamentos; reversão mantém histórico e não reescreve a proposta ou pagamento. Testes RED/GREEN: demonstrar cada negativa antes do caminho positivo no ambiente de teste apropriado; regressão da F3/F4 e rollback comprovados, com teste de Fábio.

## Dashboard consolidado — definição antes de cálculo

Indicadores previstos: tempo de proposta e acurácia (par principal), retrabalho, SLA, conversão, perdas e exceções. Para cada indicador: fonte verificável, evento inicial/final, fórmula, unidade, população, período, exclusões, cobertura, baseline e meta se aprovados. Não estimar nem mostrar zero por falta de evento. Sem requisitos, mostrar “não calculável” com motivo; dados sintéticos rotulados como demonstração nunca entram em resultado real. Ler `T-F1-012-baseline-sem-exposicao-aceite.md` e a fonte dos eventos antes de assegurar comparabilidade. Resultado por período e cobertura deve poder ser conferido no detalhe, sem exposição indevida.

## Risco, recuperação e aceites

- Financeiro/áreas sem acordo: operação manual controlada e pendência nomeada; integração não presumida.
- Dados sensíveis e valores: autorização mínima, permissão no servidor, prova negativa; relatório sanitizado.
- Falha de persistência, permissão ou integridade: não declarar sucesso; não apagar ou reescrever histórico; interromper e manter a última versão aprovada.
- **Ponto de parada:** qualquer nova API/credencial/custo, regra de fechamento, acesso não autorizado, alteração de cotação/campo congelado ou falta de fonte que afetaria a decisão volta ao consultor/Fábio; nenhuma autonomia externa presumida.
- Critério binário da primeira task: Fábio vê os cenários A e B, distingue pendências e origem/limite e confirma; evidência guardada. Aceite de protótipo não valida acesso nem resultado financeiro real.

## Tasks vinculadas

T-F5-01 a T-F5-05. Título, teste, pré-condição e tutorial em `../fase.md`. O vínculo às fontes e a permissão possuem tarefa própria; regressões F1–F4 não dependem do guardião candidato.
