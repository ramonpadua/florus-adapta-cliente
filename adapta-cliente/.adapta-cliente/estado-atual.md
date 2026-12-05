# Estado atual — Adapta Cliente

- task_id: T-F4-005 (handoff com pacote mínimo para as áreas — SPEC-4-003, onda 5)
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-003-handoff-pacote-minimo.md
- etapa: aguardando_teste_humano
- autorizacao_implementacao: confirmada 04/12/2026 — "Faça a implementação de todas as áreas." Ampliação autorizada sobre a SPEC-4-003: **10 áreas**, não as 4 do escopo.
- teste_humano: APROVADO 04/12/2026 — "Teste e tudo funcionou como você previu", com duas considerações: (1) cada área deve receber a **proposta**, para saber o que o cliente comprou; (2) áreas sem relação com comercial ou financeiro **não precisam de valores**. Ambas implementadas na v0.0.255–256 e **pendentes de novo teste**.
- verificacao_automatica: passou — **18/18** (envio, duplicidade, pendência nomeada, pacote e prazo, permissão por área, aceite, recusa com motivo, conclusão, trilha) + prova da trava de valor: PCP recebe 4502 bytes **sem** investimento/valor/objetivo de custo; Financeiro recebe 5369 bytes **com** investimento; área operacional pedindo `com_valor` recebe **403** e a tentativa cai na Trilha como `negado`. Migrations 0056–0059 conferidas no schema. v0.0.256 com QA verde.
- aprendizado: pendente
- ultima_acao: proposta incluída no pacote do encaminhamento (v0.0.255–256): `areas_handoff.ve_valor`, coleção `handoff_documentos` com RLS por versão, rota `/handoff-documento`, e os hooks divididos em 3 arquivos (`handoff_areas`, `handoff_decisao`, `handoff_documento`) porque arquivo grande **trunca** ao publicar.
- proxima_acao: novo teste humano do documento com valores (Vendas/Financeiro) e sem valores (demais áreas)
- atualizado_em: 2026-12-04T22:00:00-03:00

---
## A consideração do champion (04/12/2026) e como ficou
- **"Cada área deve receber a proposta para saber exatamente o que o cliente comprou e o que a Florus deve fazer."** — a proposta entra no pacote, montada do documento real (`propostas.blocos` + `produtos`), não digitada.
- **"Para as áreas que não têm relação com o comercial ou o financeiro, não é necessário informar valores."** — `areas_handoff.ve_valor`: **Vendas e Financeiro = true**; as outras 8 = false.
- **"Sim — regra no servidor: a área sem permissão recebe erro ao pedir os valores."** — o valor mora numa linha separada (`handoff_documentos.versao='com_valor'`) que a área operacional **não consegue ler**; a rota devolve 403 e registra a tentativa na Trilha. Não é escondido na tela.

## Como o documento fica (verificado no banco)
| Área | Versão | Tamanho | Tem investimento? | Tem valor? |
|---|---|---|---|---|
| PCP (Maria, HND-2026-0011) | sem_valor | 4.502 B | **não** | **não** |
| Financeiro (Maria, HND-2026-0012) | com_valor | 5.369 B | **sim** | sim |
| Financeiro (mesma, conferência) | sem_valor | 4.657 B | **não** | não |

---
## Defeitos meus encontrados nesta task (todos corrigidos)
1. `select areas` em `users` com `maxSelect: 20` e `values: []` — o PocketBase recusa. Passou a uma área por pessoa, com as 10 semeadas.
2. `matriz_alcadas` exige `superficie` — as 4 alçadas novas nasceram sem ela.
3. `sort '-created'` em coleções sem carimbos — **a lição da T-F4-003 voltando**; migration 0058 resolveu.
4. **Esqueci de publicar o hook depois da migration** — a rota `/handoff-documento` respondia 404. Corrigido publicando os dois.
5. **Arquivo grande trunca ao publicar**: o `handoff_areas.js` chegou cortado no meio do laço e derrubou o build. Resolvido dividindo em **3 hooks pequenos**.

---
## Aguardando do champion
- **Responsável de cada uma das 10 áreas** (nome) e **e-mail** de quem for usar o sistema.
- **Prazo padrão por área** (em dias), ou um único provisório.
- Sem responsável, o sistema **não encaminha** e mostra a área como pendência nomeada — desenho previsto (CA-4-015), não remendo.

---
## Fechamento da T-F4-004 (30/11)
- Aceite: "Está no ponto, pode concluir a T-F4-004". Relatório em `05_entregas/T-F4-004-pagamento-pendencia-conciliacao.md`. Fase 4: 4/9.

---
## Fechamento da Fase 3 (25/11)
- Revisão do consultor (Ramon Pádua): 8/8 evidências e aceites conferidos; check-fase-3.md assinado; Fase 3 arquivada em 05_entregas/fase-3/.
