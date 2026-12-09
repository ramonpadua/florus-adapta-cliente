# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas)
- task_id: **T-F5-07 — Revalidar entrada, catálogo e cálculo**
- champion: Fábio
- spec: **SPEC-5-003** (Validação transversal), linhas F1 entrada/pipe, F1 acesso, F2 catálogo/cálculo
- etapa: **aguardando_teste_humano**
- autorizacao_implementacao: **confirmada 09/12/2026 14:35** — *"Pode"*
- teste_humano: **pendente**
- verificacao_automatica: **passou** — v0.0.321→324. `tf5007-tdd` **16/16**, `tf5007-f1f2` **35/35** (matriz F1–F2), `tf5008-tdd` **20/20**, `tf5008-fila-tdd` **8/8**, `tf5006-tdd` **22/22**, `tf5005-tdd` **22/22**, `tf5004-fechamento-tdd` **37/37**, `tf5003-desconto-tdd` **23/23**, `tf4006-tdd` **44/44**; telas **22/22**, **19/19**, **33/33**. QA do Skip verde em 321/322/323/324.
- aprendizado: pendente (capturar na conclusão)
- ultima_acao: T-F5-07 **implementada** (v0.0.324). **Cinco defeitos reais corrigidos**, além dos três da análise: **(A) ANVISA somada por linha** no `calculo_investimento.js` (CREATE e UPDATE) — agora `anvisaJaCobrada` por produto; **(A2) a MESMA falha na tela**, na `Cotacao.tsx` — duas linhas do mesmo produto mostravam R$ 450 cada e o Total Geral saía R$ 450 mais alto (4.696,25 → **4.246,25**); **(B) trilha de preço com "vigente" fantasma** — o rollback não desmarcava o registro revertido; agora desmarca com `substituido_por`, e o dado histórico foi corrigido pelo caminho oficial (rollback com motivo), não por escrita direta; **(C) produto não aprovado** morria em "Failed to create record" — agora vira `nao_calculavel` com o motivo escrito; **(D) o formulário do pedido caía inteiro** (`Criado com o Skip`) quando `quantidade` ou `tamanho` vinham como NÚMERO — `item.quantidade.replace is not a function`, `tamanho.trim is not a function`; corrigido em `Cotacao.tsx` e `FormularioPedido.tsx` com `String(...)` antes de operar, incluindo `parseValor` e `extrairTamanho`.
- proxima_acao: **aguardar o teste humano do champion** (4 passos) e o aceite; nada mais é alterado até lá.
- regra: T-F5-07 é **regressão**; cada linha termina PASS / FALHA / NÃO TESTADO / NÃO APLICÁVEL. **NÃO TESTADO declarado:** conferência do Financeiro e da área técnica sobre o preço (a SPEC pede); prova feita com dados de ensaio.
- continuidade: versão vigente **0.0.324**; o código no repositório de documentos é anterior.
- atualizado_em: 2026-12-09T17:55:00-03:00

## T-F5-07 — matriz F1–F2 (SPEC-5-003)

| Item | Resultado | Evidência |
|---|---|---|
| F1 pedido rastreável com tags, prioridade, equipe, próxima ação | **PASS** | F1.2–F1.6 |
| F1 pedido deixa evento na Trilha | **PASS** | F1.7 |
| F1 número repetido é negado | **PASS** | F1.8 |
| F1 campos obrigatórios exigidos **com o nome** | **PASS** | F1.9–F1.10 |
| F1 outro vendedor não lê nem cria pedido alheio | **PASS** | F1.12–F1.13 |
| F2 todo aprovado tem preço, lote mínimo, unidade, fonte e vigência | **PASS** | F2.1 — 0 de 111 faltando |
| F2 unidades mL/g (emenda 15/10) | **PASS** | F2.3 |
| F2 conversão kg = qtd × tamanho ÷ 1000 | **PASS** | F2.6 |
| F2 abaixo do mínimo: sugere mínimo + un + alerta, sem travar | **PASS** | F2.7–F2.10 |
| F2 exceção sem motivo negada / com motivo registrada | **PASS** | F2.13–F2.15 |
| F2 produto não aprovado vira não calculável, nomeado | **PASS** | F2.16–F2.17 |
| **F2 ANVISA uma vez POR PRODUTO (servidor e tela)** | **PASS** | F2.19 + tela 4.246,25 |
| F2 política ausente não some (revisão de preço) | **PASS** | F2.20 |
| F2 trilha: no máximo um vigente, e bate com o catálogo | **PASS** | F2.21–F2.22 |
| **F2 preço conferido por Comercial/técnico e Financeiro** | **NÃO TESTADO** | pendência do champion |

## Defeitos corrigidos nesta task

| # | Onde | O que era | O que é |
|---|---|---|---|
| A | `calculo_investimento.js` (CREATE+UPDATE) | ANVISA × nº de linhas: R$ 900 para 2 linhas do mesmo produto | ANVISA × nº de produtos distintos |
| A2 | `src/components/Cotacao.tsx` | mesma falha na tela; Total Geral R$ 450 acima | 1ª linha paga, 2ª mostra R$ 0,00 |
| B | `pocketbase/hooks/trilha_preco.js` | rollback deixava o revertido como `vigente` (trilha 81,11 × catálogo 68,25) | revertido vira `substituido` com `substituido_por` |
| C | `calculo_composicao.js` | produto não aprovado → 400 "Failed to create record" | `nao_calculavel` com pendência e nome explicando |
| D | `Cotacao.tsx`, `FormularioPedido.tsx` | quantidade/tamanho numéricos derrubavam o formulário inteiro | `String(...)` antes de `replace`/`trim`/`parseValor` |

## Dado histórico corrigido — declarado

O produto `125231` (Hidratante Vegano Standard) tinha uma linha `vigente` de R$ 81,11 desfeita por rollback. Corrigi **pelo caminho oficial** (novo rollback com motivo), que aplicou R$ 68,25 no catálogo e desmarcou o registro: `3sjacso0sqig7ur` → `substituido`, apontando para o rollback novo. **Nenhum preço foi escolhido por mim** — o valor aplicado é o que o próprio catálogo já praticava.

## Resíduos declarados (nada apagado)

- Pedidos `CICLO-T507-*` arquivados por ID; `CICLO-T507-DEMO` fica **vivo** para o teste do champion.
- Registros em `composicao` e `investimento` do cenário — retenção impede apagar.
- Usuários `ENSAIO T507`/`ENSAIO T508` — delete exige superusuário; o Fábio remove no painel.
