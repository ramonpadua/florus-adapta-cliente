# Estado atual — Adapta Cliente

- task_id: **T-F4-008** — demonstrar o ciclo completo pós-envio com caso real (SPEC-4-004, onda 8) — **CONCLUÍDA**
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-004-idempotencia-demonstracao.md
- etapa: **concluida**
- autorizacao_implementacao: confirmada 06/12/2026 10:57 — "Escolho o caso de demonstração — criar o ciclo num pedido novo, sem mexer no da Maria". T-F4-007: confirmada 05/12/2026 16:28 — "Escolho A — vincular ao contato do pedido, com telefone/e-mail como rede"
- teste_humano: **aprovado 06/12/2026 11:20** — "Tudo conforme você descreveu. Qual o próximo passo?", depois do roteiro de leitura em 4 passos (Fila, Encaminhamentos, Envios, Trilha). Antes disso ele pediu o detalhamento ("Não entendi como devo fazer o teste... por favor, detalhe"): o primeiro roteiro não localizava o cartão dentro da lista que rola — defeito do roteiro, corrigido.
- aceite: **"Pode concluir a T-F4-008"** — 06/12/2026 11:23.
- verificacao_automatica: passou — revalidação **26/26** em 06/12 11:23 (`scripts/tf4008-demonstracao.py`) num pedido novo, que foi **arquivado** em seguida; QA do Skip verde na v0.0.279; export da trilha medido contra a fonte (44 eventos da Maria, 9 do ciclo); prova em tela `artifacts/tf4008-c-helena.png`, `tf4008-d-encaminhamentos.png`, `tf4008-e-envios.png`, `tf4008-f-trilha.png`; CSV em `05_entregas/T-F4-008-trilha-ciclo.csv`
- aprendizado: capturado:06_notas/aprendizado-continuo/AP-2026-12-06-1123-export-com-filtro-e-roteiro-sem-rotulo.md
- ultima_acao: T-F4-008 CONCLUÍDA (v0.0.279). Fase 4 em 8/9 (89%). Nada apagado: ensaios e o pedido da revalidação arquivados.
- proxima_acao: **aguardar autorização do champion** para abrir a T-F4-009 (revisão do consultor Ramon Pádua) — não abrir sozinho. Pendências com dono seguem abertas (responsável das 10 áreas, lote/validade da amostra real, nome de teste no HND-2026-0014).
- atualizado_em: 2026-12-06T11:30:00-03:00

## T-F4-008 — CONCLUÍDA (06/12/2026, v0.0.279)

**Caso escolhido pelo champion:** *"Escolho o caso de demonstração — criar o ciclo num pedido novo, sem mexer no da Maria"*.

### O ciclo demonstrado (pedido `CICLO-F4-008-1796565740`)

| Etapa | Registro |
|---|---|
| Proposta montada | **2026-0092 v1** |
| Envio registrado | **ENV-2026-0035** — contato do pedido (Helena Demonstração) |
| Próxima ação | **FU-2026-0021**, prazo **09/12/2026** |
| Aceite da amostra | **ACE-2026-0131**, aprovada na rodada 1 |
| Cobrança | **COB-2026-0087**, R$ 300, nascida `observada` |
| Pagamento | PIX, estado **confirmada**, `envio_liberado=True` |
| Encaminhamento | **HND-2026-0032**, Regulatório / Qualidade, **aceito** |
| Trilha | **9 eventos**, CSV em `05_entregas/T-F4-008-trilha-ciclo.csv` |

### Dois defeitos reais corrigidos (`/exportar-trilha`)
1. A rota **ignorava o parâmetro de pedido**: devolvia **81** eventos quando o pedido da Maria tem **44**.
2. O **recorte de período era fixo em 30 dias**: export sem parâmetro devolvia **0** eventos.

Agora aceita `pedido`, `dias` e `todas=1`; a contagem é conferida **contra a fonte**, não pelo status.

### Teste humano
Roteiro de leitura em 4 passos (Fila → Encaminhamentos → Envios → Trilha). O primeiro roteiro não
localizava o cartão dentro da lista que rola; ele pediu detalhamento e a correção foi refazer com o
rótulo exato e o recorte da tela. Confirmou os quatro: *"Tudo conforme você descreveu"*.

### Resíduo declarado (nada apagado)
- Ensaios `DEMO-F4-008-*` e o pedido da revalidação (11:23) **arquivados**.
- Eventos de `registrar_envio` com `pedido_id_ref` vazio (**53**; **37** recuperáveis pela chave em
  `depois`) seguem **não corrigidos de propósito** — palpite em trilha é pior que lacuna visível.

**Relatório:** `05_entregas/T-F4-008-demonstracao-ciclo.md`.

---

## Histórico

- T-F4-007 concluída 06/12 (v0.0.275–278) — `05_entregas/T-F4-007-idempotencia-envio.md`.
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
| T-F4-007 · chave estável de destinatário | concluída 06/12 |
| **T-F4-008 · demonstração do ciclo real** | **concluída 06/12** |
| T-F4-009 · revisão do consultor | a iniciar |

**Fase 4: 8 de 9 concluídas (89%).** Resta a T-F4-009, a revisão do consultor (Ramon Pádua), que não passa por conversa com o cliente.

## Pendências abertas (com dono)

1. **Responsável de cada uma das 10 áreas** — o prazo já é 5 dias; sem dono o sistema não encaminha e
   mostra pendência nomeada. Dono: champion.
2. **Lote e validade da amostra ACE-2026-0037** em branco. Dono: champion.
3. Responsável do **HND-2026-0014** ainda com o texto de teste "Teste do nome da pessoa" — a coleção
   tem `updateRule: null`, então a troca é por migration ou pelo painel. Dono: champion (informar o nome).
4. ~~Caso real da demonstração da T-F4-008~~ — **resolvido em 06/12**: caso de demonstração em pedido novo, escolha do champion.
