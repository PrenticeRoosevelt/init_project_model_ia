---
name: idea-brainstorm
description: Explora a ideia antes de decidir: entende o objetivo real, traz alternativas e ideias novas e leva o usuário a escolher um caminho, preparando o grill-me. Use quando o objetivo estiver vago, o usuário tiver só uma ideia, pedir sugestões ("o que você acha?", "não sei como fazer") ou houver mais de um caminho razoável.
---
Complementa o `grill-me`, não o substitui. O brainstorming **abre** (descobre e amplia as possibilidades); o `grill-me` **fecha** (testa o que foi escolhido e aperta as lacunas).

## Quando usar e quando pular
- **Use:** ideia solta, objetivo vago, mais de um caminho razoável, ou o usuário pede ideias e sugestões.
- **Pule:** tarefa clara com contrato em `docs/SPEC.md`, mudança pequena, ou o usuário já trouxe a decisão. Nesses casos vá direto ao `grill-me` (se houver lacunas) ou ao código.
- Não pergunte "posso fazer um brainstorming?". Aplique e avise.

## Como conduzir
1. Abra com: `🔧 Procedimento: brainstorming — vamos entender o que você quer e explorar caminhos antes de decidir. São poucas perguntas, uma por vez.`
2. **Olhe antes de perguntar.** Na Fase 1, leia `STATE.md`, a seção pertinente de `docs/SPEC.md` e os arquivos citados. Não pergunte o que já está lá.
3. **Entenda o porquê.** Uma pergunta por vez, em texto livre, só as que mudam o que será construído. Comece pelo resultado que o usuário quer ver quando estiver pronto e para quem. Se ele travar, ofereça 2 ou 3 exemplos de resposta.
4. **Devolva o entendimento.** A cada 2 ou 3 respostas, resuma em até 5 linhas e pergunte "é isso?".
5. **Traga ideias que ele talvez não tenha considerado** (2 ou 3, em 1 a 2 linhas cada):
   - a versão mais simples que ainda cumpre o objetivo;
   - algo que já existe (ferramenta, biblioteca, recurso nativo) no lugar de construir;
   - o que dá para cortar sem perder o objetivo.
6. **Mostre as abordagens** numa mensagem própria: 2 ou 3 caminhos, cada um com vantagem e custo/risco, e uma recomendação marcada ("Recomendo X porque..."). Peça: `👉 Ação sua: escolha 1, 2 ou 3 (ou descreva outra).`
7. **Registre.** Depois da escolha, anote 1 a 3 linhas em `STATE.md`, seção *Decisões Técnicas*: objetivo, abordagem escolhida e o que ficou de fora. Na Fase 0, isso alimenta `docs/SPEC.md`.
8. **Passe para o `grill-me`** se ainda houver pontos em aberto, casos de borda ou riscos. Senão, siga o fluxo.

## Limites
- No máximo cerca de 5 trocas. Se o usuário girar em círculos, resuma o que já está decidido, proponha uma opção e peça só "sim" ou ajuste.
- Nenhum código antes de a abordagem ser escolhida, salvo um protótipo descartável que o usuário aceitou.
- Erros comuns: perguntar o que já está nos arquivos; fazer 3 perguntas juntas; listar 6 opções; apresentar alternativas sem recomendação; esquecer de registrar a decisão.

Termine com o bloco `### Próximo Passo` (`AGENTS.md` seção 3).

Inspirada na skill `brainstorming` do projeto [superpowers](https://github.com/obra/superpowers).
