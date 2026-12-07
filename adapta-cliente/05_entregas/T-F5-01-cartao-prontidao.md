# T-F5-01 — Mostrar o que falta para fechar uma oportunidade

**SPEC:** 5-001 (cartão de prontidão de fechamento) · **Task:** T-F5-01 · **Fase:** 5
**Implementação autorizada:** 07/12/2026 13:55 — *"Autorizo implementar a T-F5-01 com os dois exemplos fictícios — pode seguir"*
**Versão:** 0.0.280 → **0.0.281** · **build:** `51c8ef6` · **QA do Skip:** verde
**Estado:** implementação pronta, **teste humano pendente**

## O que a tela é

Uma tela nova no menu do topo — **Prontidão para fechar** — que mostra, de uma vez, o que já está
comprovado e o que falta para uma oportunidade poder ser fechada, nos cinco grupos da SPEC:
proposta e envio, aceite final, amostra e dinheiro, recebimento pelas áreas pertinentes e
pendências com dono.

**É só leitura.** O componente não importa o cliente do banco: não existe chamada de leitura nem de
escrita nele, e a prova em tela confirmou **zero requisições de gravação**. Nenhuma coleção, rota,
hook ou migration foi criada nesta task.

## Os dois cenários (ambos fictícios, rotulados na tela)

| | Cenário A — pedido novo | Cenário B — pagamento divergente |
|---|---|---|
| Proposta e envio | 2026-9001 v1, enviada e recebida | 2026-9002 v2, enviada e recebida |
| Aceite final | **não confirmado** (cliente não respondeu ao teste) | confirmado em 05/12 |
| Amostra e dinheiro | aprovada, R$ 300 cobrado e pago | **cobrado R$ 300, recebido R$ 250 — divergência** |
| Áreas | Vendas aceitou; **Regulatório sem responsável** | Financeiro e Produção aceitaram |
| Pendências | **2** — aceite final; responsável do Regulatório | **1** — divergência de R$ 50, dono Financeiro, prazo 12/12 |
| Prontidão | **a confirmar** | **a confirmar — não conciliado** |

Regras respeitadas: o que não tem comprovação aparece como "não confirmado" e nunca como regular;
não há semáforo de aprovação — a prontidão só pode ser afirmada depois que a política de fechamento
existir (T-F5-04), e por isso a tela **informa**, não prescreve; a divergência do cenário B aparece
como pendência com dono, **sem dizer que está conciliada**.

## Prova automática — 17/17 (`scripts/tf5001-prova-tela.py`)

| # | Critério | Resultado |
|---|---|---|
| 1 | Tela abre e o título aparece | PASS |
| 2 | Aviso de que os exemplos são fictícios | PASS |
| 3 | A: aceite aparece como "Não confirmado" | PASS |
| 4 | A: Regulatório aparece "Responsável: não informado" | PASS |
| 5 | A: o que está comprovado continua comprovado (PIX) | PASS |
| 6 | A: duas pendências, com dono em cada uma | PASS |
| 7 | A: prontidão "a confirmar" | PASS |
| 8 | A: a tela **não** diz "apto" | PASS |
| 9 | A: contagem fala dos cinco grupos | PASS |
| 10 | A: conta os grupos com pendência | PASS |
| 11 | B: a diferença de R$ 50 aparece | PASS |
| 12 | B: "Não conciliado" visível | PASS |
| 13 | B: pendência nomeada, com dono | PASS |
| 14 | B: prontidão "a confirmar — não conciliado" | PASS |
| 15 | B: a tela **não** diz "está conciliado" | PASS |
| 16 | Trocar A→B→A devolve a tela idêntica (nada alterado) | PASS |
| 17 | Zero requisição de gravação (só o canal de tempo real) | PASS |

Prova visual: `artifacts/tf5001-1-menu-e-cenario-a.png`, `tf5001-2-cenario-b.png`,
`tf5001-3-voltou-para-a.png` e os recortes `p1-menu`, `p2a-aceite`, `p2b-areas`, `p3-pendencias`,
`p3b-prontidao`, `p4-dinheiro`, `p4b-prontidao`.

## Defeito meu, corrigido antes de entregar

A primeira versão dizia **"2 de 4 grupos comprovados"**. A SPEC lista **cinco** grupos e a tela
mostra quatro blocos mais o bloco de pendências — a contagem excluía um deles sem dizer. Corrigido
para falar dos cinco na v0.0.281.

## Limites declarados

- **Protótipo não é integração.** Nada aqui lê dado do sistema; a ligação é a **T-F5-02**, com a
  versão vigente identificada e a permissão provada no servidor.
- **Visualização não prova RLS.** A prova negativa de papel sem permissão fica registrada como
  pendente até a T-F5-02, e não como aprovada.
- O cartão **não** decide aprovação, não fecha, não envia e não corrige valor.

## Próximo passo

Teste do champion pelos 4 passos de leitura (sem digitar). Com o aceite dele, concluir a T-F5-01;
sem o aceite, a task continua aberta e a próxima ação é correção.
