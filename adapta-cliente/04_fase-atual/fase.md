# Fase 5 — Fechamento comercial, governança e validação

**Liberada por decisão do consultor em 07/12/2026.** Avance no sistema existente: não reconstrua as fases anteriores. O Maestro executa uma tarefa por vez e o Fábio testa e confirma antes de seguir. Falha mantém a tarefa aberta. Decisões e pendências da F4 seguem abaixo e na SPEC de validação.

**Regra de continuidade:** trabalhe na versão vigente do sistema do Fábio; o código vinculado ao projeto é mais antigo que a versão relatada nos registros. Antes de tocar no código, confirme qual projeto está realmente em uso. Não sobrescreva, reverta nem publique a versão antiga. A primeira demonstração não exige acessar dados reais. Isso não implica falha da prévia nem impede conversar e testar um exemplo fictício.

**O que já está decidido:** 10 áreas; prazo de 5 dias; cobrança padrão de R$ 300 por kit quando aplicável; segunda amostra não cobrada; conferência financeira externa; envio manual registrado; comprovante opcional. Não perguntar isso de novo. Uma pergunta por vez no chat do Maestro; pedir anexo somente pelo clipe do próprio Maestro quando necessário.

## Tasks

| ID | Task | Dono | SPEC | Critério | Recorte da prova | Evidência esperada | Pré-condições | Status |
|---|---|---|---|---|---|---|---|---|
| T-F5-01 | Mostrar o que falta para fechar uma oportunidade | @Maestro | 5-001 | Cartão de prontidão em cenário sintético; não é integração | Dois cenários visíveis sem alterações | Evidência e aceite de Fábio | F4 encerrada; ambiente de demonstração | **Concluída 07/12** |
| T-F5-02 | Ligar a visão às informações permitidas do sistema | @Maestro | 5-001 | Visão consulta fontes existentes com acesso permitido | Fonte, permissão e ausência de dados conferidas | Evidência e aceite de Fábio | T01 aceita; versão vigente identificada | Próxima, após autorização |
| T-F5-03 | Conferir valores da amostra e recebimentos das áreas | @Maestro | 5-001 | Divergências ficam pendentes e descontos respeitam regra confirmada | Cenário compatível e divergente com dono | Evidência e aceite de Fábio | T02; definições do Fábio e Financeiro | Condicionada |
| T-F5-04 | Registrar aceite final e fechamento humano | @Maestro | 5-001 | Registro vincula aceite, valores e áreas pertinentes sem duplicar | Sem aceite não fecha; com provas decisão auditada | Evidência e aceite de Fábio | T03; regras e alçadas confirmadas | Condicionada |
| T-F5-05 | Mostrar indicadores com fonte e cobertura | @Maestro | 5-001 | Indicadores calculáveis com fonte e lacunas visíveis | Reconciliação de um cálculo e de uma lacuna | Evidência e aceite de Fábio | Fontes e fórmulas identificadas | Condicionada |
| T-F5-06 | Avaliar qualidade comercial e regulatória | @Maestro | 5-002 | Apontar pendências sem ação autônoma | Teste de falta de fonte e falha de acesso | Evidência e aceite de Fábio | Fontes, métrica e responsáveis definidos | Condicionada |
| T-F5-07 | Revalidar entrada, catálogo e cálculo | @Maestro | 5-003 | Regressão de F1 e F2 com cenários positivos e negativos | Checklist por requisito e evidência | Evidência e aceite de Fábio | T01; ambiente de teste adequado | Elegível após T01 |
| T-F5-08 | Revalidar proposta e encaminhamentos | @Maestro | 5-003 | Prova F3/F4, permissões e recuperação | Teste de atraso, reabertura, recusa e valores | Evidência e aceite de Fábio | T01; ambiente de teste adequado | Elegível após T01 |
| T-F5-09 | Demonstrar o percurso das cinco fases | @Maestro | 5-003 | Fluxo completo com faltas e decisões identificadas | Evidência por etapa e negativa de fechamento indevido | Evidência e aceite de Fábio | T02–T04 e regressões aplicáveis | Condicionada |
| T-F5-10 | Reunir provas e decidir a entrada em operação | @Maestro | 5-003 | Matriz de provas, riscos e decisão humana | Itens aplicáveis comprovados ou com justificativa aprovada | Evidência e aceite de Fábio | T09; métricas e validações aplicáveis | Condicionada |

## Jornada e instruções para cada tarefa

- [x] Mostrar o que falta para fechar uma oportunidade @Maestro <!-- id:1a7fa589-2905-468a-a599-f5d221625001 -->
  > **T-F5-01 · SPEC-5-001 · Elegível.** Explique antes de agir: vamos ver uma tela simples, sem fechar pedido nem mexer em informações reais. Primeiro, apresente dois exemplos fictícios: um sem aceite e sem responsável de área; outro com valor divergente. Mostre onde Fábio deve olhar e diga o resultado esperado. Peça para ele conferir um exemplo por vez e aguarde o aceite. Não chame demonstração de conexão real; se a tela já existir, evolua o que existe.
  > **Como concluir:** Cartão de prontidão em cenário sintético; não é integração. Prova: Dois cenários visíveis sem alterações. Dependência: F4 encerrada; ambiente de demonstração. O Maestro registra evidência e aguarda aceite explícito antes de avançar.
  > **Concluída 07/12/2026 (v0.0.280–282) — `05_entregas/T-F5-01-cartao-prontidao.md`.** Tela **Prontidão para fechar** no menu, **só leitura**: o componente não importa o cliente do banco e a prova em tela registrou **zero gravação**. Cenário A com aceite não confirmado e Regulatório sem responsável (2 pendências, prontidão "a confirmar"); cenário B com R$ 300 cobrados e R$ 250 recebidos ("não conciliado", pendência com dono Financeiro). Revalidação do zero em 07/12: **17/17**. **Achado do champion no teste:** o menu do topo, com um item a mais, passava a esconder os últimos botões em 1280 px — corrigido na v0.0.282 com o cabeçalho em duas linhas e medido em 1440/1280/1024 (estouro **0 px**). Aceite: **"Fiz os 4 passos e deu certo. Pode concluir a T-F5-01"**. A ligação com os dados reais e a prova negativa de permissão seguem na T-F5-02.

- [ ] Ligar a visão às informações permitidas do sistema @Maestro <!-- id:1a7fa589-2905-468a-a599-f5d221625002 -->
  > **T-F5-02 · SPEC-5-001 · Depois da T01.** Explique ao Fábio que agora a tela deixará de usar apenas exemplos. Identifique com ele onde estão os dados no sistema existente e peça aprovação da tarefa. Mostre o que pode ser lido e o que continua sem informação. Em ambiente autorizado, prove que quem não tem permissão não vê valores e que dado ausente não vira aprovado. Peça o teste antes de encerrar. Sem versão vigente ou permissão comprovada, não substituir código nem afirmar integração.
  > **Como concluir:** Visão consulta fontes existentes com acesso permitido. Prova: Fonte, permissão e ausência de dados conferidas. Dependência: T01 aceita; versão vigente identificada. O Maestro registra evidência e aguarda aceite explícito antes de avançar.

- [ ] Conferir valores da amostra e recebimentos das áreas @Maestro <!-- id:1a7fa589-2905-468a-a599-f5d221625003 -->
  > **T-F5-03 · SPEC-5-001 · Condicionada.** Diga que o valor padrão de R$ 300 por kit já foi decidido para os casos aplicáveis e que a segunda amostra não é cobrada. Pergunte uma coisa por vez: quem no Financeiro ajuda, como aplicam o desconto já decidido e o que fazem em cada exceção. Peça um exemplo fictício no próprio chat; não peça comprovante obrigatório nem reenvio da proposta. Mostre como conferir um valor que bate e outro que diverge. O Financeiro confere no sistema próprio; não criar integração por inferência. Fábio e Financeiro validam.
  > **Como concluir:** Divergências ficam pendentes e descontos respeitam regra confirmada. Prova: Cenário compatível e divergente com dono. Dependência: T02; definições do Fábio e Financeiro. O Maestro registra evidência e aguarda aceite explícito antes de avançar.

- [ ] Registrar aceite final e fechamento humano @Maestro <!-- id:1914526d-f877-4d3e-b8db-599c1453d4f2 -->
  > **T-F5-04 · SPEC-5-001 · Condicionada.** Explique o que será registrado e pergunte, uma por vez, como chega o aceite final, quem registra e quem pode encerrar. Depois apresente o fluxo antes de construir e espere o ok. No teste, peça que Fábio tente fechar primeiro sem aceite e veja a pendência; depois use um caso fictício com informações confirmadas e confira a decisão. Repetir não pode duplicar; preservar histórico. Não avançar se pagamento, aceite ou recebimento aplicável estiver sem prova.
  > **Como concluir:** Registro vincula aceite, valores e áreas pertinentes sem duplicar. Prova: Sem aceite não fecha; com provas decisão auditada. Dependência: T03; regras e alçadas confirmadas. O Maestro registra evidência e aguarda aceite explícito antes de avançar.

- [ ] Mostrar indicadores com fonte e cobertura @Maestro <!-- id:d9d906a3-6522-4d18-9745-0e55a8c38b18 -->
  > **T-F5-05 · SPEC-5-001 · Condicionada.** Explique os indicadores previstos: tempo de proposta, acurácia, retrabalho, SLA, conversão, perdas e exceções. Primeiro consulte as métricas e decisões já existentes, sem pedir de novo. Mostre uma conta reproduzível e uma indicação de não calculável quando faltar dado; peça a Fábio conferir um resultado de cada vez. Peça somente parâmetros ainda ausentes; não invente meta nem trate ausência como zero.
  > **Como concluir:** Indicadores calculáveis com fonte e lacunas visíveis. Prova: Reconciliação de um cálculo e de uma lacuna. Dependência: Fontes e fórmulas identificadas. O Maestro registra evidência e aguarda aceite explícito antes de avançar.

- [ ] Avaliar qualidade comercial e regulatória @Maestro <!-- id:1a7fa589-2905-468a-a599-f5d221625006 -->
  > **T-F5-06 · SPEC-5-002 · Condicionada.** Explique que a verificação ajuda a apontar conteúdo, preço ou aprovação pendente, mas não aprova nem envia. Confirme com Fábio e Regulatório qual informação deve ser avaliada e quem decide. Mostre exemplo fictício sem fonte, outro válido e como aparece falha de leitura. Sem dados ou acesso, mantenha como candidato, sem ativar automação. A falta do guardião não bloqueia regressões independentes.
  > **Como concluir:** Apontar pendências sem ação autônoma. Prova: Teste de falta de fonte e falha de acesso. Dependência: Fontes, métrica e responsáveis definidos. O Maestro registra evidência e aguarda aceite explícito antes de avançar.

- [ ] Revalidar entrada, catálogo e cálculo @Maestro <!-- id:fc2c5ecf-6e6a-4601-97c0-e4fa9aef07c7 -->
  > **T-F5-07 · SPEC-5-003 · Elegível após T01.** Explique que vamos conferir o que já foi entregue sem refazer tudo. Abra um pedido fictício, mostre como testar campos faltantes e duplicidade, depois verifique o cálculo por produto e uma conversão ausente. Fábio testa um passo por vez com Comercial e área técnica quando necessário. Registre o que passou ou falhou; não conserte silenciosamente nem use pedido real sem autorização.
  > **Como concluir:** Regressão de F1 e F2 com cenários positivos e negativos. Prova: Checklist por requisito e evidência. Dependência: T01; ambiente de teste adequado. O Maestro registra evidência e aguarda aceite explícito antes de avançar.

- [ ] Revalidar proposta e encaminhamentos @Maestro <!-- id:851611ce-ac7e-4f49-86aa-0b66f80aadfd -->
  > **T-F5-08 · SPEC-5-003 · Elegível após T01.** Explique que o teste anterior foi demonstração e não incluiu tudo num único percurso. Com exemplos fictícios, apresente proposta e folder, registro do envio, fila, amostra e encaminhamento; teste atraso, recusa, reabertura e acesso por área. Mostre onde clicar conforme a tela real, um passo por vez. Envolva os responsáveis quando disponíveis; se não houver condição, marque pendente, nunca aprovado. Não enviar mensagem ou registrar pagamento real.
  > **Como concluir:** Prova F3/F4, permissões e recuperação. Prova: Teste de atraso, reabertura, recusa e valores. Dependência: T01; ambiente de teste adequado. O Maestro registra evidência e aguarda aceite explícito antes de avançar.

- [ ] Demonstrar o percurso das cinco fases @Maestro <!-- id:1a7fa589-2905-468a-a599-f5d221625009 -->
  > **T-F5-09 · SPEC-5-003 · Condicionada.** Peça ao Fábio que escolha um cenário autorizado e quem deve acompanhar; não presuma caso real. Explique a sequência da entrada até o fechamento e apresente um passo de cada vez. Mostre o que deve acontecer, anote a confirmação ou falha e registre explicitamente tudo que não foi testado. Uma etapa obrigatória não testada impede considerar o percurso integral aprovado. Não enviar para cliente real nem movimentar dinheiro em teste.
  > **Como concluir:** Fluxo completo com faltas e decisões identificadas. Prova: Evidência por etapa e negativa de fechamento indevido. Dependência: T02–T04 e regressões aplicáveis. O Maestro registra evidência e aguarda aceite explícito antes de avançar.

- [ ] Reunir provas e decidir a entrada em operação @Maestro <!-- id:0ab1b790-ab86-4517-88d9-c8400bbb25c9 -->
  > **T-F5-10 · SPEC-5-003 · Condicionada.** Mostre ao Fábio um resumo do que foi validado, das pendências com dono, do plano de retorno e de quem decide a entrada em operação. O Maestro prepara as informações; Fábio e responsáveis competentes decidem. Se faltar prova ou houver falha crítica, registre e não declare operação ou projeto encerrados. Não criar fase 6.
  > **Como concluir:** Matriz de provas, riscos e decisão humana. Prova: Itens aplicáveis comprovados ou com justificativa aprovada. Dependência: T09; métricas e validações aplicáveis. O Maestro registra evidência e aguarda aceite explícito antes de avançar.

## Pendências do Fábio — passo a passo no momento certo

Antes de pedir, conferir respostas e documentos já recebidos. Cada item pode ser resolvido quando a tarefa precisar; não bloquear atividades independentes. O Maestro explica e faz uma pergunta por vez.

1. **Responsáveis das áreas.** O Maestro mostra a lista das dez áreas que você já forneceu. Informe, no chat, o nome de quem recebe em cada área; se alguma ainda não tiver dono, diga “a definir”. Para o encaminhamento com nome de teste, informe o nome correto quando souber. Resultado: cada área tem responsável ou pendência visível; sem dono não é possível encaminhar para aquela área. Prazo de cinco dias já está decidido.
2. **Conteúdo do folder.** O Maestro consulta primeiro o material já entregue e lista somente os blocos ainda sem fonte: capa, linhas, produtos em destaque, alegações e contato. Cole o texto no chat ou envie o arquivo pelo clipe, identificando o bloco e a fonte. Marketing e Regulatório conferem o que for da responsabilidade deles. Enquanto faltar informação, o folder permanece pendente de aprovação.
3. **Complementos da proposta.** Após o Maestro conferir se já recebeu, envie no chat ou pelo clipe apenas o que faltar sobre entendimento do projeto, matérias-primas e procedimentos, com as respectivas fontes. O PDF de proposta 2026-0212 já foi entregue e não deve ser pedido outra vez.
4. **Lote e validade.** Quando a amostra existir e os dados estiverem disponíveis, identifique-a e informe lote e validade no chat, ou envie a foto/documento pelo clipe. Se não existirem ainda, responda “ainda não disponível”; não inventar nem bloquear a proposta prematuramente.
5. **Aceite final e Financeiro.** Na tarefa correspondente, explique como o cliente confirma a proposta e quem pode registrar e concluir. Com o Financeiro, explique como o desconto de amostra já decidido é aplicado e como lidam com divergência; um exemplo fictício basta inicialmente. O Maestro faz uma pergunta por vez e mostra o fluxo para você aprovar.
6. **Indicadores.** O Maestro primeiro verifica as definições existentes; depois mostra somente o que faltar para calcular. Você confirma fonte e período com as áreas responsáveis, sem criar metas por suposição.
7. **Testes.** O Maestro mostra a tela e um passo por vez, dizendo o resultado esperado. Faça o passo, diga o que apareceu e, se estiver correto, autorize concluir aquela tarefa; se algo não estiver correto, mande um print no próprio chat. Nenhum envio ou pagamento real é feito por suposição.

## Limites

Nada de envio automático, negociação autônoma, integração financeira, mudança em cotação congelada, limpeza de histórico ou conexão nova por inferência. Testes anteriores são relatos de seus registros, não prova nova. A F4 foi aprovada com ressalvas: o percurso sintético não cobriu no mesmo ciclo atraso/reabertura nem todos os donos das áreas; comprovar na T-F5-08 e registrar o que continuar pendente.
