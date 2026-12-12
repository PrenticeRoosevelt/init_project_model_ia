---
name: discovery-interview
description: Fase 0. Conduz a entrevista de descoberta (com a skill grill-me) e preenche AGENTS.md, README.md, docs/SPEC.md e STATE.md. Use quando STATE.md estiver em "0 - Descoberta".
---
Procedimento da Fase 0. O usuário pode ser leigo: pergunte em linguagem simples e proponha uma sugestão padrão quando ele não souber responder.

## 1. Entrevista
Abra com: `🔧 Procedimento: entrevista de descoberta (grill-me) — vou te fazer perguntas para definir o projeto antes de escrever código. Responda em texto livre.`

- **Ideia solta** (o usuário não consegue dizer o problema e o MVP em duas frases): comece pelo procedimento `.agents/skills/idea-brainstorm/SKILL.md` e só depois use o `grill-me`. Se o objetivo já está claro, vá direto à entrevista abaixo.
- **Skill `grill-me` disponível:** use-a você mesmo (o usuário não precisa pedir). Ela conduz a entrevista até o projeto ficar claro.
- **Skill ausente:** avise em 1 linha que ela pode ser ativada em *Customizations* (Antigravity) ou instalada com `npx skills add mattpocock/skills --skill grill-me -g`, marcando como `👉 Ação sua (opcional)`. Sem esperar resposta, conduza você mesmo uma entrevista crítica: 2 a 3 perguntas objetivas por vez, questionando ambiguidades, casos de borda e o que fica fora do MVP.

Sem `grill-me` ou com ele, a entrevista precisa cobrir:
- Problema e quem usa. O que acontece hoje sem o sistema.
- **Escopo do MVP** (o mínimo útil) e **o que fica fora dele**.
- Stack e onde roda. Se o usuário não souber, recomende uma opção simples e justifique em 1 linha.
- Contratos: dados de entrada e saída, APIs, formatos.
- Casos de borda e riscos (erros, dados inválidos, segurança, privacidade).
- Comandos de build, teste pontual e lint da stack escolhida.

Pare de perguntar quando conseguir preencher tudo abaixo sem chutar. Se o usuário repetir o mesmo ponto sem avançar, resuma o que já está decidido, proponha uma opção e peça só um "sim" ou "ajuste".

## 2. Ao terminar
1. Mostre um resumo curto (problema, MVP, fora de escopo, stack) e peça: `👉 Ação sua: responda "aprovado" ou diga o que ajustar.`2. Após a aprovação, escreva:
   - `AGENTS.md`, seção 1: projeto, stack, comandos.
   - `README.md`: remova **todo** o bloco `INICIO_INSTRUCOES_TEMPLATE` … `FIM_INSTRUCOES_TEMPLATE` e preencha o template restante.
   - `docs/SPEC.md`: problema, MVP, fora de escopo, contratos.
   - `STATE.md`: fase `1 - Implementação`, *Decisões Técnicas* e a *Fila de Execução*, com tarefas pequenas (cada uma uma fatia vertical testável, com critério de aceite em 1 linha).
3. Gere o mapa do projeto seguindo `.agents/skills/project-map/SKILL.md` (`docs/MAPA.html`), sem o usuário pedir.
4. Feche com o bloco `### Próximo Passo` pedindo que o usuário limpe o contexto (a linha do seu agente, conforme `AGENTS.md` seção 4) e digite `executar próximo passo`.
