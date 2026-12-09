# Estado atual — Adapta Cliente

- fase: **5 — liberada em 07/12/2026** (F4 aprovada com ressalvas)
- task_id: **T-F5-07 — Revalidar entrada, catálogo e cálculo**
- champion: Fábio
- spec: **SPEC-5-003** (Validação transversal), linhas **F1 entrada/pipe**, **F1 acesso** e **F2 catálogo/cálculo**; lida da cópia `work/fase5/spec-5-003-validacao-transversal.md`
- etapa: **aguardando_autorizacao**
- autorizacao_implementacao: **ausente**
- teste_humano: **pendente**
- verificacao_automatica: **pendente** — nada alterado no produto
- aprendizado: pendente
- ultima_acao: T-F5-07 **analisada** em 09/12/2026, com o recorte F1–F2 **já executado em leitura** (nenhum código alterado). **Três FALHAS reais encontradas**, duas delas no cálculo: **(A) ANVISA é somada POR LINHA, não por produto** — duas linhas do mesmo produto com R$ 450 geraram **R$ 900** de ANVISA (a regra do champion de 20/10 é "uma vez por produto", o hook fez `anvisaTotal = anvisaUn` dentro do laço); **(B) a trilha de preço diz "vigente" 81,11 para o produto 125231, e o catálogo tem 68,25** — divergência entre as duas fontes, justamente o que o consultor mandou não somar sem comprovar; **(C) produto não aprovado só é barrado se o campo `produto_nome` vier preenchido** — pela API direta o create dá 400 genérico; preenchido, cai em `nao_calculavel` com pendência nomeada (funciona, mas por acidente do campo obrigatório). **O que passou:** duplicidade de pedido negada; campos obrigatórios exigidos; RLS bloqueia leitura de pedido alheio (0 itens) e criação em nome de outro (400); conversão `kg = qtd × tamanho ÷ 1000` correta; lote abaixo do mínimo sugere o mínimo e alerta sem travar; exceção sem motivo negada e com motivo registrada; produto inexistente vira `nao_calculavel`.
- proxima_acao: **aguardar autorização do champion** para implementar o plano da T-F5-07.
- regra: T-F5-07 é **regressão**; cada linha termina PASS / FALHA / NÃO TESTADO / NÃO APLICÁVEL. **Falha não se corrige em silêncio** — a SPEC manda parar, registrar cenário e evidência e abrir correção pelo processo.
- continuidade: versão vigente **0.0.320**; o código no repositório de documentos é anterior.
- atualizado_em: 2026-12-09T15:20:00-03:00

## T-F5-07 — o que a análise encontrou (nada corrigido ainda)

### A. ANVISA somada por linha, quando a regra é uma vez por produto
`calculo_investimento.js` faz, dentro do laço de itens: `const anvisaTotal = anvisaUn` e depois `compProjeto.anvisa += anvisaTotal`. Com **duas linhas do mesmo produto** a R$ 450, o projeto somou **R$ 900**. A decisão do champion (20/10/2026) é explícita: *ANVISA = UMA VEZ POR PRODUTO*, e ela **já regrediu uma vez** (v0.0.141 — "hook errado corrigido"). A Cotação, no navegador, soma por produto; o hook não.

### B. Trilha de preço × catálogo: 81,11 na trilha, 68,25 no catálogo
O produto `125231` (Hidratante Vegano Standard) tem **uma** linha na trilha com estado `vigente`, de 68,25 para **81,11**, criada em 26/10 18:58:50. No mesmo instante há um `rollback` de 81,11 para 68,25. O catálogo está em **68,25**. Ou seja: o preço efetivo é o do rollback e a linha "vigente" ficou apontando para o valor que foi desfeito.

**A causa provável, a confirmar:** ao aprovar, o hook marca `estado='vigente'` e depois desmarca os vigentes anteriores apontando `substituido_por` para o registro **novo**; quando esse registro é desfeito por rollback, ele vira `rollback` — mas a linha anterior continua `substituido` apontando para um registro que não é vigente. A trilha fica sem nenhuma linha vigente de verdade e mantém uma "vigente" que o catálogo não confirma.

### C. Produto não aprovado: barrado por acidente
A checagem que importa (produto só entra se `status='aprovado'`) existe e funciona: no caminho completo, a linha vira `nao_calculavel` com `produto_nao_aprovado_ou_inexistente:<id>`. Mas o campo `produto_nome` é **obrigatório** e só é preenchido quando o produto é encontrado — então, pela API, um produto inválido dá **400 "Failed to create record"**, sem dizer o motivo. O vendedor na tela vê a pendência; quem integra pela API vê erro genérico.

### O que passou na leitura (PASS)
| Item | Evidência |
|---|---|
| Pedido duplicado negado (índice único parcial ativo) | 400 |
| Campos obrigatórios exigidos (empresa, contato, intenção, produto) | 400 com o campo nomeado |
| RLS: vendedor B lê pedido alheio | 200 com **0 itens** |
| RLS: vendedor B cria pedido em nome de outro | 400 |
| Conversão `kg = qtd × tam ÷ 1000` (g e mL iguais) | 20 kg para 100 × 200 g |
| Abaixo do mínimo: sugere o mínimo + alerta, sem travar | mínimo 200 kg ≈ 1000 un |
| Exceção abaixo do mínimo sem motivo | 400 com a regra dita |
| Exceção com motivo | 200, `regra_aplicada='excecao_pedido_do_cliente'` |
| Produto inexistente/não aprovado no cálculo | `nao_calculavel` com pendência nomeada |
| Catálogo: 111 aprovados vivos, 0 sem campo mínimo, 0 vencidos | conferido no banco |

## Resíduos declarados desta análise (nada apagado)

- 2 registros em `composicao` e 1 em `investimento` do cenário `CICLO-T507` (retenção impede apagar).
- Pedidos `CICLO-T507-A` e `CICLO-T507-INV` arquivados **por ID**.
- 1 usuário `ENSAIO T507 (vendedor B)` — delete exige superusuário; o Fábio remove no painel.

## Lacuna documental do consultor (continua)

As três SPECs da Fase 5 (5-001, 5-002, 5-003) **não estão em `04_fase-atual/specs/`**.
