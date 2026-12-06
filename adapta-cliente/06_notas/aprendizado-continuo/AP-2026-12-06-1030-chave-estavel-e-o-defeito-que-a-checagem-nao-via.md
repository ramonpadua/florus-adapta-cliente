# AP-2026-12-06-1030 — A chave estável e o defeito que a checagem não conseguia ver

**Task:** T-F4-007 (SPEC-4-004, onda 7) · **Data:** 06/12/2026
**Sinal:** três defeitos na mesma correção, dois meus e um escondido atrás de outro.

## O que aconteceu

1. **A checagem de idempotência nunca negava nada.** Ela comparava a versão que vinha **no corpo da
   requisição** (`r.getInt('documento_versao')`, sempre `0` num create) com a versão do registro
   encontrado. Como `0` nunca é igual à versão real, o laço nunca achava duplicado e seguia. Quem
   barrava era o **índice único do banco**, respondendo `Failed to create record`. Ou seja: a regra
   existia, o erro existia, e o **código que deveria explicar nunca rodava**. Isso só apareceu quando
   o teste passou a exigir **a mensagem**, não apenas o status 400.
2. **Meu próprio desenho bloqueava um envio legítimo.** Com a chave no contato do pedido, todo envio
   do mesmo pedido caía na mesma chave — inclusive o envio ao diretor, que não é o contato. O C4 do
   TDD falhou e estava **certo**: exceção declarada precisa de chave própria.
3. **O filtro de "pedido vivo" foi aplicado em metade da tela.** Corrigi a lista de envios e deixei a
   de propostas mostrando 38 de 39 registros de ensaio. O champion percebeu ao procurar o campo
   "Proposta" e não achar o que procurava no meio da lista.

## A regra que fica

- **Teste que só verifica o status não verifica a regra.** Quando um ato é negado, a **mensagem** é
  parte do contrato: ela diz qual registro existe e por quê. Exigir a mensagem no teste foi o que
  revelou que o hook nunca negava nada — o 400 vinha do banco, não da regra.
- **Toda exceção declarada no processo precisa de identidade própria.** Se o fluxo admite "outro
  destinatário", essa pessoa não pode compartilhar a chave do contato; senão a exceção legítima é
  barrada pela própria proteção. Antes de fechar uma chave única, perguntar **quais casos legítimos
  ficam de fora dela**.
- **Lista limpa é uma regra da tela inteira, não de um painel.** Quando o critério é "só o que está
  vivo", aplicar **em toda lista da mesma tela** — e conferir contando os registros, não olhando.

## Evidência

- RED **3/3** (`scripts/tf4007-tdd.py --red`): dois registros para a mesma pessoa antes da correção.
- GREEN **24/24**, incluindo C7 no caso real da Maria (negativa apontando o ENV-2026-0012).
- Migrations **0065–0066** conferidas no schema; QA verde em v0.0.275–278.
- Lista de propostas: de 39 para **1** (a 2026-0077), contada por API e vista em tela.
