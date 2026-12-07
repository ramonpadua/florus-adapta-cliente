# SPEC-5-002 — Guardião de qualidade comercial e regulatória

**Estado:** candidato detalhado em F5; não criar rotina, agente, conector ou ação externa sem validações e autorizações próprias. **Origem:** escopo F5, “Loop adicional candidato — Guardião de qualidade comercial e regulatória”. **Execução futura:** @Maestro; veredito de Regulatório/Qualidade e gestor.

## Meta e limite

Apontar antes do envio itens sem fonte, aprovação, unidade, preço válido, lote calculável ou permissão adequada, quando existirem dados e acesso autorizados. Resultado é lista de inconsistências ou impossibilidade de avaliação, não aprovação. Não aprova, altera preço, gera alegação, publica, envia, negocia, desqualifica nem fecha; não modifica documento nem corrige dado sozinho. Não substitui controles já existentes.

## Fonte, periodicidade e veredito

Fontes candidatas: base de produtos, auditoria, eventos de aprovação; CRM e ferramenta de documentos são candidatos, não integrações assumidas. Escopo propõe análise antes do envio e revisão semanal; execução real exige confirmação de acesso, fonte, cobertura, funcionamento e cadência. Uma exibição manual de cenário fictício não é rotina ativa.

Métrica proposta no escopo: percentual de propostas/materiais auditados sem pendência crítica. Precisam de definição aprovada: universo, numerador/denominador, criticidade, cobertura, fonte, baseline, meta e tolerância. Ausência de dado → “não calculável”, sem inventar zero ou 100%. Veredito por Regulatório/Qualidade e gestor, nunca pelo próprio loop.

## Operação por meta única

Entrada somente de leitura e escopo aprovado → identificar inconsistências com fonte e versão → agrupar por item e responsável conhecido → apresentar sugestão de revisão → pessoa decide. Se fonte inacessível, desatualizada, divergente, permissão negada ou falha de execução, preservar estado e emitir pendência/retorno à fila manual, sem enviar a terceiros e sem “tudo certo”. Recuperação da versão aprovada só pelo fluxo humano autorizado, não pelo loop.

## Pré-condições para configurar

1. Definir responsável, ambiente, acesso mínimo e mecanismo de execução; escalonar ao consultor somente mudança de escopo, custo ou autonomia que extrapole o aprovado. Não exigir nova liberação rotineira por tarefa.
2. Fábio/gestor e Regulatório confirmem o que é pendência crítica e a quem mostrar; fontes, regras de avaliação e versão das informações são documentadas.
3. A métrica e sua cobertura sejam aprovadas; disponibilidade e permissões dos conectores sejam demonstradas. Nenhum segredo ou credencial em texto de task.
4. Definir condições de arranque, quando se executa, desativação, trilha e recuperação; sem decisão, apenas roteiro manual/protótipo sintético, explicitamente sem ativação.

## Testes verificáveis propostos

- RED: fonte/versão/aprovação ausente ou preço vencido em cenário sintético → apontar item e motivo; não deve aprovar nem enviar. Se a verificação ainda não existe, registrar lacuna sem rotulá-la de defeito.
- GREEN: fonte válida e aprovada → só avaliar os campos efetivamente disponíveis; informação faltante permanece “não avaliada”.
- REGRESSÃO: permissão negada ou falha da fonte → pendência explícita, sem dados vazados nem sucesso falso; pessoa autorizada continua pelo fluxo manual. Tentar ação de escrita/envio → não disponível ou negada; evidência por papel. Conferência e aceite humano de gestor e Regulatório/Qualidade.

**Task:** T-F5-06, apenas depois de contrato, fonte, permissões e forma de execução definidos. Uma meta por vez. Fonte F4: Monitor de SLA também é candidato, não se deve presumir que foi ativado nem criá-lo dentro deste recorte.
## Tasks vinculadas

T-F5-06. Título, teste, pré-condição e tutorial em `../fase.md`. O vínculo às fontes e a permissão possuem tarefa própria; regressões F1–F4 não dependem do guardião candidato.
