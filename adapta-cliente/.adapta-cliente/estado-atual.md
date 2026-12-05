# Estado atual — Adapta Cliente

- task_id: T-F4-005 (handoff com pacote mínimo para as áreas — SPEC-4-003, onda 5)
- champion: Fábio
- spec: 04_fase-atual/specs/spec-4-003-handoff-pacote-minimo.md
- etapa: aguardando_teste_humano (documento aprovado; faltam responsáveis e prazos das áreas)
- autorizacao_implementacao: confirmada 04/12/2026 — "Faça a implementação de todas as áreas." Ampliação autorizada sobre a SPEC-4-003: **10 áreas**, não as 4 do escopo.
- teste_humano: **APROVADO em duas rodadas.**
  - 04/12: "Teste e tudo funcionou como você previu" — com as duas considerações (proposta no pacote; áreas sem relação comercial/financeiro sem valores).
  - 05/12: **"Deu certo o teste do documento do regulatorio"** — o documento entregue à área saiu correto depois das correções de vazamento e do marcador.
- verificacao_automatica: passou — 18/18 na bateria principal (envio, duplicidade, pendência nomeada, pacote e prazo, permissão por área, aceite, recusa com motivo, conclusão, trilha) + prova da trava: área operacional pedindo `versao=com_valor` recebe **403** e a tentativa vai à Trilha como `negado`. Migrations 0056–0059 conferidas no schema. **v0.0.264** com QA verde.
- aprendizado: pendente
- ultima_acao: documento do encaminhamento corrigido e aprovado (v0.0.261–264).
- proxima_acao: receber do champion o **lote e a validade da amostra ACE-2026-0037** e os **responsáveis/prazos das 10 áreas**; depois fechar a task
- atualizado_em: 2026-12-05T13:45:00-03:00

---
## O DOCUMENTO ENTREGUE — regra final (aprovada 05/12/2026)
Duas versões gravadas SEMPRE; a RLS decide quem lê cada uma (`handoff_documentos`):
- `com_valor` → gestor, admin, Vendas, Financeiro
- `sem_valor` → gestor, admin e a própria área

O que a versão SEM valor não pode conter, **em nenhum bloco**:
- o bloco de investimento inteiro;
- qualquer linha com `R$`, valor monetário, "sinal", "pagamento", "crédito", "valor restante", "parcela", "PIX", "favorecido";
- o objetivo de custo dos produtos.

E o documento NUNCA pode conter:
- marcador `{{…}}` cru — `{{amostras_aprovadas}}` vira tabela; sobra é trocada por "(a preencher)";
- lista numerada com buraco — renumera e o texto "em N etapas" acompanha a contagem;
- título em maiúsculas que perdeu todo o conteúdo abaixo (o "PIX por CNPJ" órfão).

**Rota `/handoff/regerar-documento`** (gestor/admin) reescreve o documento de encaminhamentos já enviados.

---
## Defeitos meus encontrados nesta task (todos corrigidos)
1. `select areas` em `users` com `maxSelect: 20` e `values: []` — o PocketBase recusa. Passou a uma área por pessoa.
2. `matriz_alcadas` exige `superficie` — as 4 alçadas novas nasceram sem ela.
3. `sort '-created'` em coleções sem carimbos — a lição da T-F4-003 voltando; migration 0058.
4. **Esqueci de publicar o hook depois da migration** — rota respondia 404.
5. **Arquivo grande trunca ao publicar** — dividido em 3 hooks pequenos.
6. **Gravava só UMA versão do documento** — "Ver com valores" não tinha o que abrir.
7. **VAZAMENTO DE DINHEIRO (o mais grave):** o bloco de CONDIÇÕES levava R$ 34.000,00 e R$ 8.500,00 para a área operacional. Eu limpava só o bloco de investimento. Corrigido: `tiraDinheiro()` percorre TODO bloco.
8. **Marcador `{{amostras_aprovadas}}` saía cru** no documento entregue.
9. **A correção criou dois defeitos:** numeração do escopo com buraco (1,2,3,4,5,7,8…) e "em 20 etapas" cravado; e título "PIX por CNPJ" órfão. Ambos corrigidos.
10. **Afirmei um estado errado:** disse ao champion que ainda não havia regerado o documento, já tendo regerado.

---
## Aguardando do champion
- **Lote e a validade da amostra ACE-2026-0037** (hoje a tabela mostra "a definir"). O passo 1 do próprio escopo exige esse dado; não pode ser inventado.
- **Responsável de cada uma das 10 áreas** (nome) e **e-mail** de quem for usar o sistema.
- **Prazo padrão por área** (em dias), ou um único provisório.
- Sem responsável, o sistema **não encaminha** e mostra a área como pendência nomeada — desenho previsto (CA-4-015).

---
## Resíduo declarado no pedido real
- Encaminhamentos criados por MIM em teste no pedido 20260929-0003 (PCP, Financeiro, Produção, Regulatório). Um deles consta como **recusado com motivo "Faltou a proposta"** — a recusa foi minha, testando antes de a proposta existir. Não apagar: a retenção impede; a correção é registrar na Trilha.

---
## Fechamento da T-F4-004 (30/11)
- Aceite: "Está no ponto, pode concluir a T-F4-004". Relatório em `05_entregas/T-F4-004-pagamento-pendencia-conciliacao.md`. Fase 4: 4/9.

---
## Fechamento da Fase 3 (25/11)
- Revisão do consultor (Ramon Pádua): 8/8 evidências e aceites conferidos; check-fase-3.md assinado; Fase 3 arquivada em 05_entregas/fase-3/.
