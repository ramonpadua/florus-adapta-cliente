# T-F5-03 — Conferir valores da amostra e recebimentos das áreas

**SPEC:** 5-001 · **Task:** T-F5-03 · **Fase:** 5
**Autorização:** 08/12/2026 09:19 — *"Enviar"* no formulário do e-mail do setor, junto com as duas decisões dele na mesma mensagem.
**Versão:** **0.0.299–0.0.300** · **QA do Skip:** verde · **Migration:** 0067
**Estado:** implementação pronta, **teste humano pendente**

## As duas decisões do champion nesta task (08/12/2026)

1. **Nada de nome de pessoa no Financeiro.** Palavras dele: *"Não tenho um nome de uma pessoa
   responsável pelo Financeiro. Neste momento, acho melhor você atribuir um cargo e um email. Assim,
   caso mude o responsável pelo Financeiro, o sistema não para."*
   → cargo + e-mail do setor, no cadastro da área. E-mail confirmado: **financeiro@florus.com.br**.
2. **O desconto é o de 30/11, sem reinterpretação.** *"o valor pago nas Amostras será abatido no
   acerto final, antes da saída das mercadorias."*
   → a tela **mostra** o valor a abater; quem abate é o acerto final. A proposta enviada não é
   reescrita e nada é abatido automaticamente.

## Os quatro defeitos que a análise encontrou

| # | Defeito | Evidência antes |
|---|---|---|
| 1 | O cartão de prontidão **não mostrava o desconto**: o hook tinha **zero** referência a `reembolso_previsto` | busca no `prontidao_fechamento.js` |
| 2 | O caminho do desconto **nunca foi percorrido com dado real**: 27 cobranças com desconto previsto, todas de pedido de ensaio, e nenhum pedido real com desconto | consulta a `cobrancas` |
| 3 | A pendência de dinheiro ia para o texto **"Financeiro"**, que não chega a ninguém — e `config_cobranca.confirmadores` está vazio | resposta da rota no pedido da Maria |
| 4 | O **bloco inteiro de dinheiro** vivia dentro do `else` da amostra: pedido com cobrança e pagamento mas **sem amostra registrada** não mostrava dinheiro nenhum | achado do TDD, caso D |

## O que mudou

- **Migration 0067** — `areas_handoff.responsavel_cargo` e `responsavel_email`; o Financeiro nasce com
  "Financeiro" e `financeiro@florus.com.br`. `responsavel_padrao` fica **intacto**. As outras 9 áreas
  ficam vazias: quem preenche é o champion.
- **Hook `/prontidao-fechamento`**:
  - nova linha **"Desconto a abater"** no grupo *Amostra e dinheiro*, com o valor pago e a frase
    "abatido no acerto final, antes da saída das mercadorias";
  - **desconto previsto sem pagamento** → pendência nomeada (`desconto_sem_pagamento`);
  - **pagamento confirmado sem desconto registrado** → pendência para decidir com o Financeiro
    (`desconto_nao_registrado`) — o cartão não presume que o valor volta;
  - dono das pendências de dinheiro = **cargo (e-mail)** do setor, lido do cadastro. Sem e-mail
    cadastrado, o dono **diz que falta cadastro** em vez de inventar destino;
  - o bloco de dinheiro passou a rodar **fora** do bloco da amostra.
- **Nada de envio automático:** o e-mail é destino da pendência na tela, não disparo de mensagem —
  decisão de 26/11 mantida (lembrete só na tela).

## Prova — 23/23 (`scripts/tf5003-desconto-tdd.py`)

| Código | Critério | Resultado |
|---|---|---|
| A | desconto previsto **com** pagamento → "R$ 300,00 · abatido no acerto final" | PASS |
| A | o caso com pagamento **não** gera pendência de desconto | PASS |
| B | desconto previsto **sem** pagamento → linha pendente + pendência nomeada | PASS |
| C | pagamento confirmado **sem** desconto → "decidir com o Financeiro" + pendência | PASS |
| D | cobrança sem desconto e sem pagamento **não inventa** linha de desconto | PASS |
| E | dono da pendência contém o **cargo** e o **e-mail** do setor | PASS |
| E | dono **não** é o texto solto "Financeiro" nem o nome de quem registrou o pagamento | PASS |
| F | a rota **não altera** a quantidade de cobranças ao ser lida 3 vezes | PASS |

**Regressão:** `scripts/tf5002-prova-tela.py` continua **27/27** (T-F5-02 sem perda).

## Demonstração para o teste do champion

`scripts/tf5003-demonstracao.py` cria o pedido **`CICLO-F5-03-32997`** — "Amostra paga com desconto":
cobrança de R$ 300 confirmada, pagamento por PIX pelo caminho oficial e desconto previsto. Serve
para ele **ver a linha do desconto**, que o pedido real da Maria não tem (e não deve ter: lá não há
pagamento nem desconto registrado).

O pedido real **20260929-0003** serve para ver a **pendência com dono**:
`Pagamento de R$ 300,00 não registrado (COB-2026-0031) — dono: Financeiro (financeiro@florus.com.br)`.

## Defeitos meus durante a execução (declarados)

1. **O bloco de dinheiro fora do escopo**: na primeira montagem o desconto ficou fora do `if` onde
   `cob` e `movs` existem — daria erro em execução. Corrigido antes de publicar, com `node --check`.
2. **IDs de ensaio longos demais**: `TESTE-T503-DESCONTO-SEM-PAGAMENTO` estourou o limite de 30
   caracteres de `pedido_id_ref` na auditoria, e o arquivamento dos pedidos de ensaio passou a ser
   negado ("Auditoria indisponível"). Encontrado no log de hooks, não no teste. Os dois pedidos
   foram renomeados para ID curto e arquivados; o TDD passou a gerar IDs curtos.
3. **Demonstração incoerente**: a cobrança nasceu `confirmada` sem movimento de pagamento, e o cartão
   mostrou "Pagamento não confirmado" ao lado de "confirmada" — o cartão estava **certo** em acusar;
   o cenário é que estava errado. Refiz passando pelo caminho oficial `/cobranca/confirmar-pagamento`.

## Limites declarados

- **Não é integração** com o Financeiro: o e-mail é registro de destino, não conexão bancária.
- **Nada é abatido pela tela.** O desconto só é *mostrado*; a aplicação no acerto final é a T-F5-04.
- **Recebimento das áreas** continua como estava na F4: a task confere o que existe, não cria
  recebimento novo.
- O valor do desconto é o **valor pago**; se o pagamento vier divergente, a diferença continua sendo
  pendência própria e o desconto não é reajustado à mão.
