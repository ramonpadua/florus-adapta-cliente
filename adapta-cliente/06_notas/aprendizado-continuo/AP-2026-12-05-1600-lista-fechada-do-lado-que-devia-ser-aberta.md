# AP-2026-12-05-1600 — A lista configurável de um lado e fechada do outro não é configurável

**Task:** T-F4-006 (SPEC-4-003, onda 6) · **Data:** 05/12/2026
**Sinal:** três defeitos reais encontrados pela própria execução, todos com a mesma raiz.

## O que aconteceu

1. **`users.areas` era `select` fechado.** Desde a T-F4-005 a lista de áreas do encaminhamento é
   configurável (`areas_handoff`, "nova área entra por configuração, sem migration"). Mas a área
   da **pessoa** nasceu como `select` com as 10 semeadas. Consequência: uma área nova existia e
   **ninguém podia ser dela** — e a prova de permissão por área ficava impossível de montar.
2. **Encaminhamento arquivado ocupava a vaga da área.** A regra de limpeza é **arquivar, nunca
   apagar**, mas o índice único parcial não excluía `arquivado`. Um registro de ensaio arquivado
   bloqueou um envio real com "esta área já tem um encaminhamento em andamento".
3. **"Escalar" habilitado antes do prazo em uma tela e desabilitado na outra.** Mesma task, duas
   implementações: uma tela usava "tem escalonamento devido", a outra só "não está encerrado".

## A regra que fica

- **Quando uma lista é declarada configurável, procurar TODOS os lugares que copiam essa lista**
  antes de dizer que ela é configurável: schema da coleção, `values` de select, enum de hook,
  validação de tela. Uma cópia fechada em qualquer ponto derruba a configurabilidade inteira — e
  o defeito não aparece em teste que só cria a área, só quando alguém **pertence** a ela.
- **Ao criar índice único parcial, perguntar quais estados E flags significam "fora de
  circulação".** `recusado` e `expirado` estavam excluídos; `arquivado` não. O estado estava
  certo e a flag faltava.
- **Uma regra de negócio tem de morar num lugar só.** "Escala 1 dia depois do prazo" apareceu em
  duas telas com implementações diferentes; a divergência é invisível para quem lê o código de
  uma delas.

## Evidência

- Migrations **0063** (`users.areas` → texto) e **0064** (índice ignora `arquivado`), conferidas no
  schema.
- TDD **44/44** (`scripts/tf4006-tdd.py`): C37 (vendedor entra na área de ensaio depois de o
  `users.areas` virar texto), C42 (expirado libera a vaga), C16–C17 (atraso e escalonamento só
  depois do prazo).
- Aceite do champion em tela: **"Funcionou"**.
