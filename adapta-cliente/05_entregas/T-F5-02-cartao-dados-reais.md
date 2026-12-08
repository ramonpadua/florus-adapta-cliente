# T-F5-02 — Ligar a visão às informações permitidas do sistema

**SPEC:** 5-001 · **Task:** T-F5-02 · **Fase:** 5
**Autorização:** 07/12/2026 14:41 — *"Autorizo implementar a T-F5-02: pedido da Maria e pode criar o usuário de ensaio"*
**Versão:** 0.0.283 → **0.0.298** (build `c740ba3`) · **QA do Skip:** verde
**Estado:** implementação pronta, **teste humano pendente** (correção visual pedida em 07/12 21:37 aplicada na v0.0.298)

## O que mudou

A tela **Prontidão para fechar** (entregue na T-F5-01 com dois exemplos fictícios) passou a **ler as
informações reais** do pedido escolhido. Os dois exemplos continuam disponíveis para conferência e
seguem marcados como fictícios.

**Nada foi criado no banco:** nenhuma coleção, nenhum campo, nenhuma migration. Há uma rota nova de
leitura (`/prontidao-fechamento`) e a de apoio (`/prontidao-fechamento/pedidos`).

## O que a tela mostra no pedido real (20260929-0003 · Maria Erotides SA)

| Grupo | O que aparece | Estado |
|---|---|---|
| Proposta e envio | proposta 2026-0077 v1, revisada em 25/11/2026; validade 09/12/2026; envio ENV-2026-0012 por WhatsApp | recebimento **não confirmado** |
| Próxima ação | FU-2026-0001, prazo 30/11/2026 | **atrasada há 7 dias** |
| Aceite final | nenhum aceite final registrado | **não confirmado** |
| Amostra e dinheiro | aceite ACE-2026-0037 aprovado, lote e validade em branco; tabela dentro da proposta marca as amostras como **não aprovadas** | **divergência** |
| Cobrança | COB-2026-0031, R$ 300,00, observada; nenhum pagamento; envio da amostra não liberado | **pendente** |
| Áreas | Regulatório / Qualidade, responsável "Teste do nome da pessoa", prazo 07/12/2026 | **prazo vencido** |
| Pendências com dono | **7**, cada uma com o dono nomeado | — |
| Prontidão | "a confirmar" | nunca "pronto para fechar" |

## Prova em tela — 27/27 (`scripts/tf5002-prova-tela.py`)

| Código | Critério | Resultado |
|---|---|---|
| A | abre no pedido real da Maria, não no de demonstração | PASS |
| B | proposta 2026-0077, envio ENV-2026-0012 e próxima ação atrasada | PASS |
| C | aceite final como não informado | PASS |
| D | lote/validade em branco e divergência da amostra | PASS |
| E | pagamento não confirmado | PASS |
| F | responsável com texto de teste e prazo vencido | PASS |
| G | prontidão "a confirmar" e a palavra "apto" ausente | PASS |
| H | valores visíveis para o admin | PASS |
| I | exemplo fictício marcado e a volta ao real idêntica | PASS |
| J | **zero gravação** na sessão do admin | PASS |
| K | usuário de área vê **só** o pedido dele, sem o de demonstração e sem erro | PASS |
| L | **nenhum valor** no cartão da área (nem R$, nem 42.500, 41.150, 34.000, 8.500) | PASS |
| M | o botão "Pedir os valores" mostra a **negativa do servidor** em português | PASS |
| N | **zero gravação** na tela da área | PASS |
| O | o botão de pedir valores tem fundo próprio, contraste **19,3:1** e opacidade 1 | PASS |
| O | os 4 botões secundários têm borda visível (**2,56:1** cada) | PASS |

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

## Correção visual pedida pelo champion (07/12/2026, 21:37)

**O que ele viu:** *"o botão 'Pedir os valores ao servidor' não parece botão: ele está transparente e
o contorno, no meu monitor, não dá para ver. No mais, tudo funcionou conforme você descreveu."*

**Causa:** o botão usava a variante `outline` do componente `Button`, cujo estilo é
`bg-transparent` + `border-input`. No tema deste projeto a borda (`--input`) é 91% de luminosidade —
cinza quase branco sobre cartão branco. Medi o contraste: **1,07:1** (o mínimo legível é 3:1 para
elementos de interface). Não era impressão do monitor dele: o botão era praticamente invisível.

**Duas correções, na ordem em que decidi:**

1. **O botão que ele apontou** passou a sólido: fundo `bg-primary` (quase preto), texto claro, negrito,
   ícone e largura total no celular — v0.0.297. Contraste medido: **19,3:1**.
2. **A causa raiz era o próprio tema**, e o mesmo defeito estava nos outros botões secundários da tela
   (*Exemplo A*, *Exemplo B*, *Atualizar*, *Voltar*). Corrigi na variante `outline` do componente:
   `bg-white` + `border-slate-400` — v0.0.298. Contraste da borda medido: **2,56:1** em todos.

Aplicar a correção no tema, e não só naquele botão, evita que o mesmo defeito reapareça em cada tela
nova que usar botão secundário.

**Critérios novos na bateria de prova** (`scripts/tf5002-prova-tela.py`, agora **27/27**):

| Código | Critério | Medida | Resultado |
|---|---|---|---|
| O | o botão de pedir valores tem fundo próprio (não transparente) | `rgb(2,8,23)` ≠ branco | PASS |
| O | contraste texto × fundo ≥ 4,5:1 (WCAG AA) | **19,3:1** | PASS |
| O | opacidade do botão = 1 | 1.0 | PASS |
| O | os 4 botões secundários têm borda visível (≥ 2:1) | **2,56:1** cada | PASS |

**Limite declarado:** a medição foi feita em Chromium a 1280 px. O monitor dele pode ter calibração
diferente; a decisão final de legibilidade é dele olhando a tela.

**Consequência fora desta task:** a variante `outline` é compartilhada por todas as telas. Varri
Fila, Trilha, Folder, Conteúdos, Encaminhamentos, Envios, Catálogo e Lista de Pedidos sem encontrar
botão branco sobre fundo escuro nem regressão visual.

## Usuário de ensaio (decisão sua, 14:41)

Criado **um** usuário sem papel comercial, com área `regulatorio`, nome **"ENSAIO T-F5-02
(Regulatório)"**. Serve **só** para provar a negativa de valor. Não tem acesso a nada além do
encaminhado ao Regulatório. Fica para você decidir depois se mantém ou remove.

**Registro de manutenção:** o `tmp/` do meu ambiente é limpo entre sessões e levou junto a senha
desse usuário. Recriei a credencial e o login voltou a funcionar; nada no pedido ou na tela mudou.

## Limites declarados

- **Não é integração** com ERP, CRM ou Financeiro: lê as coleções que o próprio sistema já tem.
- A regra de fechamento, a conciliação financeira e o desconto da amostra são as T-F5-03 e T-F5-04.
- A tela **não** fecha, não altera, não apaga e não envia.
