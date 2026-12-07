# STATUS — Florus Brasil — Processo Comercial

**Atualizado em:** 07/12/2026 · **Fase atual:** 5, liberada por decisão do consultor · **Progresso:** **1/10 (10%)** — T-F5-01 concluída em 07/12.

## Próximo passo

**T-F5-02 — Ligar a visão às informações permitidas do sistema** (a T-F5-01 foi concluída em 07/12, ver abaixo).

**T-F5-01 concluída em 07/12** (v0.0.280–282): tela **Prontidão para fechar** no menu, **só leitura** — o componente não lê nem grava dado, e a prova em tela confirmou zero gravação. Dois cenários fictícios: A (sem aceite e sem responsável de área) e B (pagamento divergente). Revalidação **17/17**; aceite do Fábio: *"Fiz os 4 passos e deu certo. Pode concluir a T-F5-01"*. **Defeito encontrado no teste dele:** o item novo no menu escondia os últimos botões em 1280 px; corrigido com o cabeçalho em duas linhas e medido em 1440/1280/1024. Relatório: `05_entregas/T-F5-01-cartao-prontidao.md`. Não iniciar a T02 sem autorização do Fábio.

O detalhamento, tutorial de cada tarefa e pendências estão em `04_fase-atual/fase.md`. Outras tarefas são condicionadas às pré-condições ali indicadas; regressões independentes podem avançar uma por vez.

## Segurança e continuidade

Utilizar o projeto vigente do Fábio e preservar tudo que já existe. O submódulo do sistema aponta para versão anterior à relatada no histórico da prévia; não substituir nem publicar a versão antiga. A diferença documental não é diagnóstico da prévia. Primeiro identificar a versão vigente no ambiente do próprio cliente. Não houve acesso ao banco ou revalidação técnica pela consultoria nesta transição.

## Fase 4 encerrada com ressalvas

Ramon aprovou seu fechamento e a abertura da F5 em 07/12. Registros de T-F4-001 a 008 e aceites relatados foram revisados documentalmente. A demonstração de T-F4-008 usou cenário de teste, não percorreu atraso e reabertura no mesmo ciclo e não foi prova dos donos reais das áreas. A divergência de status da T-F4-006 foi reconciliada; permanecem limites da prova humana e lacunas de vínculo na trilha. Confira `05_entregas/fase-4/check-fase-4.md`; a F5 deverá validar os pontos sem declarar testes inexistentes.

## Pendências práticas

Responsáveis por área e nome correto no encaminhamento; conteúdo e fontes de folder e de três blocos da proposta, se ainda faltarem; lote e validade quando existirem; decisões de aceite final e aplicação financeira. O prazo de cinco dias já foi decidido; o PDF de proposta de referência já foi entregue. Ver instruções para cada item em `04_fase-atual/fase.md`. Sem responsável, somente o encaminhamento da área correspondente fica impedido.

Envio é manual registrado; lembretes são em tela. Não há prova de integração financeira nem job em segundo plano para expiração. Métrica sem fonte fica não calculável.
