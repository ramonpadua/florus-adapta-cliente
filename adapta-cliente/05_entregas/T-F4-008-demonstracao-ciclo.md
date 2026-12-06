# T-F4-008 — Demonstração do ciclo completo pós-envio (caso de demonstração)

**Task:** T-F4-008 (SPEC-4-004, onda 8) · **Fase:** 4 · **Champion:** Fábio
**Autorização:** 06/12/2026 — *"Escolho o caso de demonstração — criar o ciclo num pedido novo, sem mexer no da Maria"*
**Versões:** v0.0.279 · **Concluída:** 06/12/2026 · **Aceite:** *"Pode concluir a T-F4-008"* · **Pedido da demonstração:** `CICLO-F4-008-1796565740`

---

## 1. Por que um pedido novo

O ciclo da Fase 4 tem 7 etapas, e o caso da Maria não as tinha completas: a proposta estava
**revisada** (não enviada), a "amostra aprovada" era sobra de ensaio **sem número de aceite**, não
havia **cobrança** ligada ao pedido e o único encaminhamento vivo era o do próprio champion, sem
responsável. Completar o ciclo ali significaria **registrar coisas no dado real dele** — e ele
escolheu o contrário, com razão: a demonstração prova o processo sem mexer na operação.

## 2. Dois defeitos reais corrigidos antes da demonstração

Encontrados na análise da task, ambos no caminho do principal entregável (o CSV da trilha):

| # | Defeito | Efeito | Correção |
|---|---|---|---|
| 1 | `/exportar-trilha` **ignorava o parâmetro `pedido`** | Pedia a trilha da Maria e vinha a trilha inteira: **81 eventos** no lugar dos **44** dela | Filtro `pedido_id_ref` aplicado no servidor; a trilha da Maria agora devolve exatamente **44** |
| 2 | O recorte de período era fixo em **30 dias** quando nenhuma superfície era pedida | O export sem parâmetros devolvia **0 eventos** num caso com mais de um mês de história | Sem superfície, o recorte é a trilha do pedido (ou do período pedido), sem a lista fechada de ações |

## 3. O ciclo percorrido — 26/26 provas

Todas as etapas pelos **caminhos reais** (mesmas rotas e coleções que a tela usa):

| Etapa | Prova | Resultado |
|---|---|---|
| **1. Pedido e proposta** | `DEMO` → `CICLO-F4-008-1796565740`, proposta **2026-0092** montada pelo motor e revisada | **PASSOU** |
| **2. Envio** | **ENV-2026-0035** registrado; a chave do destinatário é o contato do pedido (`CICLO-F4-008-1796565740\|helena demonstracao`) | **PASSOU** |
| **3. Próxima ação** | **FU-2026-0021** nasceu no mesmo ato, com prazo **09/12/2026** (SLA 3 dias) | **PASSOU** |
| **4. Lembrete na Fila** | A oportunidade aparece na Fila, com idade 0 dia, prazo e SLA configurado | **PASSOU** |
| **5. Aceite de amostra** | **ACE-2026-0131** aprovada | **PASSOU** |
| **6. Cobrança observada** | Nasce do aceite: **R$ 300,00**, estado `observada`, valor **por kit** | **PASSOU** |
| **7. Pagamento** | PIX confirmado → estado `confirmada` e **envio da amostra liberado** | **PASSOU** |
| **8. Encaminhamento** | Pedido enviado ao **Regulatório / Qualidade**, com responsável e prazo | **PASSOU** |
| **9. Aceite da área** | A área aceitou: estado `aceito`, prazo assumido | **PASSOU** |
| **10. Trilha do ciclo** | CSV com **9 eventos**, 9 ações distintas, cabeçalho **sanitizado** (sem nome de pessoa) e **só deste pedido** | **PASSOU** |

**RED antes da correção:** o export da trilha por pedido foi medido quebrado (81 × 44) antes de
qualquer mudança. **GREEN:** 26/26 e QA do Skip verde na v0.0.279.

### A trilha do ciclo, como ela sai

```
criar · montar_proposta · revisar_proposta · registrar_envio · criar_followup
registrar_aceite_amostra · confirmar_pagamento_amostra · enviar_handoff · aceitar_handoff
```

Arquivo: `05_entregas/T-F4-008-trilha-ciclo.csv` · 9 linhas · sem `ator_nome`.

## 4. Três falhas do MEU teste, tratadas como teste e não como defeito

1. **A Fila não mostrava o caso.** O teste usou o prefixo `DEMO-`, e a Fila **esconde** de
   propósito pedido com prefixo `PROVA`/`DEMO`/`TESTE` (regra da T-F4-001: a tela do champion nunca
   mostra ensaio). Estava **certo o sistema** — o pedido foi renomeado para `CICLO-`, porque este é
   o caso que ele vai ler na tela.
2. **Pagamento recusado por campo errado.** A rota espera `valor`, `forma` e `data_pagamento`; eu
   mandava `valor_pago` e `pagamento_em`. Corrigido no teste.
3. **Encaminhamento "nada foi encaminhado".** `pacotes`, `prazos` e `responsaveis` são **objetos por
   código de área**, não listas. Corrigido no teste.

## 5. O que fica no sistema

- O pedido **`CICLO-F4-008-1796565740`** fica **vivo** para o champion ler na tela: Fila, Envios,
  Encaminhamentos e Trilha.
- O ensaio anterior (`DEMO-F4-008-1796565692`) foi **arquivado** — nada apagado.

## 6. Roteiro de leitura para o champion (zero digitação)

1. **Fila** — aparece a oportunidade do ciclo, com "Confirmar com o cliente o recebimento…",
   3 dias de SLA e prazo 09/12/2026.
2. **Envios** — o ENV-2026-0035, "Para: Helena Demonstração".
3. **Encaminhamentos** — o Regulatório com o estado **aceito**.
4. **Trilha** — exportar a trilha do pedido `CICLO-F4-008-1796565740` e conferir as 9 etapas.

## 7. Revalidação no fechamento (06/12/2026 11:23)

A demonstração foi **refeita do zero** antes de carimbar o aceite, num pedido novo, e o QA do Skip
seguiu verde: **26/26** outra vez. O pedido dessa revalidação foi **arquivado** em seguida (nada
apagado), para a lista que o champion abre continuar só com o caso dele ao lado dos dois pedidos
reais. Também foram conferidas, por API, as entidades do caso original — **FU-2026-0021**,
**HND-2026-0032 `aceito`**, **COB-2026-0087 `confirmada`** — e as quatro telas do roteiro foram
abertas logado antes de entregar o roteiro.

## 8. Limites declarados

- **Nada foi enviado a cliente real.** O sistema registra o envio; quem envia é o vendedor, no
  WhatsApp dele (decisão da Fase 3, mantida).
- A **área** do encaminhamento aceitou como o próprio gestor, porque as 10 áreas ainda **não têm
  responsável definido** — pendência aberta com o champion desde a T-F4-005.
- O ciclo **não inclui** a reabertura nem o atraso/escalonamento (T-F4-006): essas foram provadas na
  própria task delas e dependem de tempo passar.
