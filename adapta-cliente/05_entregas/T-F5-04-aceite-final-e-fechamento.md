# T-F5-04 — Aceite final e fechamento humano

**Task:** T-F5-04 · **SPEC:** SPEC-5-001 · **Versão:** v0.0.301–307 · **Concluída em:** 08/12/2026
**Aceite do champion:** *"Os 3 passos da T-F5-04 deram certo. Pode concluir."*

## As três decisões do champion (08/12/2026)

| # | Pergunta que eu fiz | Resposta dele |
|---|---|---|
| 1 | Como o cliente confirma o aceite? | **Por e-mail** |
| 2 | Quem registra o aceite? | **Vendedor dono do pedido e gestor** |
| 3 | Quem pode encerrar o pedido? | **Vendedor dono do pedido e gestor** |

Consequência direta da primeira: o sistema **não lê caixa de e-mail** — não existe integração de
e-mail neste projeto e eu não criaria uma sem pedido dele. O aceite entra como **registro** de quem
recebeu a mensagem: de quem veio, e-mail, data, o trecho da mensagem e **quem digitou**.

## O que eu encontrei antes de implementar

1. **Não existia aceite final em lugar nenhum.** O que existia era `amostras_aceite` — o aceite da
   **amostra**, coisa diferente. O grupo "Aceite final" do cartão estava escrito à mão.
2. **`pedidos.estado` não serve para encerrar:** seus 4 valores (`rascunho`, `pendente`,
   `revisao_necessaria`, `pronto_para_atendimento`) descrevem a **entrada** do pedido. Enfiar
   "encerrado" ali misturaria o funil de entrada com o fechamento comercial.
3. **A permissão de `pedidos` deixa qualquer pessoa autenticada escrever** (updateRule aberta desde a
   0001). Logo a trava **não pode morar na RLS** — ela vive no hook, padrão adotado na F4 depois do
   404 que a RLS devolvia no lugar da regra.

## O que foi construído

| Peça | Onde |
|---|---|
| Coleção `fechamentos` + 3 alçadas | `pocketbase/migrations/0068_create_fechamentos.js` |
| Escrita: aceite, encerrar, reabrir | `pocketbase/hooks/fechamento.js` |
| Leitura da situação | `pocketbase/hooks/fechamento_situacao.js` |
| Bloco na tela | `src/components/FechamentoPedido.tsx` (ligado em `ProntidaoFechamento.tsx`) |
| Cartão lê o aceite | `pocketbase/hooks/prontidao_fechamento.js` (grupo 2 reescrito) |

**Alçadas criadas** (fail-closed: sem linha na matriz, a ação é negada):
`registrar_aceite_final`, `encerrar_pedido`, `reabrir_fechamento` — todas com papel mínimo
`vendedor`, e o hook confere a **posse do pedido** (`vendedor_id`).

## As recusas — a parte principal

Todas verificadas **no servidor**, com o motivo em português e o dono do impedimento:

| Situação | Resposta |
|---|---|
| Encerrar sem aceite registrado | **409** + "o aceite final ainda não foi registrado" |
| Cobrança de amostra sem pagamento confirmado | **409** + nomeia a cobrança e o Financeiro como dono |
| Pagamento divergente do cobrado | **409** + a diferença em reais |
| Área encaminhada com prazo vencido | **409** + nomeia a área |
| Área sem responsável real (texto de teste) | **409** + aponta o cadastro das áreas |
| Outro vendedor tentando registrar/encerrar/reabrir | **403** |
| Repetir o aceite ou o encerramento | **200** + "já registrado/já encerrado", **sem duplicar** |
| Reabrir sem motivo de 10 caracteres | **400** |

## Prova

| Bateria | Resultado |
|---|---|
| TDD do fechamento `scripts/tf5004-fechamento-tdd.py` | **37/37** |
| Prova em tela `scripts/tf5004-prova-tela.py` | **33/33** |
| Regressão T-F5-03 (desconto) | **23/23** |
| Regressão T-F5-02 (cartão, permissão e contraste) | **27/27** em 3 rodadas seguidas |

**Contraste medido em quatro estados da tela** (lição AP-2026-12-08-0821): botão sólido
**19,12:1**; botão secundário **20,01:1** de texto e **2,56:1** de borda — acima do mínimo.

## Defeitos que a execução encontrou (e eu corrigi)

1. **Funções fora dos callbacks** — o validador de integração do Skip recusou o build: o JSVM do
   PocketBase executa cada callback em pool separado. Reescrevi tudo inline e dividi em 2 arquivos.
2. **Data recuando um dia** — o aceite de 08/12 aparecia como **07/12**: eu convertia data-calendário
   (`AAAA-MM-DD 00:00:00Z`) no fuso do Brasil. Data-calendário agora é lida em UTC; data-hora no fuso
   local. Corrigido nas **duas** telas e virou critério automático (`13b`/`13c`).
3. **"a confirmar" num pedido encerrado** — a etiqueta de prontidão não conhecia o estado encerrado.
4. **"Valor conferido: R$ 0,00"** quando não há proposta — agora diz que não foi informado, em vez
   de afirmar zero.
5. **"é a próxima etapa (T-F5-04)"** no grupo do cartão — texto que ficou obsoleto no momento em que
   a própria task foi entregue.

## Defeitos do meu teste, declarados

- O critério `I_volta_igual` da T-F5-02 (comparar a tela inteira antes/depois) ficou **intermitente**
  depois desta entrega: a única diferença era o rodapé **"Lido do sistema em …, 15:47" → "15:48"**, o
  carimbo do horário da leitura virando o minuto. O sistema estava certo; o teste é que comparava
  algo que muda por natureza. Normalizei o carimbo e rodei 3 vezes seguidas.
- O caso H do TDD falhou primeiro porque a cobrança de ensaio exigia `proposta_id` e `aceite_id`
  únicos que eu não havia criado. O cenário é que estava errado.
- O critério de contraste acusou `0.00:1` e eu o tratei como aprovado por engano (`0 or 99`).
  Corrigi: **null nunca vira aprovado**.

## Limites declarados

- **Não é integração de e-mail.** O sistema registra; não recebe, não lê e não responde mensagem.
- **Não reescreve a proposta** nem altera valor, pagamento ou reembolso: o desconto aparece como
  informação do fechamento; quem abate é o Financeiro.
- **Não apaga nada.** Reabrir mantém o fechamento anterior no histórico, com o motivo.
- `pedidos.estado` **não foi tocado** — o funil de entrada das fases 1 e 2 segue igual.
- Reabertura e encerramento são atos **humanos e auditados**; não existe job em segundo plano.

## Cenário de teste entregue ao champion

Três pedidos de demonstração vivos, um por estado, com imagens recortadas do bloco:
`CICLO-F5-04-A` (aceite pendente), `CICLO-F5-04-B` (aceite registrado) e
`CICLO-F5-04-C` (encerrado). Scripts: `tf5004-cenario-teste.py` e `tf5004-imagens.py`.

## Resíduo declarado (nada apagado)

Pedidos de ensaio `T504-*` arquivados; pedidos `CICLO-F5-04-*` **vivos** (o champion testou com
eles); usuários de ensaio, propostas/cobranças de ensaio e registros `FECH-*` de ensaio mantidos e
marcados.
