# Estado atual — Adapta Cliente

- task_id: **nenhuma ativa** (T-F4-005 concluída em 05/12/2026)
- champion: Fábio
- etapa: **concluida**
- proxima_task_sugerida: **T-F4-006** (atraso, timeout, escalonamento e reabertura de handoff) — depende de T-F4-005, concluída
- atualizado_em: 2026-12-05T13:50:00-03:00

---

## T-F4-005 — CONCLUÍDA (05/12/2026, v0.0.250–266)

- **spec:** `04_fase-atual/specs/spec-4-003-handoff-pacote-minimo.md`
- **autorização:** 04/12/2026 — "Faça a implementação de todas as áreas." Ampliação sobre a SPEC: **10 áreas**, não as 4 do escopo.
- **teste humano:** **APROVADO em duas rodadas.** 04/12 — "Teste e tudo funcionou como você previu" (com as duas considerações). 05/12 — **"Deu certo o teste do documento do regulatorio"**.
- **verificação automática:** revalidação do zero **11/11** (ciclo e permissões) + **13/13** (documento e trava). Migrations **0056–0060 conferidas no schema**.
- **aprendizado:** registrado abaixo.
- **relatório:** `05_entregas/T-F4-005-handoff-pacote-minimo.md`

### O que ficou
Encaminhamento do pedido às **10 áreas** com pacote mínimo, responsável, prazo e **aceite obrigatório**; permissão por área. A **proposta vai no pacote**, montada de `propostas.blocos`+`produtos`. **Vendas, Financeiro e gestor** veem valor; as outras 8 não — e a trava é **do servidor**: área sem permissão recebe **403** ao pedir a versão com valores, com a tentativa na Trilha.

### Pendências abertas (não bloqueiam o uso)
1. **Lote e validade da amostra ACE-2026-0037** em branco — dado do champion; a tabela mostra "a definir".
2. **Responsável e prazo padrão das 10 áreas** — sem responsável o sistema não encaminha e mostra pendência nomeada (desenho previsto, CA-4-015).
3. Responsável do HND-2026-0014 com o texto de teste "Teste do nome da pessoa" — será trocado quando o dono da área for informado.

### Resíduo declarado
Encaminhamentos de teste que EU criei no pedido real **20260929-0003** foram **arquivados**, não apagados: HND-2026-0006, 0011, 0012, 0013. Visível: apenas HND-2026-0014, do champion. Pedidos de prova `RV-*`/`RV2-*` arquivados no mesmo dia. Lista de pedidos: **2 vigentes** (20260929-0003 Maria, 20260921-0005 Florus).

---

## APRENDIZADO — T-F4-005

**Regra de negócio que fica:** a decisão do champion vale para o **artefato inteiro**, não para o pedaço que eu estava mexendo. Ele disse "áreas sem relação com comercial/financeiro não precisam de valores"; eu apliquei só ao bloco de *investimento* e o valor do sinal morava no bloco de *condições* — R$ 34.000 vazaram para o Regulatório. **Regra de bolso: procurar o NÚMERO no documento todo, não o título do bloco.**

**Regra técnica que se repete:** marcador (`{{…}}`) no artefato entregue é **defeito**, nunca pendência de conteúdo. Ou preenche, ou não existe — com guarda final que não deixa sobrar.

**A correção cria defeito novo:** ao tirar linhas de uma lista numerada e de um texto com total cravado, a numeração fura e o número mente. Contar, renumerar e remover título vazio fazem parte da correção, não são acabamento.

**Resíduo de teste em dado real é dívida:** eu criei encaminhamentos, digitei nomes de teste e deixei `users.areas` preenchido no vendedor de teste. Um usuário de teste com área é **furo na prova de permissão** — foi o que fez um teste meu passar pelo motivo errado. Limpar resíduo é parte de entregar.

---

## Histórico recente

### T-F4-004 — CONCLUÍDA 30/11 (v0.0.242–249)
Pagamento, pendência e conciliação. Relatório: `05_entregas/T-F4-004-pagamento-pendencia-conciliacao.md`. Fase 4 foi a **4/9**.

### Fase 3 — FECHADA 25/11
Revisão do consultor (Ramon Pádua): 8/8 evidências conferidas, `check-fase-3.md` assinado, arquivada em `05_entregas/fase-3/`.

---

## Contagem da fase

| Task | Estado |
|---|---|
| T-F4-001 · próxima ação e fila | concluída 26/11 |
| T-F4-002 · lembrete, adiar, encerrar, reabrir | concluída 26/11 |
| T-F4-003 · aceite de amostra e cobrança | concluída 27/11 |
| T-F4-004 · pagamento e conciliação | concluída 30/11 |
| **T-F4-005 · handoff com pacote mínimo** | **concluída 05/12** |
| T-F4-006 · atraso, timeout, escalonamento | a iniciar |
| T-F4-007 · chave estável de destinatário | a iniciar |
| T-F4-008 · demonstração do ciclo real | a iniciar |
| T-F4-009 · revisão do consultor | a iniciar |

**Fase 4: 5 de 9 (56%).**
