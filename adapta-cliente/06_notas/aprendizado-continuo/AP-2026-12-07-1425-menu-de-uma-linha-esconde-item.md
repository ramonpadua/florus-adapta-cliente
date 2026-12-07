# AP-2026-12-07-1425 — Item novo em menu de uma linha empurra os últimos botões para fora da tela

- Status: candidato
- Escopo: projeto do cliente
- Task/SPEC: T-F5-01 / SPEC-5-001
- Sinal: ao acrescentar o nono item ao cabeçalho, o menu passou a estourar a largura da janela.
  Na largura de MacBook (1280) o **Relatório de Baseline** e o **Sair** ficaram fora da tela
  (estouro de 488 px); em 1024, o próprio botão novo saía da janela. A prova automática estava
  **17/17 verde** enquanto isso acontecia, porque ela clica pelo papel do elemento (funciona mesmo
  fora da tela) e usa viewport de 1440.
- Evidência: `scripts/tf5001-mede-menu.py` — antes: estouro de 328/488/744 px em 1440/1280/1024 e
  botão fora da janela em 1024; depois do ajuste: estouro **0 px** e botão visível nas três
  larguras. O champion pediu o detalhamento do roteiro ("Não entendi o que eu tenho que fazer")
  citando um botão que, na tela dele, não aparecia.
- Regra reutilizável: ao somar um item a um menu/cabeçalho existente, medir o **estouro de largura**
  em 1440, 1280 e 1024 e provar que cada item fica visível na janela; se não couber, o cabeçalho
  quebra em duas linhas em vez de esconder item.
- Quando aplicar: qualquer tela com barra de navegação horizontal, faixa de botões ou filtros em
  linha única, sempre que o número de itens aumentar.
- Quando não aplicar: telas que já usam menu recolhível ("mais opções"), onde o item novo entra no
  agrupador por desenho.
- Confiança: alta — o defeito foi medido antes e depois, e quem o encontrou foi o uso real do
  champion, não a leitura do código.
- Privacidade: sem segredo, dado pessoal ou conteúdo bruto.
