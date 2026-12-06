# AP-2026-12-06-1123 — export sem filtro e roteiro que não localiza o campo

- Status: candidato
- Escopo: projeto do cliente
- Task/SPEC: T-F4-008 (SPEC-4-004, onda 8); T-F4-007 (SPEC-4-004, onda 7)
- Sinal: dois padrões reapareceram na mesma entrega.
  1. Endpoint de export que aceita parâmetro e **não o aplica** devolve resposta de sucesso com o
     volume errado. `/exportar-trilha?pedido=20260929-0003` respondia 200 com **81** eventos quando o
     banco tinha **44** daquele pedido, e sem parâmetros devolvia **0** por recorte fixo de 30 dias.
     O defeito só apareceu porque a prova comparou com a contagem medida na fonte, não com o status.
  2. Roteiro de teste que descreve a mudança em vez de **localizar o campo na tela** não é executável.
     Em T-F4-007 o champion parou em "não sei onde fica o campo Proposta"; em T-F4-008 parou em
     "não entendi como devo fazer o teste" com o cartão fora da área visível da lista.
- Evidência: `05_entregas/T-F4-008-demonstracao-ciclo.md` (export medido: 81 × 44; 0 eventos sem
  parâmetro; correção provada com 44 da Maria e 9 do ciclo) e as duas mensagens do champion pedindo
  localização/detalhamento do roteiro.
- Regra reutilizável: para export/relatório, a prova é a **contagem conferida na fonte, por filtro**,
  nunca o status 200; para roteiro de teste, cada passo diz **onde clicar** (rótulo exato do menu e do
  botão) e **o que precisa estar visível na tela** — inclusive que a lista rola e onde o item está.
- Quando aplicar: toda rota de exportação/filtro e todo roteiro de teste humano entregue ao champion.
- Quando não aplicar: resposta que não promete filtro ou recorte (ex.: listagem sem parâmetro) não
  precisa dessa contraprova; roteiro de uma ação única e já visível na primeira dobra dispensa o
  recorte de tela.
- Confiança: alta — o defeito foi medido antes e depois, e o roteiro falhou duas vezes com o mesmo
  sintoma.
- Privacidade: sem segredo, dado pessoal ou conteúdo bruto.
