# T-F4-006 — Atraso, timeout, escalonamento e reabertura de handoff

**Task:** T-F4-006 (SPEC-4-003, onda 6) · **Fase 4**
**Champion:** Fábio · **Implementada em:** 05/12/2026 · **Versões:** v0.0.267–274
**Estado documental:** concluída em 05/12/2026; `fase.md` e `changelog.md` registram aceite “Funcionou” após roteiro de atraso, escalada e histórico. Este relatório foi escrito antes do aceite; não prova que Fábio testou todas as transições.

---

## As respostas do champion (formulário de 05/12/2026)

| Pergunta | Resposta | Onde ficou |
|---|---|---|
| Para quem o encaminhamento atrasado escala? | **Gestor + dono da área** | `config_handoff.escalar_para = gestor_dono` |
| Depois de quantos dias do prazo escala? | **1** | `config_handoff.escalar_apos_dias = 1` |
| Depois de quantos dias sem resposta expira? | **3** | `config_handoff.expirar_apos_dias = 3` |
| Prazo por área: igual agora? | **Sim, um único por enquanto** | `areas_handoff.prazo_padrao_dias = 5` nas 10 |
| Quem pode reabrir? | **Gestor/admin e o dono da área** | `config_handoff.quem_reabre = gestor_area` |

Nenhum desses números ficou cravado no código: todos são parâmetro com **troca auditada**
(motivo ≥10, de→para na Trilha), como ficou o SLA do follow-up. Mudar o parâmetro **não
reescreve** o prazo de um encaminhamento já combinado — o `prazo_em` de cada um é congelado.

---

## O que ficou no sistema

### Atraso
Calculado **no servidor** em `/handoff-atrasos` e dentro de `/handoff-pedido`. A tela não
recalcula nada — dois lugares calculando dariam dois números. Cada encaminhamento mostra dias de
atraso, a data do prazo e a data em que expira.

### Escalonamento
Quando o prazo passa **e** já se passou 1 dia dele, o encaminhamento entra em "precisa escalar".
O gestor (ou o dono da área) registra a escalada com motivo; o destino é **gestor comercial e
dono da área**, com o nome do responsável; fica na Trilha. Escalar duas vezes é negado.

### Timeout
Sem resposta até 3 dias depois do prazo, o encaminhamento passa a `expirado` com carimbo de
data e evento na Trilha. **Não há job em segundo plano**: a expiração é aplicada quando alguém
abre a tela ou age — e isso está escrito no código, não escondido. Expirado **libera a vaga** da
área, então um novo encaminhamento pode ser enviado.

### Reabertura
Recusado, concluído ou expirado volta para `enviado` com motivo ≥10, registrando quem e quando.
O histórico anterior inteiro continua na Trilha. Reabrir é barrado quando já está em andamento ou
quando a área já tem outro encaminhamento ativo.

### Prova negativa (área × área)
Quem não é da área recebe **403** ao tentar escalar ou reabrir, e a tentativa vai para a Trilha
como `resultado='negado'`. Pela API, o vendedor não altera o estado do encaminhamento (RLS
fecha). O histórico mostra as tentativas barradas separadas dos eventos que valeram.

### Ajuste do prazo combinado
`POST /handoff/ajustar-prazo` — **gestor/admin**, motivo ≥10, de→para na Trilha.
**Por que entrou:** o prazo nasce no envio (hoje + dias). Um encaminhamento cujo prazo já foi
combinado com a área, ou que já venceu, não tinha como ser registrado — e o atraso nunca chegaria
a quem cobra.

### Telas
- **Encaminhamentos** (menu, com contador): lista com atraso, escalada, expiração, filtro "só os
  atrasados", alteração do prazo padrão, botões Escalar / Reabrir / Histórico.
- **Dentro do pedido**, no bloco "Encaminhamento para as áreas": o atraso aparece no cartão da
  área, com Escalar e Reabrir ali mesmo, no lugar onde o gestor está.

**Nada sai do sistema:** sem e-mail e sem WhatsApp. O alerta é a tela e o contador do menu — a
mesma decisão do lembrete do follow-up (T-F4-002).

---

## Migrations

| Migration | O que fez |
|---|---|
| **0061** | `handoffs.estado` ganha `expirado`; carimbos (`escalado_em`, `escalado_para`, `motivo_escalonamento`, `escalonamentos`, `expira_em`, `expirado_em`, `reaberto_em`, `reaberto_por`, `motivo_reabertura`); `config_handoff` semeada; `auditoria.handoff_id_ref`; prazo 5 nas 10 áreas; 3 alçadas |
| **0062** | alçada `ajustar_prazo_handoff` (gestor) — a 0061 já estava aplicada quando o ajuste de prazo entrou no recorte |
| **0063** | `users.areas` de `select` para **texto** — a área é lista configurável; com select fechado ninguém podia ser de área nova |
| **0064** | o índice do encaminhamento ativo **ignora arquivado** — arquivado ocupava a vaga da área |

**Alçadas (fail-closed):** `escalar_handoff` gestor · `reabrir_handoff` vendedor ·
`configurar_handoff` gestor · `ajustar_prazo_handoff` gestor.

---

## Defeitos reais encontrados na execução (todos corrigidos)

1. **`users.areas` era uma lista fechada** (select com as 10 semeadas). A lista de áreas é
   configurável — mas ninguém podia pertencer a uma área nova, e a prova de permissão por área
   ficava impossível. → migration 0063.
2. **Encaminhamento arquivado ocupava a vaga da área**: um registro de ensaio arquivado bloqueou
   o envio de um encaminhamento novo, com "esta área já tem um encaminhamento em andamento".
   → migration 0064 + filtro no envio.
3. **Escalar aparecia habilitado antes do prazo** na tela nova, enquanto o cartão do pedido
   exigia o vencimento. A regra dele é 1 dia **depois** do prazo. → corrigido nos dois lugares.

**Defeitos meus de tela/código:** cabeçalho dizendo que 3 dias era o prazo quando 3 dias é a
expiração; `config_atraso` sem o prazo (saía `undefined` na tela); JSX do bloco quebrado em três
edições; e uma **área de ensaio ativa aparecendo na lista dele** — a limpeza do teste não
desativou uma das quatro. Corrigido e o script passou a desativar por prefixo.

---

## Verificação

| Prova | Resultado |
|---|---|
| TDD (`scripts/tf4006-tdd.py`) | **44/44 PASS** |
| QA do Skip | verde em todas as 9 versões |
| Migrations 0061–0064 | conferidas **no schema** (coleção, estado, campos, índices) |
| Prova em tela | `artifacts/tf4006-tela-encaminhamentos.png`, `artifacts/tf4006-pedido-encaminhamento.png` |
| Cobertura das respostas dele | C2–C6 (cinco respostas), C16–C29 (atraso, escalada, timeout), C33–C40 (reabertura), C19–C22 (prova negativa) |

O TDD monta **cenário próprio e limpo** (`PROVA-T6-*`, área de ensaio própria) e não toca no
pedido da Maria. As falhas que ele acusou no caminho eram de duas naturezas, e as duas foram
resolvidas: **do teste** (ajuste de prazo calculado sobre um prazo que ainda era futuro; token do
vendedor anterior à atribuição da área) e **do sistema** (os três defeitos reais acima).

---

## Resíduo declarado

- Encaminhamentos de ensaio (`HND-2026-0017…0025`) **arquivados**; pedidos `PROVA-T6-*`
  **arquivados**; áreas `teste_t6_*` **desativadas**. Nada apagado — a retenção impede, e
  arquivar é a regra.
- Visível no pedido da Maria: **HND-2026-0014** (do champion, Regulatório) e **HND-2026-0023**
  (demonstração da PCP, com prazo vencido há 1 dia, para ele ver atraso e escalada na tela).

## Pendências que seguem abertas (não bloqueiam esta task)

1. **Responsável e prazo padrão das 10 áreas** — o prazo já foi para 5 dias; o **responsável
   continua vazio**, então o sistema mostra pendência nomeada em vez de encaminhar.
2. **Lote e validade da ACE-2026-0037** em branco.
3. Responsável do HND-2026-0014 com o texto de teste "Teste do nome da pessoa".

## O que fica para a T-F4-007
Idempotência de envio por chave estável de destinatário (pendência P3 da Fase 3). Não depende
desta task.
