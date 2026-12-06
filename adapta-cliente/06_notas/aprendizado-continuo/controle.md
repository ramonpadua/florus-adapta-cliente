# Controle — aprendizado contínuo

Formato: `- <ISO-8601> · task <ID|nenhuma> · <capturado <caminho>|sem sinal reutilizável> · <detalhe curto>`

- 2026-12-06T11:23:00-03:00 · task T-F4-008 · capturado AP-2026-12-06-1123-export-com-filtro-e-roteiro-sem-rotulo (export com filtro exige contagem na fonte, não status 200; roteiro de teste precisa localizar o campo na tela — o cartão estava dentro de uma lista que rola; evidência: 81 × 44 eventos no export e duas rodadas de roteiro com o champion)
- 2026-12-06T10:30:00-03:00 · task T-F4-007 · capturado AP-2026-12-06-1030-chave-estavel-e-o-defeito-que-a-checagem-nao-via (teste que só verifica status não verifica a regra — exigir a MENSAGEM revelou que o hook nunca negava nada e o 400 vinha do índice do banco; exceção declarada precisa de chave própria; lista limpa vale para a tela inteira — evidência: RED 3/3 + TDD 24/24 + 39 propostas → 1)
- 2026-12-05T16:00:00-03:00 · task T-F4-006 · capturado AP-2026-12-05-1600-lista-fechada-do-lado-que-devia-ser-aberta (lista configurável exige procurar TODOS os lugares que copiam a lista; índice único parcial precisa excluir estados E flags de "fora de circulação"; regra de negócio num lugar só — evidência: migrations 0063/0064 + TDD 44/44 + aceite em tela "Funcionou")
- 2026-11-30T11:00:00-03:00 · task T-F4-004 · capturado AP-2026-11-30-1100-documento-nascido-fora-do-sistema (não controlar o ciclo de documento que nasce fora do sistema — registrar o resultado; evidência: migration 0054 + prova 9/9 + revalidação 12/12)
- 2026-10-23T09:05:00-03:00 · task T-F2-007 · capturado AP-2026-10-23-0905 (normalização defensiva de registros legados; evidência: reprodução root=0 + fix v0.0.151 provado na tela)
- 2026-10-23T07:05:00-03:00 · task T-F2-006 · capturado AP-2026-10-23-0705 (corrupção unicode no transporte MCP — normalizar em ASCII puro; evidência: fix v0.0.145 + provas na tela)
- 2026-10-19T18:50:00-03:00 · task T-F2-004 · capturado AP-2026-10-19-1850 (roteiro de teste pelo conteúdo real do sistema; evidência: relatório T-F2-004)
