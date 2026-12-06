# T-F4-007 — Idempotência de envio: chave estável de destinatário

**Task:** T-F4-007 (SPEC-4-004, onda 7) · **Fase:** 4 · **Champion:** Fábio
**Autorização:** 05/12/2026 — *"Escolho A — vincular ao contato do pedido, com telefone/e-mail como rede"*
**Versões:** v0.0.275 → v0.0.278 · **Aceite:** 06/12/2026 — *"Pode concluir a T-F4-007"*

---

## 1. O problema (pendência P3 da Fase 3)

A idempotência do envio comparava `documento_id + documento_versao + destinatario`, e destinatário
era **TEXTO LIVRE**. Resultado real, no caso da Maria Erotides SA:

| Envio | Destinatário | Estado |
|---|---|---|
| ENV-2026-0011 | "Maria Erotides" | confirmado |
| ENV-2026-0012 | "Maria — Gerente de Compras (+55 11 99311-7171)" | enviado |

Mesma pessoa, mesmo documento (2026-0077), mesma versão (1) — **dois registros**. "Idempotência por
texto digitado à mão não é idempotência."

## 2. A decisão do champion

**A — vincular ao contato do pedido, com telefone/e-mail como rede.**

O vendedor deixa de digitar o nome: escolhe a proposta e o contato vem do pedido. Quando o texto
não casa por nome, o sistema tenta telefone e e-mail (rede B). Quem não casa com o contato é
**outro destinatário declarado** — exceção legítima, com chave própria.

## 3. O que foi construído

### 3.1 A chave, calculada no servidor

`envios.destinatario_chave` + `envios.destinatario_origem`, nunca vindos do cliente:

| Situação | Chave | Origem |
|---|---|---|
| Texto casa com o contato por nome, telefone (9 últimos dígitos) ou e-mail | `pedido_id\|nome-do-contato` | `contato_pedido` |
| Só o telefone casa | `pedido_id\|tel:<digitos>` | `telefone` |
| Só o e-mail casa | `pedido_id\|mail:<email>` | `email` |
| Não casa — outra pessoa do cliente | `pedido_id\|outro:<texto>` | `texto` |
| Pedido sem contato nenhum | `txt:<texto>` | `texto` |

O campo `destinatario` (o que foi digitado) continua gravado: **o fato do envio não é reescrito**
(T-F3-006). A chave é congelada no UPDATE, como o resto do fato.

### 3.2 O índice único

- **Saiu:** `(documento_id, documento_versao, destinatario)` — exatamente o que deixava o texto
  diferente passar.
- **Entrou:** `(documento_id, documento_versao, destinatario_chave) WHERE destinatario_chave != ''`.

O `WHERE` tem duas funções: não indexa envio antigo sem chave, e deixa o registro marcado como
`[DUPLICADO]` **fora da disputa** (RN-4.017) — ele não ocupa a vaga de um envio novo.

### 3.3 Segundo defeito, achado ao preparar o teste

A checagem de idempotência do hook comparava **a versão que vinha no corpo da requisição**
(`r.getInt('documento_versao')`, sempre `0` no create) com a versão do registro existente. Ou seja:
**a checagem nunca negava nada** — quem barrava era o índice do banco, respondendo
`Failed to create record`, sem dizer qual envio já existia. Corrigido: compara com a versão do
**documento** (`doc.getInt('versao')`) e a negativa nomeia o envio.

### 3.4 A tela

- **"Enviado para"** deixou de ser campo de digitação: mostra o **contato do pedido** (nome, cargo,
  telefone, e-mail) com a frase *"É o contato deste pedido: um envio por contato e por versão da
  proposta"*, e a escolha entre **Contato do pedido** e **Outro destinatário**.
- **"Outro destinatário"** é a exceção declarada, com o texto explicando que fica registrado o
  envio fora do contato; na lista, esses envios levam a marca *"(fora do contato do pedido)"*.
- **As duas listas passaram a mostrar só pedido vivo** (decisão do champion de 04/12): a de envios
  mostrava 27 registros de ensaio e a de propostas, 38 de 39. Ambas ficaram com o que é real.

### 3.5 Migrations

| # | O que faz |
|---|---|
| **0065** | Cria os dois campos, troca o índice e preenche a chave pelo contato do pedido |
| **0066** | Completa a chave de quem ficou sem, aplicando a regra completa (outro destinatário) |

Conferidas **no schema** depois de aplicadas: campos presentes, índice antigo por texto ausente.

## 4. Matriz de prova

| Critério | Prova | Resultado |
|---|---|---|
| **CA-4-016** — mesmo destinatário escrito de dois jeitos gera um registro só, com negativa visível | C2-1…C2-4 (pedido de ensaio) e **C7-1/C7-2 no caso real da Maria** | **PASSOU** |
| **CA-4-017** — histórico marcado como duplicado permanece marcado, nada reescrito | C6-1…C6-5 | **PASSOU** |
| Origem da chave registrada (rastreável) | C1-4, C4-3 | **PASSOU** |
| Rede B: telefone, e-mail e caixa alta/acento casam com o contato | C5-1…C5-3 | **PASSOU** |
| Outro destinatário é exceção com chave própria, e sua repetição é negada | C4-1…C4-4 | **PASSOU** |
| Negativa auditada na Trilha com motivo | C3-1, C3-2 | **PASSOU** |

**RED (o defeito provado antes da correção):** 3/3 — envio para "Joana Prova" e depois para
"Joana Prova — Gerente de Compras (+55 11 98888-7766)" gerou **dois** registros
(ENV-2026-0018 e ENV-2026-0019).

**GREEN:** TDD **24/24 PASS** (`scripts/tf4007-tdd.py`), revalidado do zero no fechamento.

**QA do Skip:** verde nas quatro versões (setup, análise estática, build, integrações) — v0.0.275,
276, 277 e 278.

**Prova em tela:** `artifacts/tf4007-1-tela-envio.png`,
`tf4007-2-contato-do-pedido.png`, `tf4007-3-negativa.png`,
`tf4007-onde-esta-proposta.png`, `tf4007-lista-aberta.png`,
`tf4007-4-outro-destinatario.png`, `tf4007-5-volta-contato.png`.

## 5. Teste humano

O champion executou o roteiro na tela:

| Item | O que era | Resultado |
|---|---|---|
| 1 | A lista de envios só com ENV-2026-0011 e ENV-2026-0012 | **"O item 1 está certo"** |
| 2 | Escolher a 2026-0077 e ver o contato da Maria preenchido | Executado — conferiu nome, cargo, telefone, e-mail e a frase |
| 3 | Registrar o mesmo envio de novo → negativa com o ENV-2026-0012 | Executado — negativa apareceu |
| 4 | "Outro destinatário" mostra o campo de exceção | **Não executado por ele** (entendeu que eu não havia pedido). Executado por mim: campo aparece, aceita digitação, explica a exceção e volta ao contato |

**Aceite:** 06/12/2026 — *"Pode concluir a T-F4-007"*.

## 6. Resíduo declarado (nada apagado)

- **Dois envios de ensaio marcados como duplicado** pelo caminho oficial (`marcar_duplicado`,
  motivo ≥10, auditado): **ENV-2026-0018** (colidia com o ENV-2026-0019) e **ENV-2026-0010**
  (colidia com o ENV-2026-0017, do pedido de ensaio já arquivado). A retenção impede apagar.
- **Pedidos `PROVA-T7-*` arquivados** (não apagados), com as propostas e envios que criaram.
- **ENV-2026-0011** continua marcado como duplicado, com o texto original intacto — é o registro
  histórico do defeito e não foi reescrito.

## 7. Arquivos

| Arquivo | Mudança |
|---|---|
| `pocketbase/migrations/0065_envio_chave_destinatario.js` | Novo |
| `pocketbase/migrations/0066_envio_chave_outro_destinatario.js` | Novo |
| `pocketbase/hooks/registro_envios.js` | Chave no servidor, índice por chave, versão do documento, campos congelados |
| `src/components/EnvioPainel.tsx` | Contato do pedido em vez de texto, exceção declarada, listas filtradas |
