# AP-2026-12-08-1545 — Data-calendário não se converte de fuso: recua um dia

- Status: candidato
- Escopo: projeto do cliente
- Task/SPEC: T-F5-04 · SPEC-5-001
- Sinal: o aceite foi registrado com data **08/12/2026** e a tela mostrou **07/12/2026**. O dado no banco estava certo (`2026-12-08 00:00:00.000Z`); o erro aparecia só na exibição. Achei olhando a captura de tela antes de entregar — o teste automático passava, porque comparava textos que não incluíam a data.
- Evidência: `05_entregas/T-F5-04-aceite-final-e-fechamento.md`; v0.0.306; critérios `13b` e `13c` da prova em tela.
- Causa: campo `date` do PocketBase guarda a data-calendário à meia-noite **UTC**. Formatar com `toLocaleDateString` no fuso do Brasil (UTC−3) volta para as 21h do dia anterior.
- Regra reutilizável: **data-calendário (dia combinado, prazo, validade, data de um aceite) se lê em UTC; data-hora (o instante em que algo foi feito) se lê no fuso local.** São dois tipos de dado, não um. Misturar os dois produz um erro que só aparece em quem está a oeste de Greenwich — ou seja, aparece sempre, para este cliente.
- Como provar: fixar no teste a data **de hoje** e a de **ontem** e exigir que a tela mostre a de hoje; comparar com o valor lido do banco, nunca com `new Date()` do navegador.
- Quando aplicar: toda vez que uma tela exibir um campo `date` do banco, um `validade_ate`, um `prazo_em` ou uma data digitada pelo usuário.
- Quando não aplicar: em `created`/`updated`/`encerrado_em` — esses são instantes e devem seguir o fuso de quem lê.
- Confiança: alta — o caso apareceu na tela, a causa foi medida com o valor real gravado, e o critério automático passou a barrar a volta.
- Privacidade: sem segredo, dado pessoal ou conteúdo bruto
