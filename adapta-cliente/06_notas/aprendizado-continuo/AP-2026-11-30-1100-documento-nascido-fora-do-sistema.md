# AP-2026-11-30-1100 — Não se controla o ciclo de documento que nasce fora do sistema

- Status: candidato
- Escopo: projeto do cliente
- Task/SPEC: T-F4-004 (SPEC-4-002, onda 4)
- Sinal: eu construí o ciclo de vida completo do boleto (emissão, vencimento, linha digitável,
  marcação de envio ao cliente) dentro do sistema. O champion cortou tudo e pediu apenas o campo
  da forma de pagamento. O boleto é gerado no site do Banco — o sistema nunca seria a fonte da
  emissão, então cada campo era trabalho de preenchimento sem retorno.
- Evidência: migration 0054 (remoção dos 5 campos + rota `/cobranca/emitir-boleto`); prova de
  simplificação 9/9 (v0.0.248); revalidação do ciclo 12/12 com a forma de pagamento apenas.
- Regra reutilizável: **antes de modelar o ciclo de um documento, perguntar onde ele nasce.** Se
  nasce fora do sistema (banco, cartório, órgão público, portal de terceiro), registrar o
  **resultado** que interessa ao negócio — a forma de pagamento, o número do protocolo, a data do
  ato — e não os estados intermediários que ninguém no sistema controla.
- Quando aplicar: sempre que a task envolver boleto, nota fiscal, contrato assinado, protocolo de
  órgão ou qualquer artefato emitido por terceiro.
- Quando não aplicar: quando o documento é gerado **pelo próprio sistema** — aí o ciclo é dele e
  os estados intermediários são necessários (ex.: proposta e folder, que nascem e são versionados no
  Skip).
- Confiança: alta — orientação explícita do champion depois de ver o produto, com prova de remoção.
- Privacidade: sem segredo, dado pessoal ou conteúdo bruto.
