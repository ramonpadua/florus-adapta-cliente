# AP-2026-12-09-0939 — Registro do PocketBase não tem propriedades, e limpeza por critério encosta em dado real

**Task:** T-F5-06 · **Data:** 09/12/2026

---

## 1. `c.status` devolveu `undefined` e acusou 21 documentos limpos

**O que aconteceu.** A rota `/guardiao-qualidade` listou **21 documentos com pendência** e **zero limpos**. Entre eles estava a proposta da Maria, que eu sabia estar limpa: 5 blocos, todos aprovados com fonte. A mensagem dizia que cada bloco estava em **"sem estado"**.

**A causa.** Eu escrevi `c.status`, `c.fonte_ref` e `c.vigencia_fim` como se o registro do PocketBase fosse um objeto JavaScript comum. Não é: é um **registro do Go**, e campo só se lê por `getString('campo')`. A propriedade direta devolve `undefined` — e `String(undefined || '')` deu string vazia, que o meu código interpretou como "status em branco", logo "não aprovado".

**Por que é perigoso.** O resultado era **plausível**: 21 documentos com pendência num sistema em construção não parece absurdo. E o erro ia na direção "segura" (acusar mais), o que costuma passar sem ser notado. Só peguei porque **sabia o resultado esperado** de um caso concreto: sabia que a Maria estava limpa por tê-la conferido antes.

**A regra que fica.**
1. Todo hook que lê registro usa **`getString`/`getInt`/`getBool`** — nunca propriedade direta. O compilador não avisa; o runtime não avisa; o teste é que avisa.
2. Todo teste novo de leitura inclui **um caso cujo resultado eu já conheço**, conferido por fora. Foi o único critério que pegou este defeito.

---

## 2. Limpeza por critério arquivou o dado real

**O que aconteceu.** No fim do teste, arquivei "os folders de ensaio". Usei um critério que casou **8 folders: os 6 de ensaio e os 2 reais** (`FOLD-2026-0010` e `-0011`, o folder do caso Maria). Percebi ao conferir a lista e **restaurei os dois na mesma sessão**, com o estado verdadeiro conferido depois de restaurar.

**A regra, que já estava escrita e falhou na prática.** Limpeza é **sempre por ID**, montado a partir da lista que o próprio teste criou — nunca por critério ("tudo que começa com X", "tudo criado hoje"). Se o teste não guardou os IDs, ele **não tem** o direito de limpar.

**O que fazer diferente:** o script deve manter um `criados = []` e limpar `for id in criados`. Se um dia a limpeza precisar de critério, o critério tem de ser **verificado contra a lista completa antes** de aplicar, e a lista completa (8 itens, com o que era e o que não era alvo) tem de ser impressa.

---

## 3. Cenário de teste que "passa" pelo motivo errado

Dois casos na mesma sessão:

- **Pedido criado sem os campos obrigatórios** (`empresa`, `contato`, `intencao`, `produto`, `vendedor_id`): a criação respondia 400, o objeto vinha sem `id`, e os critérios seguintes passavam porque comparavam com um documento que nunca existiu.
- **Proposta criada por POST direto**: o motor de montagem é o único caminho, e ele quebra com payload vazio (`TypeError`). O teste acusava "envio bloqueado" — verdade por acidente.

**A regra.** Quando um caso de teste falha no **passo de preparação**, isso não é o resultado a ser lido: é o teste quebrado. O teste precisa de um critério explícito no passo de preparação ("o pedido foi criado, status 200, com id"), antes de qualquer conclusão sobre o comportamento testado.

---

## 4. Resumo das regras

1. Registro do PocketBase: **`getString` sempre**, propriedade direta nunca.
2. Todo teste de leitura inclui **um caso de resultado já conhecido** por fora — é o que expõe leitura errada.
3. **Limpeza por ID**, montado do que o teste criou; critério amplo já custou dado real duas vezes.
4. **Preparação com critério próprio**: se o cenário não foi criado, nada do que vem depois significa alguma coisa.
5. Um número plausível na direção "segura" merece a mesma desconfiança que um número implausível.