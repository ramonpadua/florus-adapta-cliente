# Estado atual — Adapta Cliente

- task_id: **nenhuma ativa** (T-F4-007 concluída em 06/12/2026)
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-004-idempotencia-demonstracao.md
- etapa: **concluida**
- autorizacao_implementacao: confirmada 05/12/2026 16:28 — "Escolho A — vincular ao contato do pedido, com telefone/e-mail como rede"
- teste_humano: **APROVADO em 06/12/2026** — "Pode concluir a T-F4-007". Item 1 validado por ele ("O item 1 está certo"); itens 2 e 3 executados por ele; item 4 executado por mim, com a tela provada.
- verificacao_automatica: passou — TDD **24/24** (`scripts/tf4007-tdd.py`), com RED 3/3 provando o defeito antes da correção; QA do Skip verde em v0.0.275–278; migrations **0065–0066 conferidas no schema** (campos `destinatario_chave`/`destinatario_origem`, índice `idx_envios_idempotencia` por chave e o antigo por texto removido)
- aprendizado: capturado:06_notas/aprendizado-continuo/AP-2026-12-06-1030-chave-estavel-e-o-defeito-que-a-checagem-nao-via.md
- ultima_acao: T-F4-007 CONCLUÍDA (v0.0.275–278). Fase 4 em **7/9 (78%)**. Relatório, fase.md, STATUS e changelog atualizados.
- proxima_acao: T-F4-008 (demonstração do ciclo completo pós-envio com caso real) — aguardando autorização do champion; não abrir sozinho
- atualizado_em: 2026-12-06T10:30:00-03:00

---

## T-F4-007 — CONCLUÍDA (06/12/2026, v0.0.275–278)

**Decisão do champion:** **A — vincular ao contato do pedido, com telefone/e-mail como rede.**

### O defeito, provado antes da correção (RED 3/3)
Envio para "Joana Prova" e depois para "Joana Prova — Gerente de Compras (+55 11 98888-7766)" num
pedido de ensaio → **dois registros**. O mesmo que gerou ENV-2026-0011 e ENV-2026-0012 na Maria.

### Como ficou
- `envios.destinatario_chave` + `destinatario_origem`, calculados **no servidor**: contato do pedido
  (nome) → telefone (9 últimos dígitos) → e-mail → **outro destinatário declarado**
  (`pedido_id|outro:…`) → `txt:` quando o pedido não tem contato.
- Índice único `(documento_id, documento_versao, destinatario_chave) WHERE destinatario_chave != ''`.
  O antigo, por texto, saiu. O marcado como duplicado fica **sem chave** e não disputa a vaga.
- Tela: "Enviado para" virou o **contato do pedido** com nome, cargo, telefone e e-mail; "Outro
  destinatário" é a exceção declarada; as **duas** listas (envios e propostas) mostram só pedido vivo.

### Dois defeitos que a execução achou
1. **A checagem de idempotência nunca negava nada:** comparava a versão vinda do navegador (sempre 0)
   com a do registro; quem barrava era o índice do banco, com "Failed to create record". Agora compara
   com a versão do documento e a negativa nomeia o envio.
2. **O meu desenho bloqueava o outro destinatário do mesmo pedido** — o C4 do TDD falhou e estava
   certo: exceção declarada precisa de chave própria.

### Terceiro, achado pelo champion no teste
A lista de **propostas** mostrava 38 de 39 propostas de pedidos de ensaio — o filtro de pedido vivo
tinha sido aplicado só na lista de envios. Corrigido na v0.0.278.

### Resíduo declarado (nada apagado)
ENV-2026-0018 e ENV-2026-0010 marcados como duplicado pelo caminho oficial; pedidos `PROVA-T7-*`
arquivados; ENV-2026-0011 segue marcado com o texto original intacto.

**Relatório:** `05_entregas/T-F4-007-idempotencia-envio.md`.

---

## Histórico

- T-F4-006 concluída 05/12 (v0.0.267–274) — `05_entregas/T-F4-006-handoff-atraso-timeout-reabertura.md`.
- T-F4-005 concluída 05/12 (v0.0.250–266) — `05_entregas/T-F4-005-handoff-pacote-minimo.md`.
- T-F4-004 concluída 30/11 · T-F4-003 27/11 · T-F4-002 26/11 · T-F4-001 26/11.
- Fase 3 fechada 25/11 pelo consultor (Ramon Pádua), arquivada em `05_entregas/fase-3/`.

## Contagem da fase

| Task | Estado |
|---|---|
| T-F4-001 · próxima ação e fila | concluída 26/11 |
| T-F4-002 · lembrete, adiar, encerrar, reabrir | concluída 26/11 |
| T-F4-003 · aceite de amostra e cobrança | concluída 27/11 |
| T-F4-004 · pagamento e conciliação | concluída 30/11 |
| T-F4-005 · handoff com pacote mínimo | concluída 05/12 |
| T-F4-006 · atraso, timeout, escalonamento | concluída 05/12 |
| **T-F4-007 · chave estável de destinatário** | **concluída 06/12** |
| T-F4-008 · demonstração do ciclo real | a iniciar |
| T-F4-009 · revisão do consultor | a iniciar |

**Fase 4: 7 de 9 concluídas (78%).** A P3 herdada da Fase 3 está resolvida.

## Pendências abertas (com dono)

1. **Responsável de cada uma das 10 áreas** — o prazo já é 5 dias; sem dono o sistema não encaminha e
   mostra pendência nomeada. Dono: champion.
2. **Lote e validade da amostra ACE-2026-0037** em branco. Dono: champion.
3. Responsável do **HND-2026-0014** ainda com o texto de teste "Teste do nome da pessoa" — a coleção
   tem `updateRule: null`, então a troca é por migration ou pelo painel. Dono: champion (informar o nome).
4. **Caso real da demonstração da T-F4-008** — qual caso e quem do time acompanha. Dono: champion.
