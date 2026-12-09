# T-F5-05 — Indicadores de tempo com fonte e cobertura

**Task:** T-F5-05 — Mostrar indicadores com fonte e cobertura (SPEC-5-001)
**Champion:** Fábio · **Concluída:** 09/12/2026 · **Versão:** v0.0.308–315
**Aceite:** *"Os 4 passos da T-F5-05 deram certo. Pode concluir."* — 09/12/2026 09:08
**Fase 5:** 5/10 (50%)

---

## 1. As decisões do champion, e como a régua mudou no meio

Ele respondeu três vezes, e cada resposta refinou a anterior:

1. **08/12 16:02** — "Tempo de proposta: da proposta criada até o envio."
2. **08/12 16:04** — *"eu queria mudar o tempo de resposta… deve contar de quando o cliente foi atendido pelo vendedor."*
3. **08/12 16:05** — *"Precisamos medir 2 tempos: tempo em que o cliente foi atendido até quando o cliente preparou a proposta. Outro tempo é quando o vendedor cria a proposta e envia para o cliente."*

Resultado: **dois tempos**. A primeira resposta continua valendo para o **tempo 2**.

4. **09/12** — sobre o início do tempo 1: *"Atendimento: usar o registro do pedido como referência e declarar na tela."*
   Consequência aceita: **não se cria campo de atendimento**, e o tempo 1 é nomeado **"do registro do pedido até a proposta criada"**. Chamá-lo de "tempo de atendimento" daria ao número um nome que ele não tem.

---

## 2. O que existe hoje no sistema (conferido, não presumido)

| Campo | O que é de verdade | Serve como início do tempo 1? |
|---|---|---|
| `pedidos.created` | quando o pedido foi **registrado** | **é o que usamos**, por decisão dele |
| `pedidos.data_pronto` | **data planejada de produção** (28 pedidos, valores futuros — Florus em 12/12/2026) | não — o nome engana |
| `pedidos.data_sla` | **vazio em 100%** dos pedidos (0 de 181) | não — não há dado |
| atendimento | **não existe** no sistema | não existe |

O pedido real da Maria: registrado em **29/09/2026 11:31** (BRT), proposta criada em **24/11/2026 10:46** → **56 dias**.

---

## 3. Os números publicados

### Tempo 2 — proposta criada → envio

| | |
|---|---|
| Caso | pedido `20260929-0003`, proposta `2026-0077`, envio `ENV-2026-0012` |
| Intervalo | 24/11/2026 10:46 → 25/11/2026 16:51 (BRT) |
| Horas corridas | 30,09 h |
| **Horas úteis** | **15,09 h** |
| Meta (D2, 02/10/2026) | 24 h úteis ±20% → teto 28,8 h |
| Situação | **dentro da meta** (n = 1) |

**O `ENV-2026-0011` não entra:** está marcado na `observacoes` como *"[DUPLICADO — registrado por engano]"*, com `destinatario_chave` vazio. Contar os dois duplicaria o fato.

### Tempo 1 — registro do pedido → proposta

| | |
|---|---|
| Caso | mesmo pedido, proposta `2026-0077` |
| Intervalo | 29/09/2026 11:31 → 24/11/2026 10:46 (BRT) |
| **Dias corridos** | **56** |
| Horas úteis | 359,24 |

### A lacuna — conversão

**Não calculável.** Nenhum pedido **real** está encerrado: os fechamentos com estado `encerrado` que existem são de demonstração (`CICLO-F5-04-C`, `T504-A753835`). A tela publica "não calculável" com o motivo; **nunca 0%** — zero é um valor medido, e aqui não há valor nenhum.

---

## 4. O erro que eu declarei antes de implementar

O número que eu havia apresentado na análise era **13,5 h úteis**. O correto é **15,09**.

**Causa:** comparei os timestamps em UTC e tratei a hora UTC como se fosse a hora de Brasília — 3 horas de deslocamento. Reproduzir o erro devolve **13,23**, o que confirma a origem.

**O que não mudou:** a conclusão. 15,09 h úteis segue dentro da meta de 24 h (±20%).

**Como foi conferido por três caminhos independentes:** a função do sistema (dia a dia), uma réplica em Node, e uma contagem em Python (dia a dia, escrita de outra forma). Os três dão 15,09.

---

## 5. O defeito grave que a task revelou: a base do Relatório de Baseline

O relatório nasceu na Fase 1 e contava todo pedido sem `substituido_por` — **145 pedidos**. Com as demonstrações das fases 4 e 5, esse número passou a ser ficção: **133 arquivados** e **109 de ensaio**. Só **2** são reais.

**Causa:** o filtro tinha **uma** condição e precisava de **três** — não arquivado, não substituído, não de prefixo de ensaio (`CICLO`, `PROVA`, `TESTE`, `T50`, `CP-F`, `DEMO`, `LIMPEZA`).

**Corrigido**, e a tela agora **declara a base**: `2 pedido(s) real(is) de 186 lidos`, com parcelas **exclusivas** que somam o total — 2 reais + 60 arquivados + 104 arquivados de demonstração + 14 substituídos + 6 de demonstração ativos = **186**.

`VERSAO_RELATORIO` foi de `v1.1` para `v1.2`.

---

## 6. Prova

| Bateria | Resultado | O que cobre |
|---|---|---|
| `scripts/tf5005-tdd.py` | **22/22** | base limpa (2 de 181), regra de horas úteis, tempo 2 = 15,09, tempo 1 = 56 dias, lacuna verdadeira, envio duplicado fora |
| `scripts/tf5005-prova-tela.py` | **22/22** | menu, base declarada, os dois números, o nome correto do tempo 1, a lacuna, contraste dos botões, **zero erro de runtime** |
| Regressão T-F5-04 | **37/37** | fechamento, aceite, encerrar, reabrir |
| Regressão T-F5-03 | **23/23** | desconto e pendências |
| Regressão T-F5-02 | **27/27** | prontidão com dados reais e prova negativa de permissão |

Revalidado **do zero** em 09/12/2026, antes da conclusão, na versão v0.0.315.

**A régua do TDD é independente da função do sistema:** o teste conta as horas úteis dia a dia em Python, escrito de forma diferente, para que as duas implementações se confiram. Na primeira versão o teste contava minuto a minuto e errava 0,04 h por arredondar as pontas — corrigi a régua do teste, não o valor.

---

## 7. Defeitos meus, e o que cada um ensinou

| # | Defeito | Como apareceu | Correção |
|---|---|---|---|
| 1 | Filtro **declarado no comentário e não aplicado** (faltava `substituido_por`) | a tela mostrou 16 reais em vez de 2 | três condições aplicadas; mesma lição da T-F5-03 |
| 2 | Apaguei a variável `amostras` na reescrita do Baseline e **o build passou** | tela em branco, `amostras is not defined` no console | critério **"nenhum erro de runtime"** entrou na bateria |
| 3 | Datas do tempo 1 como **"—"** e pedido Florus **duplicado** | visto na captura, não no teste | datas exibidas; uma linha por pedido (proposta viva mais recente) |
| 4 | Cobertura **não fechava** (2 + 160 + 14 + 10 ≠ 181) | conferência da soma na própria tela | parcelas exclusivas, soma conferida |
| 5 | **4 pedidos de ensaio meus** (`T504-*`) ficaram vivos e inflavam a contagem | comparação entre a tela e o banco | arquivados (nunca apagados) e declarados |

---

## 8. Limites declarados

- A tela **não grava nada** — só leitura.
- **Não é integração** com CRM nem leitura de caixa de e-mail.
- **Feriado não é descontado** do cálculo de horas úteis: o sistema não tem calendário de feriados, e a tela declara isso em vez de apresentar o número como exato.
- O **tempo 1 depende de o pedido ser registrado**. Se o vendedor registra dias depois de falar com o cliente, o número sai menor que a realidade — e isso está dito na tela.
- A meta de 24 h úteis é **linha de comparação**, nunca substitui o medido.
- Nenhuma migration e nenhuma coleção nova.

---

## 9. Telas

| Arquivo | O que mostra |
|---|---|
| `artifacts/tf5005-como-1-menu.png` | o item **Indicadores** no menu, destacado |
| `artifacts/tf5005-como-2-tempo2.png` | base declarada + tempo 2 com 15,09 h |
| `artifacts/tf5005-como-3-tempo1.png` | tempo 1 nomeado como registro do pedido, com as duas datas |
| `artifacts/tf5005-como-4-lacunas.png` | a lacuna como "não calculável" com motivo |