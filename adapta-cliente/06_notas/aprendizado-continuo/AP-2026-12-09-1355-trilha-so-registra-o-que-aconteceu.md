# AP-2026-12-09-1355 — A trilha só registra o que aconteceu, e a regra de demonstração vale em toda tela

**Task:** T-F5-08 · **Data:** 09/12/2026

---

## 1. O evento de sucesso antes do fato: a trilha comemorava o que não acontecia

**O que estava escrito.** Em `registro_envios.js`:

```
registrar('registrar_envio', 'estado', '', 'enviado', 'sucesso', '…')
const res = e.next()
```

**O que isso significa.** `e.next()` é o que **grava** o registro. O evento de trilha era escrito **antes** — então qualquer coisa que barrasse o create depois (a trava de conteúdo, o índice de idempotência, uma validação) deixava o **evento de sucesso sem o envio**.

**O número, medido no banco:** **53 eventos** de sucesso contra **41 envios**. E o caso que fecha a prova: o documento `2026-0094` tinha **dois eventos de sucesso** (12:33:19 e 12:33:24) e **um único envio**.

**Por que passou tanto tempo sem ser visto.** Cada peça olhada sozinha parecia certa: a Trilha tinha eventos, os envios existiam, a trava bloqueava de verdade. O defeito só aparece quando se **compara** as duas fontes — e ninguém compara o que já parece plausível. É a mesma classe de erro do "21 documentos com pendência" da T-F5-06: um resultado plausível na direção "segura" não é notado.

**A regra que fica.**
1. **Registro de trilha de sucesso só depois do fato gravado.** Se o ato pode falhar depois, o carimbo não pode vir antes.
2. Todo evento de trilha precisa ser **conferível contra o objeto**: "quantos eventos de sucesso existem para este documento?" e "quantos registros existem?" têm de dar o mesmo número.
3. **Diferença histórica não se reescreve.** As 53 linhas antigas ficaram. Reescrever trilha por hipótese seria trocar uma lacuna visível por uma mentira arrumada. O que se corrige é a **origem** da diferença, e se prova que ela **parou de crescer** — aqui: 75 eventos novos, diferença parada em 13.

---

## 2. A regra de demonstração vale em TODAS as telas que mostram o mesmo objeto

**O que aconteceu.** A Fila filtrava `PROVA`, `DEMO`, `TESTE`, `CP-F`, `LIMPEZA` — e **não** `CICLO`. A tela de Encaminhamentos filtrava os mesmos, também sem `CICLO`. Resultado na tela do champion: **8 oportunidades, 6 de pedidos arquivados**; **9 encaminhamentos de ensaio** com botões Escalar e Reabrir.

**O que eu tinha feito de errado.** Corrigi a Fila e dei o assunto por resolvido. O resíduo só mudou de lugar — continuou na tela ao lado. Quando a prova em tela rodou, ele apareceu de novo, com outro nome.

**A regra.** *"Isto é demonstração"* é uma propriedade do **objeto** (o pedido), não da tela. Toda superfície que mostra o objeto aplica a mesma regra: lista, painel, contador do menu, histórico, documento. Depois de corrigir uma, **procurar todas as outras** que leem a mesma coleção — e provar em cada uma.

**O teste que pega isso:** um critério de tela que varre o texto visível procurando os prefixos de ensaio. Foi o que encontrou o defeito D, depois de eu já ter declarado a correção pronta.

---

## 3. Contador que soma recortes sobrepostos mente

O menu mostrava `escalar + atrasados`. Todo encaminhamento devido para escalar **também está atrasado** — a soma conta o mesmo caso duas vezes. Menu dizia **2**, a tela mostrava **1**.

**A regra.** Contador de menu é **cardinalidade de conjunto**, não soma de recortes. Se dois números se sobrepõem, publica-se a **união**. E a prova é sempre a mesma: **contador do menu == linhas na lista**.

---

## 4. Defeitos meus no próprio teste (a parte que mais rende)

| # | Defeito | O que ensina |
|---|---|---|
| 1 | `verified: true` no create de usuário → 400 | campo de sistema não se escreve; o create já nasce não verificado e o login funciona |
| 2 | Critério da Fila acusou `20261124-9001`, que está **arquivado** | o teste tem de conhecer **todos** os motivos de exclusão antes de acusar; código certo + critério incompleto = falha falsa |
| 3 | F4 quebrou porque o F3 substituiu a proposta | é o processo real (a amostra exige versão vigente); o teste tem de **seguir o processo**, não contorná-lo |
| 4 | Contraste acusou um botão que estava **8,97:1** | medir no estado *hover* e comparar com `transparent` dá razão falsa; compor o fundo real e mover o mouse para fora antes de medir |
| 5 | Critério procurava o número do pedido na Fila | a Fila mostra a **cliente**; o critério de tela tem de usar o que a tela realmente escreve |

O nº 4 é o mais perigoso: um **falso positivo de acessibilidade** faz gastar tempo corrigindo o que está certo — e, pior, ensina a desconfiar do medidor certo. O medidor precisa ser conferido contra um caso conhecido antes de acusar.

---

## 5. Resumo

1. Carimbo de sucesso **depois** do fato gravado; conferir evento × objeto.
2. A regra de demonstração é do **objeto**, e vale em toda tela — varrer o texto visível para provar.
3. Contador de menu é **união**, nunca soma de recortes sobrepostos; menu == lista, sempre.
4. Diferença histórica **se declara**, não se reescreve; prova-se que parou de crescer.
5. Critério de teste também erra: antes de acusar o código, conferir se o critério conhece todos os motivos.
