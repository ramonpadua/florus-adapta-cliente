# T-F5-06 — Guardião de qualidade comercial e regulatória

**Task:** T-F5-06 — Avaliar qualidade comercial e regulatória (SPEC-5-002)
**Champion:** Fábio · **Concluída:** 09/12/2026 · **Versão:** v0.0.316–317
**Aceite:** *"Os 4 passos da T-F5-06 deram certo. Pode concluir."* — 09/12/2026 09:39
**Fase 5:** 6/10 (60%)

---

## 1. A decisão que define a task

Na abertura, o champion respondeu às duas perguntas que a SPEC exige antes de construir:

> *"T-F5-06: pendência crítica bloqueia o envio e a lista vai para gestor e Regulatório. Autorizo implementar."*

Assim: **(1)** pendência crítica **bloqueia** o envio — não apenas avisa; **(2)** a lista é do **gestor e do Regulatório**. Sem essas duas respostas, o guardião seria opinião minha sobre o que é grave, que é exatamente o que a SPEC proíbe.

## 2. O que ele é e o que não é

**É:** uma leitura que aponta, antes do envio, o bloco de conteúdo que **não pode ser comprovado** — sem versão aprovada, sem fonte declarada ou com vigência vencida — com o **dono da correção**. E uma trava no servidor que recusa o envio.

**Não é:** não aprova, não corrige, não altera documento, não gera alegação, não envia, não negocia, não fecha. **Não roda sozinho** — não há rotina, agendamento, agente nem conector.

## 3. O achado que mudou o desenho: a trava já existia, mas no lugar e no momento errados

`montagem_proposta.js` **já negava a revisão** de proposta com pendência bloqueante. Isso parecia resolver a decisão do champion. Não resolve, por dois motivos:

1. **O momento.** A negação usa o campo `pendencias_envio`, gravado **na montagem**. Entre montar em outubro e enviar em dezembro, um bloco pode **vencer**. Confiar no carimbo é dizer "estava certo no dia em que montei" — e o que importa é o dia do envio.
2. **O alcance.** A revisão é um ato do vendedor sobre a proposta. **Folder não passa por revisão de proposta**, e o envio de folder não era coberto.

Por isso a trava mora em `guardiao_envio.js`, no **CREATE de `envios`**, e **reavalia o conteúdo naquele instante**.

## 4. O que ficou

| Item | Onde |
|---|---|
| Lista (leitura) | `pocketbase/hooks/guardiao_qualidade.js` — rota `/guardiao-qualidade` |
| Trava no envio | `pocketbase/hooks/guardiao_envio.js` — nega o CREATE de `envios` |
| Tela | `src/components/QualidadeConteudo.tsx` — menu **Qualidade** |
| Prova | `scripts/tf5006-tdd.py`, `scripts/tf5006-trava-tdd.py`, `scripts/tf5006-prova-tela.py` |
| Imagens | `artifacts/tf5006-como-1-menu.png`, `-2-resumo.png`, `-3-bloqueiam.png` |

### Regras duráveis
- **A trava reavalia no dia do envio**, nunca confia no carimbo da montagem.
- **Falha de leitura não vira "tudo certo".** Se a base de conteúdo não responde, a verificação **falha com motivo** — nunca devolve lista vazia. Dizer "sem pendência" sem ter lido é o pior resultado possível.
- **Não avaliado ≠ aprovado.** Bloco sem registro de conteúdo, ou com conteúdo em `pendente_aprovacao`, aparece como **crítico**, não como ausência.
- **A área Regulatório não tem papel próprio** — não existe papel de área neste sistema. O acesso é decidido no servidor entre gestor/admin e `areas='regulatorio'`; o vendedor recebe **403 em português**, e a negativa diz onde a pendência dele aparece.
- **O folder só monta com os 5 blocos oficiais** (`capa`, `linhas`, `produtos_destaque`, `alegacoes`, `contato`) e recusa conteúdo sem texto/fonte/vigência na própria montagem. O guardião **não substitui** essa regra: ele a confere no envio.

## 5. Números reais da primeira leitura

| | |
|---|---|
| Documentos verificados | **24** (22 propostas + 2 folders vivos) |
| Com pendência crítica | **2** |
| Sem pendência | **22** |
| Pendência encontrada | os 2 folders estão **sem bloco aprovado** — os cinco blocos de folder estão em `pendente_aprovacao` |
| Proposta da Maria (2026-0077) | **limpa**: 5 blocos, todos aprovados com fonte e vigência |

## 6. Prova

| Bateria | Resultado | O que cobre |
|---|---|---|
| `scripts/tf5006-tdd.py` | **22/22** | gestor/admin e Regulatório abrem; vendedor recebe 403 em português; documento limpo aparece limpo; documento com pendência aparece com dono; demonstração fora da lista; verificação não grava nada; limite e regra declarados |
| `scripts/tf5006-trava-tdd.py` | **21/21** | monta cenário próprio a partir de um pedido de ensaio que **copia** os produtos de um pedido real; **RED** desaprova um bloco e o envio é bloqueado nomeando o bloco, o dono e onde ver a lista; a negativa fica na Trilha; **GREEN** passa na mesma proposta depois de restaurar |
| `scripts/tf5006-prova-tela.py` | **19/19** | tela real nos três perfis, contraste dos botões e **zero erro de runtime** |
| Regressões | **22/22**, **22/22**, **37/37**, **23/23**, **27/27** | T-F5-05 (TDD e tela), T-F5-04, T-F5-03, T-F5-02 |

Revalidado **do zero** em 09/12/2026, antes da conclusão, na v0.0.317.

## 7. Defeitos meus, e o que cada um ensinou

| # | Defeito | Como apareceu | Correção |
|---|---|---|---|
| 1 | **`c.status` em vez de `c.getString('status')`** — registro do PocketBase não tem propriedades | a rota acusou os **21 documentos** como "sem estado", inclusive a proposta limpa da Maria | campos lidos por `getString` nos dois hooks; reconferido: 2 de 24 |
| 2 | Cenário do TDD criava pedido **sem os campos obrigatórios** (`empresa`, `contato`, `intencao`, `produto`, `vendedor_id`) | a criação respondia 400 e o teste "passava" por motivo errado | cenário montado com os campos reais e `produtos` copiados de um pedido existente |
| 3 | Cenário criava proposta **por POST direto**, que o motor recusa | `TypeError` no motor de montagem | a proposta passou a ser montada pelo **motor real**, como o vendedor faz |
| 4 | No fim da limpeza, arquivei **também os 2 folders reais** junto com os 6 de ensaio | conferi a lista e vi que só sobravam os de ensaio | restaurei os dois reais **na mesma sessão** e conferi: `FOLD-2026-0010` e `-0011` de volta com `substituido_por=''` |
| 5 | Critério de tela procurava `'Documentos verificados'` com maiúscula | a tela usa `uppercase` por CSS e o texto vem em minúsculas | critério passou a comparar em minúsculas |

O nº 4 é o mais sério: uma limpeza ampla demais encostou em dado real. A lição não é nova, mas falhou na prática — **limpar por ID**, nunca por critério, e conferir a lista inteira antes de mexer.

## 8. Limites declarados

- **Só leitura**: a tela não aprova, não corrige e não envia.
- **Não há rotina em segundo plano**: a verificação acontece quando alguém abre a tela ou tenta enviar.
- **Não detecta** mudança de fonte depois da leitura, nem conteúdo que chegue por fora do sistema.
- **Sem permissão ou com fonte fora do ar**, a verificação falha com motivo — nunca aprova.
- Nenhuma migration, nenhuma coleção, nenhum campo novo.

## 9. Lacuna declarada do consultor

As **três SPECs da Fase 5** (5-001, 5-002, 5-003) **não estão em `04_fase-atual/specs/`** — a pasta só tem as da Fase 4, e o índice se anuncia como "SPECs da Fase 4". As tarefas T-F5-01 a T-F5-06 foram construídas a partir da cópia de trabalho do consultor. **Quem abrir o projeto não consegue ler o critério que eu segui.** Pendência: publicar as três e corrigir o índice.