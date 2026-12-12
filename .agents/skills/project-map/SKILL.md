---
name: project-map
description: Gera ou atualiza docs/MAPA.html, um mapa mental interativo do projeto que abre offline no navegador. Use ao fim da Fase 0, quando o escopo da SPEC mudar, quando o usuário parecer perdido ("onde estamos?") ou pedir mapa, mapa mental ou visão geral.
---
Substitui o uso de conectores externos: o mapa é um arquivo local, sem serviço de terceiros e sem instalar nada.

## Quando acionar (você decide, o usuário não precisa pedir)
- Ao fim da Fase 0, depois de preencher `docs/SPEC.md` e `STATE.md`.
- Quando o escopo mudar de forma relevante (MVP, fora de escopo, contratos ou fila).
- Quando o usuário parecer perdido ou perguntar "onde estamos?", "me mostra o projeto", "mapa".
- Quando o usuário pedir expandir um tópico: adicione só os filhos dele.

Não gere a cada resposta nem quando nada mudou: custa tokens.

## Procedimento
1. Abra com: `🔧 Procedimento: mapa do projeto — vou atualizar o arquivo docs/MAPA.html com a visão geral do projeto.`
2. Leia `STATE.md`, `docs/SPEC.md` e a seção 1 de `AGENTS.md`. Nada além disso.
3. Monte o outline, um item por linha no formato `- Rótulo :: nota de uma frase`, com 2 espaços de recuo por nível. A primeira linha é `# Título do projeto`.
   - 4 a 7 ramos, cada um com 2 a 5 filhos. Rótulos de 1 a 5 palavras. Uma nota útil em todo nó, inclusive nos ramos.
   - Ramos padrão: Problema e público, MVP, Fora de escopo, Stack e comandos, Contratos de dados, Fila de execução (prefixe `✓` concluído, `▶` em andamento, `○` pendente), Riscos e decisões.
   - Use os termos e números do usuário. Sem segredos, senhas ou chaves: o arquivo vai para o repositório.
   - Não escreva a sequência de fechamento de script no texto.
4. Escreva o arquivo:
   - Se `docs/MAPA.html` **não existe**: copie `.agents/skills/project-map/template.html` para `docs/MAPA.html`.
   - Substitua **somente** o conteúdo entre `<script type="text/plain" id="map-data">` e o `</script>` seguinte pelo seu outline. Não altere o resto do arquivo.
5. Feche com uma linha e o bloco padrão:
   `👉 Ação sua (opcional): abra o arquivo docs/MAPA.html no navegador (duplo clique). Clique num tópico para ler a nota, no + / − para recolher ou expandir, e use a busca para achar algo.`
   Depois, `### Próximo Passo` como em `AGENTS.md` seção 3.
