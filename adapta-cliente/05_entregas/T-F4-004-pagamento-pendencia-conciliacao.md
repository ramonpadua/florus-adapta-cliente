# T-F4-004 — Pagamento, pendência e conciliação com o Financeiro

**Task:** T-F4-004 (SPEC-4-002, onda 4) · **Fase:** 4
**Versão:** v0.0.242 → **v0.0.249** · **Data:** 30/11/2026
**Champion:** Fábio · **Etapa:** CONCLUÍDA — aceite "Está no ponto, pode concluir a T-F4-004" (30/11/2026)

---

## 1. O que a task resolve

Até aqui o sistema sabia **cobrar** a amostra (T-F4-003: quem paga, quem não paga, quanto). O que
não existia era o **depois**: o cliente pagou, pagou a menos, pediu devolução — nada disso tinha
onde ser registrado. Divergência de valor era descoberta no fim do mês, quando ninguém lembrava do
pedido.

Esta task fecha esse buraco com um princípio: **um registro por ato, e o valor cobrado nunca é
reescrito.** Não existe botão para "ajustar" o valor porque o ajuste silencioso é justamente o
defeito que a task veio matar.

## 2. As decisões do champion (30/11/2026) — não se reinterpretam

| Pergunta | Resposta dele | Como ficou no sistema |
|---|---|---|
| Quem confirma o pagamento? | O **próprio vendedor**; comprovante é **opcional** | Rota aceita vendedor dono da proposta; anexo opcional, nunca bloqueia |
| Como o Financeiro confere? | No **sistema dele** | O Skip **registra**; a conciliação é leitura, lado a lado. Nenhuma integração presumida |
| Valor divergente? | **O pedido espera** | Divergência abre pendência com dono e prazo; `envio_liberado` fica falso |
| Onde os R$ 300 voltam? | **Desconto registrado, aplicado no fechamento** | `reembolso_forma = desconto_no_projeto`; a proposta enviada não é reescrita |

### Regras acrescentadas por ele no mesmo dia

- **Formas de pagamento: só PIX, boleto e cartão de crédito.** Dinheiro nunca — `dinheiro`,
  `transferencia` e `outro` foram recusados no schema (`select` com 3 valores) e no hook (mensagem
  com o motivo).
- **Boleto quem registra é o gestor**, porque é ele quem confere o extrato bancário. O vendedor que
  tenta recebe **403** dizendo exatamente isso.
- **Pagamento confirmado libera o envio da amostra** (`envio_liberado` + rota `/cobranca/envio-amostra`).

### A correção de desenho dele sobre a minha entrega

Eu tinha construído o ciclo completo do boleto: emissão, vencimento, linha digitável, marcação de
envio ao cliente. Ele cortou:

> *"Não precisa fazer todo esse controle com o boleto. Basta apenas deixar um campo que o pagamento
> foi feito por boleto. Preciso da sua inteligência para criar um sistema funcional, com controle,
> mas simples e fácil de usar."*

| Saiu | Ficou |
|---|---|
| `boleto_emitido_em`, `boleto_vencimento`, `boleto_linha`, `boleto_emitido_por`, `boleto_enviado_em` | `forma_pagamento` = pix · boleto · cartao_credito |
| Rota `/cobranca/emitir-boleto` | A alçada: boleto registra o gestor |
| Formulário de vencimento e linha na tela | Um campo no formulário de pagamento |
| Tipo de movimento `boleto` (migration 0055) | Pagamento · pendência · resolução · crédito · reembolso |

**A regra que fica:** quando o documento nasce fora do sistema (o boleto nasce no site do Banco),
não se controla o ciclo dele — registra-se o resultado. Campo que só existe para o sistema parecer
completo é trabalho para quem usa e retorno zero.

## 3. O que existe agora

### Coleções (migrations 0052–0055, conferidas no schema)

| Coleção / campo | O que guarda |
|---|---|
| `movimentos_cobranca` | Um registro por ato: `tipo`, `valor` (o que entrou), `valor_cobrado` (congelado), `divergencia`, `forma`, `dono_pendencia`, `prazo_em`, `motivo`, `estado_anterior` → `estado_novo`, `registrado_por`, `comprovante` (arquivo opcional) |
| `cobrancas` (novos campos) | `valor_pago`, `pagamento_em`, `forma_pagamento`, `confirmado_por`, `comprovante`, `envio_liberado`, `envio_liberado_em` |
| `matriz_alcadas` | 6 alçadas de dinheiro, todas **fail-closed** |

**Alçadas de dinheiro (conferidas no banco):**

| Ação | Papel mínimo |
|---|---|
| `confirmar_pagamento_amostra` | vendedor (PIX e cartão) · boleto exige gestor |
| `registrar_pendencia_amostra` | vendedor |
| `resolver_pendencia_amostra` | **gestor** |
| `conciliar_cobranca` | gestor |
| `registrar_credito_amostra` | admin |
| `registrar_reembolso_amostra` | admin |

### Rotas do hook `cobranca_movimentos.js`

| Rota | Faz |
|---|---|
| `GET /cobranca-dinheiro` | Estado do dinheiro + histórico + o que o usuário pode fazer (permissão decidida no servidor) |
| `POST /cobranca/confirmar-pagamento` | Registra pagamento; divergência sem motivo ≥10 é recusada; confirmação duplicada recebe 409 |
| `POST /cobranca/pendencia` | Abre/resolve pendência (transição válida, não livre) |
| `POST /cobranca/credito-reembolso` | Reembolso/desconto com motivo ≥10; preserva o registro original |
| `GET /cobranca/envio-amostra` | Diz se a amostra pode ser enviada, e por quê não |
| `GET /conciliacao-amostras` | Lista para o Financeiro conferir; exclui registros de ensaio |

### Na tela

O bloco **"Dinheiro desta amostra"** dentro do cartão da oportunidade, na Fila, logo abaixo das
amostras: resumo em uma frase, **três botões** (Confirmar pagamento · Abrir pendência · Registrar
reembolso), histórico com altura máxima e rolagem própria. Botão que o usuário não pode usar
aparece **desabilitado com o motivo**, nunca sumindo.

## 4. O achado grave: a proteção contra cobrar duas vezes não existia

A T-F4-003 afirmava ter criado o índice único `idx_cobranca_por_amostra` para impedir cobrar duas
vezes a mesma amostra. **Ele nunca existiu no banco.** As gravações que ele deveria bloquear
falhavam em silêncio e o índice era descartado sem erro.

| O que | Como está agora |
|---|---|
| Cobrar duas vezes a mesma amostra/rodada | **Bloqueado de fato** — índice conferido no schema |
| As 9 cobranças excedentes do modelo antigo | `excedente_modelo_antigo`, valor 0, **nada apagado** |
| Histórico de dinheiro | Preservado; nenhum registro reescrito |

## 5. Evidência das provas

| Bateria | Resultado | O que cobriu |
|---|---|---|
| Principal | **54/54 PASS** | Fluxo completo, alçadas, idempotência, trilha |
| Formas de pagamento | **17/17 PASS** | PIX/boleto/cartão; dinheiro recusado; boleto só pelo gestor |
| Simplificação do boleto | **9/9 PASS** | Campos e rota removidos; gestor registra em um passo; envio liberado |
| **Revalidação do zero (fechamento)** | **12/12 PASS** | Ver abaixo |

**Revalidação de fechamento (30/11, cenário novo e limpo):** divergência abre pendência com dono e
prazo e o valor cobrado **não** é ajustado · envio retido com motivo · vendedor **não** resolve
pendência (gestor resolve) · conta não fechada volta a `observada` · pagamento certo confirma e
libera o envio · reembolso registrado preservando `valor`, `valor_pago`, `pagamento_em` e
`confirmado_por` · histórico com os 4 movimentos · trilha com o ciclo inteiro, `resultado=permitido`
· conciliação exclui ensaio.

**Caso real intocado:** COB-2026-0031 (Maria Erotides SA, R$ 300) segue `observada`, sem pagamento
e sem movimento — nenhum dado de cliente foi usado em teste.

## 6. Critérios da SPEC

| Critério | Veredito | Evidência |
|---|---|---|
| CA-4-006 aceite permite registrar cobrança/pagamento/pendência sem duplicidade | **PASSOU** | Índice único conferido no schema + 12/12 |
| CA-4-007 cobrança duplicada negada com motivo e auditada | **PASSOU** | Prova negativa: 400 com motivo; índice bloqueia |
| CA-4-008 divergência vira pendência com dono e prazo, sem ajuste silencioso | **PASSOU** | `valor` permanece 300; `dono_pendencia` e `prazo_em` preenchidos |
| CA-4-009 crédito/reembolso exige motivo e preserva o registro original | **PASSOU** | Antes/depois idênticos nos 4 campos originais |
| CA-4-010 papel sem alçada negado por padrão (fail-closed) | **PASSOU** | Vendedor: 403 em boleto, conciliação e reembolso |
| Estados do dinheiro com dono; crédito/reembolso com motivo | **PASSOU** | 5 estados no schema, 4 alçadas de dinheiro |
| Conciliação com divergência virando pendência nomeada | **PASSOU** | Rota de leitura + pendência com dono |

## 7. Defeitos meus encontrados e corrigidos

1. **Índice anti-duplicidade inexistente** desde a T-F4-003 (descrito acima) — o mais grave.
2. **Ciclo de boleto inteiro construído sem necessidade** — corrigido a pedido do champion.
3. **Tipo de movimento `boleto` sobrando** no schema depois da simplificação (migration 0055).
4. **Teste meu errado no fechamento:** rodei "resolver pendência" com o **vendedor** e reprovei
   quatro critérios em cadeia. A alçada real é **gestor** — o sistema estava certo, o meu teste
   não. Refiz com o papel correto: 12/12.

## 8. Pendências que ficam

- **Conciliação depende do Financeiro:** enquanto a área não confirmar método, acesso e responsável,
  o sistema registra e o Financeiro confere **fora**. Integração real é gate do consultor.
- **Boleto:** gerado no site do Banco; o sistema não gera nem controla o ciclo.
- **Comprovante:** opcional por decisão dele — não bloqueia nada.

## 9. Aceite

> **"Está no ponto, pode concluir a T-F4-004"** — Fábio, 30/11/2026.
