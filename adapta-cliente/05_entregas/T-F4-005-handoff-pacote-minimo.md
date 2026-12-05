# T-F4-005 — Handoff com pacote mínimo para as áreas

**Task:** T-F4-005 (SPEC-4-003, onda 5) · **Fase 4**
**Champion:** Fábio · **Concluída em:** 05/12/2026
**Versões:** v0.0.250–266 · **QA:** verde em todas

---

## O que ficou no sistema

O pedido é encaminhado às **áreas de execução**, cada uma recebendo o que precisa para começar, com responsável, prazo e aceite obrigatório. Cada área vê só o que é dela.

### Ampliação autorizada pelo champion (04/12/2026)
O escopo previa 4 áreas (P&D, Regulatório, PCP, Produção). Ele autorizou as **10 do documento `Tipos_de_Pedidos.md`**: Vendas, Financeiro, Regulatório, P&D/Laboratório, Área Técnica, PCP, Produção, Envase, Compras/Estoque, Logística. A lista é **configurável** em `areas_handoff` — nova área entra por configuração, sem migration.

### A proposta dentro do pacote (segunda consideração dele, 04/12)
> "cada área deve receber a proposta para saber exatamente o que o cliente comprou e o que a Florus deve fazer. Para as áreas que não têm relação com o comercial ou o financeiro, não é necessário informar valores."

E sobre a trava:
> "Sim — regra no servidor: a área sem permissão recebe erro ao pedir os valores."

| Área | Recebe valor? |
|---|---|
| Vendas · Financeiro · gestor/admin | **sim** (`versao='com_valor'`) |
| Regulatório · P&D · Área Técnica · PCP · Produção · Envase · Compras/Estoque · Logística | **não** (`versao='sem_valor'`) |

---

## Como a trava funciona

`handoff_documentos` guarda **duas linhas** por encaminhamento, com RLS por versão:
- `com_valor` → gestor, admin, Vendas, Financeiro
- `sem_valor` → gestor, admin e a própria área

A versão sem valor passa por `tiraDinheiro()`, que remove de **qualquer bloco** (não só do investimento) toda linha com `R$`, valor monetário, "sinal", "pagamento", "crédito", "valor restante", "parcela", "PIX" ou "favorecido". Também saem o bloco de investimento e o objetivo de custo dos produtos.

Área operacional pedindo `versao=com_valor` recebe **403** com explicação, e a tentativa é gravada na Trilha como `acao='ler_documento_handoff'`, `resultado='negado'`.

**Marcador nunca sai cru:** `{{amostras_aprovadas}}` vira tabela (ID, descrição, lote, validade) e uma guarda final troca qualquer `{{…}}` restante por "(a preencher)".

---

## Coleções e migrations

| Migration | O que fez |
|---|---|
| **0056** | `areas_handoff` (catálogo das 10 áreas), `handoffs`, `users.areas`, 4 alçadas (`superficie='handoff'`) |
| **0057** | semeia as 10 áreas com pacote mínimo de cada uma |
| **0058** | `created`/`updated` nas coleções novas |
| **0059** | `areas_handoff.ve_valor` + `handoff_documentos` com RLS por versão |
| **0060** | `handoffs.arquivado` + `motivo_arquivamento` (e o mesmo em `handoff_documentos`) |

**Alçadas (fail-closed):** `enviar_handoff` → gestor · `aceitar_handoff`, `recusar_handoff`, `concluir_handoff` → vendedor.

## Rotas

| Rota | Para quê |
|---|---|
| `GET /handoff-pedido` | o que já foi encaminhado, por área, e o que falta |
| `POST /handoff/enviar` | encaminhar (gestor/admin) |
| `POST /handoff/decidir` | aceitar · recusar (motivo ≥10) · concluir |
| `GET /handoff-minhas` | a caixa de entrada da área |
| `GET /handoff-documento` | o documento que a área recebeu |
| `POST /handoff/regerar-documento` | reescreve o documento de entregas já feitas (gestor/admin) |
| `POST /handoff/arquivar` | arquiva/desarquiva encaminhamento, com motivo e Trilha |

Os hooks estão em **3 arquivos** (`handoff_areas`, `handoff_decisao`, `handoff_documento`): arquivo grande **trunca** ao publicar.

---

## Teste humano — aceite declarado

| Data | Palavras do champion |
|---|---|
| 04/12/2026 | "Teste e tudo funcionou como você previu" — com as duas considerações acima |
| 05/12/2026 | "Deu certo o teste do documento do regulatorio" |

## Verificação automática (revalidação do zero em 05/12)

**Bateria A — ciclo e permissões: 11/11**
C1 pedido criado · C2 área sem responsável vira pendência nomeada · C3 vendedor não encaminha (403) · C4 gestor encaminha · C5 duplicidade negada · C6 quem não é da área não decide (403) · C7 recusa com motivo <10 barrada · C8 ação inválida barrada · C9 aceite registra estado · C10 conclusão após aceite · C11 transição ilegal barrada (409)

**Bateria B — documento e trava: 13/13**
C12 área operacional recebe sem valor · C13 sem `R$` · C14 sem 34.000/8.500 · C15 sem marcador · C16 sem bloco de investimento · C17 amostra ACE-2026-0037 preenchida · C18 sem título órfão de PIX · C19 proposta e escopo presentes · C20 gestor lê a versão com valor · C21 versão com valor tem investimento · C22 área sem permissão recebe 403 · C23 tentativa negada na Trilha · C24 só o encaminhamento do processo aparece

---

## Defeitos meus encontrados nesta task (todos corrigidos)

1. `select areas` em `users` com `maxSelect: 20` e `values: []` — o PocketBase recusa. Passou a uma área por pessoa.
2. `matriz_alcadas` exige `superficie` — as 4 alçadas nasceram sem ela.
3. `sort '-created'` em coleções sem carimbos — a lição da T-F4-003 voltando (migration 0058).
4. **Esqueci de publicar o hook depois da migration** — rota respondia 404.
5. **Arquivo grande trunca ao publicar** — `handoff_areas.js` chegou cortado no meio do laço e derrubou o build. Dividido em 3 hooks.
6. **Gravava só UMA versão do documento** — "Ver com valores" não tinha o que abrir.
7. **VAZAMENTO DE DINHEIRO (o mais grave):** o bloco de CONDIÇÕES levava **R$ 34.000,00** e **R$ 8.500,00** para a área operacional. Eu limpava só o bloco de investimento — a regra do champion vale para o documento inteiro.
8. **Marcador `{{amostras_aprovadas}}` saía cru** no documento entregue.
9. **A correção criou dois defeitos:** numeração do escopo com buraco (1,2,3,4,5,7,8…) com "em 20 etapas" cravado; e título "PIX por CNPJ" órfão. Corrigidos: renumera, conta as etapas reais e remove título sem conteúdo.
10. **Afirmei um estado errado ao champion:** disse que ainda não havia regerado o documento, já tendo regerado.
11. **Na limpeza, arquivei por engano o encaminhamento do champion** (HND-2026-0014). Desfeito e conferido.
12. **Deixei `users.areas='pcp'` no vendedor de teste** desde a prova de permissão da T-F4-005 — resíduo que fez um teste meu passar pelo motivo errado. Limpo; um usuário de teste com área é um furo na prova de permissão.

---

## Pendências abertas (não bloqueiam o uso)

| # | Pendência | Dono | Efeito hoje |
|---|---|---|---|
| 1 | **Lote e validade da amostra ACE-2026-0037** em branco | Champion | A tabela mostra "lote a definir / validade a definir". O passo 1 do escopo exige o dado |
| 2 | **Responsável e prazo padrão das 10 áreas** | Champion | Sem responsável, o sistema **não encaminha** e mostra pendência nomeada (desenho previsto) |
| 3 | Responsável do HND-2026-0014 com o texto de teste "Teste do nome da pessoa" | Champion (nome do dono) | O encaminhamento funciona; o nome exibido é de teste |

## Resíduo declarado
- Encaminhamentos de teste que eu criei no pedido real **20260929-0003** foram **arquivados** (não apagados): HND-2026-0006, 0011, 0012, 0013. Fica visível apenas o HND-2026-0014, do champion.
- Pedidos de prova `RV-*` e `RV2-*` criados na revalidação foram arquivados no mesmo dia.

---

## O que fica para a T-F4-006
Atraso, timeout, escalonamento e reabertura de handoff. O campo `prazo_em` já existe e é preenchido no envio; a T-F4-006 constrói o alerta, o escalonamento e o timeout em cima dele.
