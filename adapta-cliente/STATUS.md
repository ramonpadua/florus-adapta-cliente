# STATUS — Florus Brasil — Processo Comercial

**Atualizado em:** 08/12/2026 · **Fase atual:** 5, liberada por decisão do consultor · **Progresso:** **4/10 (40%)** — T-F5-01 em 07/12; T-F5-02, T-F5-03 e T-F5-04 em 08/12.

## Próximo passo

**T-F5-05 — Mostrar indicadores com fonte e cobertura** — condicionada às fontes e fórmulas de cada indicador. A T-F5-07 e a T-F5-08 são elegíveis desde a T01. Nenhuma abre sem autorização do Fábio.

**T-F5-04 concluída em 08/12** (v0.0.301–307): **aceite final, encerramento e reabertura**, com as três definições dele — o cliente confirma **por e-mail** (o sistema não lê caixa de e-mail; o registro guarda de quem veio, a data, o trecho e quem digitou), **registram** o vendedor dono do pedido e o gestor, e **encerram** os mesmos dois. **As recusas ficam no servidor** e nomeiam o que falta: sem aceite não encerra; com cobrança sem pagamento confirmado não encerra; com pagamento divergente não encerra; com área atrasada ou sem responsável não encerra. Repetir não duplica; reabrir exige motivo e não apaga o histórico. Migration **0068**; prova **37/37** e **33/33**, regressões **23/23** e **27/27**. **Três defeitos meus corrigidos:** o app recusou funções fora dos callbacks (JSVM), o aceite de 08/12 aparecia como **07/12** (fuso na data-calendário) e "Valor conferido R$ 0,00" aparecia sem proposta. Aceite: *"Os 3 passos da T-F5-04 deram certo. Pode concluir."* Relatório: `05_entregas/T-F5-04-aceite-final-e-fechamento.md`.

**T-F5-03 concluída em 08/12** (v0.0.299–300): a prontidão passou a mostrar o **desconto a abater** — o valor pago na amostra, abatido no acerto final, antes da saída das mercadorias (regra de 30/11 confirmada) — e a pendência de dinheiro deixou de ir para o texto "Financeiro": agora tem dono fixo, **Financeiro (financeiro@florus.com.br)**, para o sistema não parar quando a pessoa mudar. **Achado do TDD:** o bloco inteiro de dinheiro vivia dentro do bloco da amostra, então pedido com cobrança e pagamento mas sem amostra não mostrava dinheiro nenhum. Migration **0067**; prova **23/23** mais a regressão da T-F5-02 **27/27**. Aceite: *"Fiz os 3 passos e deu certo. Pode concluir a T-F5-03"*. Relatório: `05_entregas/T-F5-03-desconto-e-pendencias.md`.

**T-F5-02 concluída em 08/12** (v0.0.283–298): a tela **Prontidão para fechar** passou a **ler os dados reais** do pedido escolhido, com os exemplos fictícios preservados e marcados. No pedido da Maria aparecem as **7 pendências com dono** — recebimento não confirmado, aceite final ausente, lote/validade em branco, divergência entre a proposta e o aceite ACE-2026-0037, cobrança COB-2026-0031 sem pagamento, responsável com texto de teste e prazo vencido. **Prova negativa de permissão:** usuário de área vê só o pedido encaminhado a ele, sem valor nenhum, e pedir os valores ao servidor recebe **403** em português. **Zero gravação** nas duas sessões; revalidação **27/27**. **Defeito encontrado no teste dele:** o botão "Pedir os valores ao servidor" não parecia botão — a variante `outline` do tema tinha borda a **1,07:1** sobre branco. Corrigido no botão (sólido, **19,3:1**) e na causa raiz, a variante do componente (**2,56:1**); o critério de contraste entrou na bateria. Aceite: *"O botão agora parece botão. Pode concluir a T-F5-02"*. Relatório: `05_entregas/T-F5-02-cartao-dados-reais.md`.

**T-F5-01 concluída em 07/12** (v0.0.280–282): tela **Prontidão para fechar** no menu, **só leitura** — o componente não lê nem grava dado, e a prova em tela confirmou zero gravação. Dois cenários fictícios: A (sem aceite e sem responsável de área) e B (pagamento divergente). Revalidação **17/17**; aceite do Fábio: *"Fiz os 4 passos e deu certo. Pode concluir a T-F5-01"*. **Defeito encontrado no teste dele:** o item novo no menu escondia os últimos botões em 1280 px; corrigido com o cabeçalho em duas linhas e medido em 1440/1280/1024. Relatório: `05_entregas/T-F5-01-cartao-prontidao.md`.

O detalhamento, tutorial de cada tarefa e pendências estão em `04_fase-atual/fase.md`. Outras tarefas são condicionadas às pré-condições ali indicadas; regressões independentes podem avançar uma por vez.

## Segurança e continuidade

Utilizar o projeto vigente do Fábio e preservar tudo que já existe. O submódulo do sistema aponta para versão anterior à relatada no histórico da prévia; não substituir nem publicar a versão antiga. A diferença documental não é diagnóstico da prévia. Primeiro identificar a versão vigente no ambiente do próprio cliente. Não houve acesso ao banco ou revalidação técnica pela consultoria nesta transição.

## Fase 4 encerrada com ressalvas

Ramon aprovou seu fechamento e a abertura da F5 em 07/12. Registros de T-F4-001 a 008 e aceites relatados foram revisados documentalmente. A demonstração de T-F4-008 usou cenário de teste, não percorreu atraso e reabertura no mesmo ciclo e não foi prova dos donos reais das áreas. A divergência de status da T-F4-006 foi reconciliada; permanecem limites da prova humana e lacunas de vínculo na trilha. Confira `05_entregas/fase-4/check-fase-4.md`; a F5 deverá validar os pontos sem declarar testes inexistentes.

## Pendências práticas

Responsáveis por área e nome correto no encaminhamento; conteúdo e fontes de folder e de três blocos da proposta, se ainda faltarem; lote e validade quando existirem; decisões de aceite final e aplicação financeira. **Aceite final resolvido em 08/12** (por e-mail, registrado pelo vendedor dono ou gestor). O prazo de cinco dias já foi decidido; o PDF de proposta de referência já foi entregue. Ver instruções para cada item em `04_fase-atual/fase.md`. Sem responsável, somente o encaminhamento da área correspondente fica impedido.

Envio é manual registrado; lembretes são em tela. Não há prova de integração financeira nem job em segundo plano para expiração. Métrica sem fonte fica não calculável.
