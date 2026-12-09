# T-F5-08 — Revalidar proposta e encaminhamentos

**Task:** T-F5-08 — Revalidar proposta e encaminhamentos (SPEC-5-003)
**Champion:** Fábio · **Versão:** v0.0.318–320 · **Data:** 09/12/2026
**Autorização:** *"Pode implementar"* — 09/12/2026 11:00
**Fase 5:** em 6/10 até o aceite desta task

---

## 1. O que a task existe para resolver

A Fase 3 e a Fase 4 foram entregues e aceitas, mas cada prova foi feita **por task**. O consultor registrou três ressalvas no fechamento da F4:

- a demonstração da T-F4-008 **não percorreu atraso/reabertura no mesmo ciclo**;
- **não teve os donos reais das áreas**;
- a Trilha tem **eventos de envio sem vínculo inequívoco** — *"não somar conjuntos sem comprovar nem reconstruir por hipótese"*.

A T-F5-08 é a tarefa que comprova ou derruba isso, com evidência, num percurso só.

## 2. Achados da análise — três defeitos reais e um resíduo

### A) A Trilha registrava envio que não houve

`registro_envios.js` gravava o evento de **sucesso** **antes** de `e.next()`. Se a trava do guardião, o índice de idempotência ou qualquer validação barrasse o create depois, o registro em `envios` não existia **e o evento de sucesso ficava**.

Medido: **53 eventos** de sucesso contra **41 envios** gravados. O caso mais claro: o documento `2026-0094` tinha **dois eventos de sucesso** (12:33:19 e 12:33:24) e **um único envio**.

### B) Quatro folders com envio "registrado" que nunca existiu

`FOLD-2026-0012`, `-0014`, `-0015` e `-0016`: **um evento de sucesso cada** e **zero** envio. A trava de qualidade bloqueou o envio **depois** que a Trilha já tinha comemorado. Prova de que a trava **funciona**; e de que a Trilha **mentia**.

### C) A Fila mostrava pedido que o champion arquivou

`fila_oportunidades.js` filtrava cenário de ensaio por prefixo, mas **não reconhecia `CICLO`** e **não conferia `arquivado`**. Resultado: **8 oportunidades abertas, 6 de pedidos arquivados** — resíduo de TDD na tela dele.

### D) Encaminhamentos e o menu: dois defeitos encontrados durante a prova

- a tela **Encaminhamentos** usava `/handoff-atrasos`, que filtrava `PROVA`/`DEMO` mas **não `CICLO`** → **9 registros de ensaio** com botões Escalar/Reabrir na tela do champion;
- o **menu somava** `escalar` + `atrasados`, que **se sobrepõem** (todo encaminhamento devido para escalar também está atrasado) → menu dizia **2**, a tela mostrava **1**.

## 3. O que foi corrigido

| # | Arquivo | Correção |
|---|---|---|
| A | `pocketbase/hooks/registro_envios.js` | o evento de sucesso passa a ser gravado **depois** de `e.next()`, lendo os dados do **registro** (`r`), não das variáveis da requisição |
| B | — | consequência de A; corrigido junto, sem tocar em outro arquivo |
| C | `pocketbase/hooks/fila_oportunidades.js` | `CICLO` e `T50` entram na lista de prefixos de demonstração; **pedido arquivado sai da fila** |
| D1 | `pocketbase/hooks/handoff_atraso.js` | `CICLO`/`T50` no filtro de demonstração; **pedido arquivado** não aparece |
| D1 | `pocketbase/hooks/handoff_decisao.js` | mesma regra em `/handoff-minhas` (a área também não vê demonstração) |
| D2 | `pocketbase/hooks/handoff_atraso.js` + `src/components/Layout.tsx` | novo campo `para_atencao` = **união** de atrasado + para escalar; o menu lê ele, não a soma |

**Regra durável que sai desta task:** *a mesma regra de "isto é demonstração" vale para todas as superfícies que mostram o mesmo objeto* — senão o resíduo só muda de lugar.

## 4. Matriz de prova (SPEC-5-003)

| Item da SPEC | Resultado | Evidência |
|---|---|---|
| F3 proposta: montagem, revisão, envio como registro humano | **PASS** | F3.1–F3.15 |
| F3 negativas: rascunho, duplicidade, documento substituído | **PASS** | F3.6, F3.13, F3.18, F3.19 |
| F3 outro destinatário declarado é permitido (T-F4-007) | **PASS** | F3.15 |
| F4 próxima ação nasce do envio | **PASS** | F4.1–F4.3 |
| F4 amostra → cobrança observada → pagamento libera o envio | **PASS** | F4.6–F4.12 |
| F4 áreas: encaminhar, recusar com motivo, aceitar, concluir | **PASS** | F4.15–F4.20, F4.32–F4.34 |
| **F4 atraso → escalonamento → timeout → reabertura no MESMO ciclo** | **PASS** | F4.21–F4.31 — é o que a T-F4-008 não percorreu |
| F4 acesso: outra área 403, papel sem posse negado | **PASS** | F4.35–F4.39 |
| Trilha: evento de sucesso == envio gravado | **PASS** | tf5008-tdd 11, 12, 16, 17, 18 |
| Fila: sem arquivado, sem `CICLO`, menu == lista | **PASS** | tf5008-fila-tdd 1–8 |
| **Donos reais das 9 áreas** | **NÃO TESTADO** | pendência do champion; provado só com usuário de ensaio |

Nenhuma linha fica como "ok geral": cada uma tem seu resultado e sua evidência.

## 5. Prova

| Bateria | Resultado |
|---|---|
| `scripts/tf5008-tdd.py` (Trilha honesta, RED→GREEN) | **20/20** |
| `scripts/tf5008-fila-tdd.py` (Fila limpa) | **8/8** |
| `scripts/tf5008-f3f4.py` (matriz F3/F4 completa) | **60/60** |
| `scripts/tf5008-prova-tela.py` (tela real) | **22/22** |
| Regressão T-F4-006 | **44/44** |
| Regressão T-F5-04 | **37/37** |
| Regressão T-F5-03 | **23/23** |
| Regressão T-F5-05 (TDD + tela) | **22/22** + **22/22** |
| Regressão T-F5-06 (TDD + trava + tela) | **22/22** + **21/21** + **19/19** |
| Regressão T-F5-02 (tela) | **27/27** |
| QA do Skip | verde em v0.0.318, 319 e 320 |

**RED antes da correção:** o teste `tf5008-tdd --red` provou o defeito — a negativa do guardião criava **1 evento de sucesso e 0 envios**. Depois da correção, o mesmo teste dá **0 eventos e 0 envios**, e no envio bom **1 evento e 1 envio**.

## 6. Defeitos do meu próprio teste (corrigidos, e o que ensinaram)

1. **`verified` no create de usuário** → 400. O campo é de sistema e não se define no create. Lição: campo de sistema não se escreve.
2. **Critério da Fila** acusou `20261124-9001` — que está **arquivado**, logo sai da fila por motivo. O código estava certo, o critério estava incompleto. Lição: o teste tem de conhecer **todos** os motivos de exclusão antes de acusar.
3. **F4 quebrou porque o F3 substituiu a proposta** — a amostra exige proposta `revisada`/`enviada` e a v1 virou `substituida`. É o processo real: o vendedor manda a **versão vigente**. Reordenado.
4. **Contraste acusou falsamente** um botão: medido no estado *hover* com fundo `rgba(...)`, e comparado com "transparente" dava razão falsa. Corrigido compondo a cor real do fundo e movendo o mouse para fora. **O selo do contador foi medido: 8,97:1.**
5. **Critério de tela procurava o número do pedido** — a Fila mostra a **cliente**, não o número. Corrigido para "Maria Erotides".

## 7. Limites declarados

- **Donos reais das áreas: NÃO TESTADO.** O sistema foi provado com usuário de área de ensaio; que o dono real aceite o pacote depende do champion indicar os responsáveis das 9 áreas.
- **Feriado não é descontado** no cálculo de horas úteis (limite já declarado na T-F5-05).
- Nada foi enviado a cliente nenhum; nenhum pagamento real.
- **Donos reais, lote/validade da ACE-2026-0037 e conteúdo dos 5 blocos do folder** continuam pendentes com o champion.
- **Diferença histórica da Trilha (13) não foi reescrita.** As 53 linhas antigas ficam — reescrever trilha por hipótese é pior que a lacuna. A correção impede diferença **nova**.

## 8. Resíduos declarados (nada apagado)

| Resíduo | Motivo |
|---|---|
| 4 usuários `ENSAIO T508 (Área Técnica)` | `DELETE` de usuário exige **superusuário** (403); o Fábio remove no painel |
| Pedidos `CICLO-T508-*` (9 criados) | arquivados **por ID** |
| Propostas de ensaio | marcadas `substituida` / `ENSAIO-T-F5-08`; retenção de envio impede apagar |
| 4 folders `FOLD-2026-0012…0016` | já estavam marcados `substituido_por='ENSAIO-T-F5-06'`; ficam como registro do defeito B |
| Envios de ensaio | retenção impede apagar; declarados |

## 9. Arquivos

- `scripts/tf5008-tdd.py` · `scripts/tf5008-fila-tdd.py` · `scripts/tf5008-f3f4.py` · `scripts/tf5008-prova-tela.py`
- Imagens: `artifacts/tf5008-como-1-menu.png`, `-2-fila.png`, `-3-encaminhamentos.png`, `-4-trilha.png`
