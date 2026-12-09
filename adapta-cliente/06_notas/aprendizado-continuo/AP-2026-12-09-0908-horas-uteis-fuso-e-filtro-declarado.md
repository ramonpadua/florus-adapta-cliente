# AP-2026-12-09-0908 — Horas úteis: o fuso no cálculo e o filtro declarado

**Task:** T-F5-05 · **Data:** 09/12/2026
**Classificação:** erro de cálculo + erro de filtro + lacuna de prova

---

## 1. O fuso que transformou 15,09 em 13,5

**O que aconteceu.** Apresentei ao champion o tempo de proposta como **13,5 horas úteis**. O valor correto é **15,09**. Ele não questionou; eu descobri ao implementar, e declarei antes de entregar.

**A causa exata.** Calculei à mão comparando os timestamps em **UTC** e recortando a janela "9h às 18h" sobre a **hora UTC**, como se ela fosse a hora de Brasília. São 3 horas de deslocamento. Reproduzir o erro devolve **13,23** — próximo do 13,5 que eu havia dito, o que prova a origem.

**Por que passou.** O número parecia plausível e estava "dentro da meta", então nada o contradisse. Nenhuma fonte independente o conferiu.

**A regra que fica.** *Toda janela de horário precisa ser recortada no fuso em que a regra foi escrita.* Se a regra é "9h às 18h de Brasília", a hora de Brasília é o que decide; converter o timestamp para o fuso **antes** de comparar, nunca depois. E todo número que eu levar ao champion passa por uma **segunda régua escrita de forma diferente** — no TDD, a contagem em Python percorre dia a dia, enquanto a função do sistema faz o mesmo por outra estrutura. As duas têm de dar o mesmo.

**Cuidado com a régua do teste:** a primeira versão do TDD contava **minuto a minuto** e dava 15,05 em vez de 15,09, porque arredonda as pontas do intervalo. Quando a régua do teste diverge, conferir **a régua** antes de acusar o sistema — mas só trocá-la se a divergência for explicável; aqui era (arredondamento nas duas pontas), e o cálculo exato por dia deu 15,0862.

---

## 2. Filtro declarado e não aplicado (segunda vez)

**O que aconteceu.** Escrevi no comentário "saem arquivado, substituído e prefixo de ensaio" e implementei **duas** das três condições. A base saiu com **16** pedidos onde há **2**.

**É a mesma falha da T-F5-03**, de 08/12: lá eu escrevi os três filtros no comentário e apliquei dois. Repetiu em 24 horas.

**Por que é grave.** O número fica plausível: 16 pedidos "reais" não parece absurdo numa base de 186, enquanto 2 parece pouco — então a tela parecia certa.

**A regra que fica.** *Filtro escrito no comentário é promessa; filtro aplicado é código.* Para toda condição declarada:
1. aplicar uma condição por linha, cada uma legível isoladamente;
2. **conferir o número resultante contra uma consulta independente no banco** antes de olhar a tela;
3. fazer a **conta fechar** no que é exibido — se a tela declara cobertura, as parcelas têm de somar o total. Foi a conta que não fechava (2 + 160 + 14 + 10 ≠ 181) que revelou parcelas sobrepostas.

---

## 3. Build verde com variável ausente

**O que aconteceu.** Na reescrita do Relatório de Baseline apaguei a variável `amostras` e continuei usando. O QA do Skip passou com `build: ok`, a versão foi publicada e a tela abriu **em branco**, com `amostras is not defined` no console.

**Por que o build não pegou.** O arquivo tem trechos sem tipo estrito, e a checagem estática não cobriu aquele caminho.

**A regra que fica.** *Build verde não prova tela viva.* Toda bateria de tela passa a registrar `pageerror` e falhar se houver qualquer erro de runtime — o critério "nenhum erro de runtime" entrou no `scripts/tf5005-prova-tela.py` e vale para as próximas.

---

## 4. Duas armadilhas de medição que custaram tempo

**Contraste medido durante a navegação.** O botão que **abre** a tela aparece com o estado ativo enquanto ela carrega, e nesse instante o computado dá **1:1** — parece um botão invisível, que não é. Medir os botões do **menu antes** de clicar (deu 7,34:1) e os da **tela depois** de carregar. Quando uma medida destoa de todas as vizinhas do mesmo componente, desconfiar do **momento** da medição antes de "corrigir" o que não está quebrado.

**E o oposto também vale:** em 07/12 a reprovação do champion era real (1,07:1), e eu quase a tratei como artefato. A diferença: ali o valor estava **coerente com a causa** (variante `outline` do tema); aqui o botão era **idêntico em classe** aos vizinhos que mediam 7,34:1.

**Elemento de terceiro no escopo.** O botão vazio medindo 21:1 é o `skip-badge-close` do próprio Skip. Filtrar por classe e declarar fora do escopo, em vez de ajustar o que não é do produto.

---

## 5. Resíduo de bateria na tela de produção

Meus scripts de regressão criam pedidos de ensaio (`T504-*`, `T55369-*`, `CICLO-*`). Alguns ficaram **vivos** (não arquivados) e passaram a inflar a contagem que o champion vê.

**A regra que fica.** Bateria que cria pedido **arquiva no fim**, sempre — e antes de entregar qualquer tela de contagem, **conferir o que o champion vai ver** contra o que existe no banco. Arquivar, nunca apagar (a proposta e o encaminhamento apontam para o pedido), e **declarar** o resíduo que a retenção impede remover.

---

## 6. Resumo das regras

1. Recortar janela de horário **no fuso da regra**, antes de comparar.
2. Todo número apresentado ao champion passa por **segunda régua independente**.
3. Divida entre teste e sistema: **conferir a régua do teste** antes de acusar o sistema, e só trocá-la com causa explicável.
4. **Filtro declarado = filtro aplicado**, uma condição por linha, conferido contra o banco.
5. Se a tela declara cobertura, **as parcelas somam o total** — é a conta que revela sobreposição.
6. **Build verde não prova tela viva:** registrar `pageerror` e falhar com erro de runtime.
7. Desconfiar do **momento** da medição quando um valor destoa dos vizinhos idênticos.
8. **Arquivar o próprio resíduo** e conferir a tela que ele vai abrir antes de entregar.