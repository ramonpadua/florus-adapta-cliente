# AP-2026-12-08-1045 — Bloco de dinheiro dentro do da amostra: o cartão ficava mudo onde havia valor

- Status: candidato
- Escopo: projeto do cliente
- Task/SPEC: T-F5-03 · SPEC-5-001
- Sinal: o grupo "Amostra e dinheiro" do cartão de prontidão tinha a cobrança, o pagamento e o desconto escritos **dentro do `else` da amostra**. Um pedido com cobrança e pagamento confirmados, mas **sem amostra registrada**, mostrava somente "amostra não informada" — nenhum valor, nenhuma pendência de dinheiro. O cartão ficava mudo exatamente no caso em que havia dinheiro a conferir. Não foi encontrado lendo o código: apareceu no caso D do TDD, criado para provar a ausência de desconto.
- Evidência: `05_entregas/T-F5-03-desconto-e-pendencias.md`; `scripts/tf5003-desconto-tdd.py` casos A–D; v0.0.299 (defeito) → v0.0.300 (corrigido, 23/23).
- Regra reutilizável: **agrupar por assunto na tela não é agrupar por dependência no código.** Ao acrescentar um bloco novo a um grupo existente, conferir se ele depende de um `if` de outro fato: se a exibição é devida sempre que a fonte existe, o código roda fora do `else`, e o estado vazio de um item não pode apagar os outros. Provar com um cenário em que o primeiro item do grupo **não existe** e o segundo **sim**.
- Quando aplicar: qualquer tela de conferência que reúne fatos independentes (dinheiro, documentos, áreas) sob um mesmo título; toda vez que um grupo nascer de um `if` de existência.
- Quando não aplicar: quando o segundo fato realmente só existe por causa do primeiro (ex.: desdobramento de uma amostra específica). Aí criar o item novo dentro do escopo do item pai é correto — e a prova é o cenário em que o pai existe.
- Confiança: alta — o defeito foi reproduzido por teste automatizado com dado real de coleção, e o cenário de erro passou a fazer parte da bateria.
- Privacidade: sem segredo, dado pessoal ou conteúdo bruto
