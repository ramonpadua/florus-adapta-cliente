# T-F5-02 — Ligar a visão às informações permitidas do sistema

**SPEC:** 5-001 · **Task:** T-F5-02 · **Fase:** 5
**Autorização:** 07/12/2026 14:41 — *"Autorizo implementar a T-F5-02: pedido da Maria e pode criar o usuário de ensaio"*
**Versão:** 0.0.283 → **0.0.296** (build `95b6e24`) · **QA do Skip:** verde
**Estado:** implementação pronta, **teste humano pendente**

## O que mudou

A tela **Prontidão para fechar** (entregue na T-F5-01 com dois exemplos fictícios) passou a **ler as
informações reais** do pedido escolhido. Os dois exemplos continuam disponíveis para conferência e
seguem marcados como fictícios.

**Nada foi criado no banco:** nenhuma coleção, nenhum campo, nenhuma migration. Há uma rota nova de
leitura (`/prontidao-fechamento`) e a de apoio (`/prontidao-fechamento/pedidos`).

## O que a tela mostra no pedido real (20260929-0003 · Maria Erotides SA)

| Grupo | O que aparece | Estado |
|---|---|---|
| Proposta e envio | 2026-0077 v1 revisada em 25/11 · validade 09/12 · ENV-2026-0012 (WhatsApp) | comprovado, **recebimento não confirmado** |
| Aceite final | "Não informado — nenhum aceite final registrado" | **pendente** (regra é a T-F5-04) |
| Amostra e dinheiro | ACE-2026-0037 aprovada · lote/validade em branco · **divergência** com a tabela da proposta · COB-2026-0031 observada · **sem pagamento** | **divergente** |
| Áreas | Regulatório HND-2026-0014: responsável "Teste do nome da pessoa" e **prazo vencido em 07/12** | **divergente** |
| Pendências | **7**, cada uma com dono | — |
| Prontidão | **"a confirmar"** — nunca "apto" | — |

**A divergência real que a tela mostra:** a tabela dentro da proposta marca as três amostras como
não aprovadas, mas existe o aceite **ACE-2026-0037** aprovado. O cartão mostra as duas fontes e diz
"precisam ser conferidas" — não escolhe uma.

## Permissão: quem vê o quê (decidido no SERVIDOR)

| Papel | Pedidos | Valores |
|---|---|---|
| gestor / admin | todos | vê |
| vendedor | só os dele | vê |
| **usuário de área** | só os encaminhados à área dele | **não vê** (403 se pedir) |

A trava de valor funciona como no `/handoff-documento`: pedir os valores sem permissão devolve
**403** e grava a tentativa na Trilha (`acao = ler_prontidao_valores`, `resultado = negado`).
A negativa aparece na tela **em português** — nunca "Something went wrong".

## Prova — 23/23 (`scripts/tf5002-prova-tela.py`)

| # | Critério | Resultado |
|---|---|---|
| A | a tela abre no pedido real, não no de demonstração | PASS |
| B | proposta 2026-0077, envio ENV-2026-0012 e próxima ação atrasada aparecem | PASS |
| C | aceite final como não informado | PASS |
| D | lote/validade pendentes e divergência da amostra | PASS |
| E | pagamento não confirmado | PASS |
| F | responsável de teste e prazo vencido apontados | PASS |
| G | prontidão "a confirmar" e **nunca** "apto" | PASS |
| H | administrador vê os valores (R$ 42.500,00) | PASS |
| I | exemplos fictícios marcados; ida e volta devolve a tela igual | PASS |
| J | **zero gravação** na tela do administrador | PASS |
| K | usuário de área vê **só** o pedido dele, sem o de demonstração e sem erro | PASS |
| L | **nenhum valor** no cartão da área (nem R$, nem 42.500, 41.150, 34.000, 8.500) | PASS |
| M | o botão "Pedir os valores" mostra a **negativa do servidor** em português | PASS |
| N | **zero gravação** na tela da área | PASS |

Provas em tela: `artifacts/tf5002-1-dados-reais.png` (admin), `tf5002-3-usuario-de-area.png` e
`tf5002-4-negativa-valor.png` (área + negativa).

## Defeitos meus, encontrados e corrigidos na execução

1. **A rota não subia.** Arquivo de hook grande demais (32 KB) — a rota respondia 404 sem erro
   visível, e o log não mostrava nada. Diagnosticado com uma rota mínima de teste; corrigido
   reescrevendo com helpers inline e depois **removendo a rota de diagnóstico** (v0.0.296).
2. **A tela abria no pedido de demonstração** (`CICLO-F4-008`), não no real. Os pedidos reais vêm
   primeiro na lista; o de ensaio fica no fim e nunca aparece para usuário de área.
3. **Usuário de área via "Something went wrong" e lista vazia.** A lista de pedidos bloqueava quem
   não tinha papel comercial; agora devolve os pedidos encaminhados à área dele.
4. **A negativa de valor aparecia como código técnico.** Agora é dita em português, com a razão.

## Usuário de ensaio (decisão sua, 14:41)

Criado **um** usuário sem papel comercial, com área `regulatorio`, nome **"ENSAIO T-F5-02
(Regulatório)"**. Serve **só** para provar a negativa de valor. Não tem acesso a nada além do
encaminhado ao Regulatório. Fica para você decidir depois se mantém ou remove.

## Limites declarados

- **Não é integração** com ERP, CRM ou Financeiro: lê as coleções que o próprio sistema já tem.
- A regra de fechamento, a conciliação financeira e o desconto da amostra são as T-F5-03 e T-F5-04.
- A tela **não** fecha, não altera, não apaga e não envia.
