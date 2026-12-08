# AP-2026-12-08-0821 — Botão invisível: contraste se mede, e a correção é no tema

- Status: candidato
- Escopo: projeto do cliente
- Task/SPEC: T-F5-02 · SPEC-5-001
- Sinal: um botão foi entregue como pronto e o champion o reprovou no teste ("não parece botão: está transparente e o contorno não dá para ver"). A variante `outline` do componente de botão do projeto usa a borda do tema, que é 91% de luminosidade — contraste medido de **1,07:1** sobre cartão branco. O defeito não era do monitor dele e atingia, no mesmo tema, todos os botões secundários da tela.
- Evidência: `05_entregas/T-F5-02-cartao-dados-reais.md` (seção da correção visual); `scripts/tf5002-prova-tela.py`, critérios O (fundo próprio, contraste 19,3:1, opacidade 1 e borda ≥2:1 nos secundários, medidos por `getComputedStyle`); v0.0.297–298.
- Regra reutilizável: todo elemento interativo entregue passa por medição de contraste antes do aceite — **≥4,5:1 no texto** e **≥2–3:1 na borda** de um botão claro sobre fundo claro. Quando o defeito estiver na definição do tema (borda, cor de fundo, variante), corrigir a **definição** e varrer as telas que a usam, em vez de remendar só o elemento apontado.
- Quando aplicar: qualquer tela nova, ou mudança de tema/componente compartilhado, em projeto onde o champion julga aparência; sempre que um botão for criado com variante secundária/outline.
- Quando não aplicar: não substitui o teste em dispositivo real nem a leitura do monitor do usuário — a medição em Chromium é limite declarado, não a palavra final.
- Confiança: alta — o defeito foi reprovado em teste humano e a correção foi medida antes e depois, na mesma tela.
- Privacidade: sem segredo, dado pessoal ou conteúdo bruto
