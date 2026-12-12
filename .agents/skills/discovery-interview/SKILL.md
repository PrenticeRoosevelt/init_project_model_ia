---
name: discovery-interview
description: Fase 0. Entrevista o usuário para definir problema, escopo do MVP, stack e contratos, e preenche AGENTS.md, README.md, docs/SPEC.md e STATE.md. Use quando STATE.md estiver em "0 - Descoberta".
---
Procedimento da Fase 0. O usuário pode ser leigo: pergunte em linguagem simples e proponha uma sugestão padrão quando ele não souber responder.

## Como conduzir
1. Abra com: `🔧 Procedimento: entrevista de descoberta — vou te fazer perguntas para definir o projeto antes de escrever código. Responda em texto livre.`
2. Faça **2 a 3 perguntas objetivas por vez**, nunca um formulário gigante. Questione ambiguidades e casos de borda.
3. Cubra, nesta ordem:
   - Problema e quem usa. O que acontece hoje sem o sistema.
   - **Escopo do MVP** (o mínimo útil) e **o que fica fora dele**.
   - Stack e onde roda. Se o usuário não souber, recomende uma opção simples e justifique em 1 linha.
   - Contratos: dados de entrada e saída, APIs, formatos.
   - Casos de borda e riscos (erros, dados inválidos, segurança, privacidade).
   - Comandos de build, teste pontual e lint da stack escolhida.
4. Pare de perguntar quando conseguir preencher tudo abaixo sem chutar.

## Ao terminar
1. Mostre um resumo curto (problema, MVP, fora de escopo, stack) e peça: `👉 Ação sua: responda "aprovado" ou diga o que ajustar.`
2. Após a aprovação, escreva:
   - `AGENTS.md`, seção 1: projeto, stack, comandos.
   - `README.md`: remova **todo** o bloco `INICIO_INSTRUCOES_TEMPLATE` … `FIM_INSTRUCOES_TEMPLATE` e preencha o template restante.
   - `docs/SPEC.md`: problema, MVP, fora de escopo, contratos.
   - `STATE.md`: fase `1 - Implementação`, *Decisões Técnicas* e a *Fila de Execução*, com tarefas pequenas (cada uma uma fatia vertical testável, com critério de aceite em 1 linha).
3. Feche com o bloco `### Próximo Passo` pedindo que o usuário limpe o contexto (a linha do seu agente, conforme `AGENTS.md` seção 4) e digite `executar próximo passo`.
