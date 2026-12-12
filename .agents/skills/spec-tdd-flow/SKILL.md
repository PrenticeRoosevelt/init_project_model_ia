---
name: spec-tdd-flow
description: Fase 1. Executa uma tarefa do STATE.md em fatias verticais com TDD, com a menor mudança que resolve, e mantém a documentação enxuta. Use quando STATE.md estiver em "1 - Implementação".
---
Abra a resposta com: `🔧 Procedimento: implementação em fatias com TDD — vou trabalhar na tarefa [ID] sem precisar de nada de você, salvo se eu perguntar.`

## Ao executar uma tarefa
1. Leia `STATE.md` e apenas a seção correspondente de `docs/SPEC.md`. Se a tarefa estiver vaga, tiver mais de um caminho razoável ou faltar contrato, pare e siga `AGENTS.md` seção 5.3 (brainstorming e `grill-me`, avisando o usuário) antes de codar.
2. Registre a tarefa em **Em Andamento (Foco Ativo)** no `STATE.md`, listando arquivos alvo e subtarefas.
3. Antes de escrever código, liste onde a mudança precisa chegar: chamadores, testes, configs, exports. Isso faz parte do escopo; funcionalidade extra não faz.
4. Implemente em fatias verticais curtas (TDD): teste mínimo (Red) → código mínimo (Green) → rode o teste pontual e o lint (Refactor). Mudança trivial (texto, config, renomeação) dispensa teste novo.
5. Se criar um módulo relevante em `src/`, crie seu `README.md` curto (< 200 linhas), conforme `AGENTS.md` seção 5.
6. Ao concluir, registre em **Histórico Concluído (Resumo)** (1 linha) e atualize *Em Andamento* para o próximo item.

## Simplicidade: a menor mudança completa
Adaptado da skill [ponytail](https://github.com/DietrichGebert/ponytail) (MIT). Antes de escrever código novo, pare no primeiro degrau que resolve:
1. Precisa existir? A `docs/SPEC.md` pede? Se não, não faça e cite em 1 linha o que ficou de fora.
2. Já existe no projeto (função, componente, padrão)? Reuse como o código vizinho faz.
3. A biblioteca padrão ou um recurso nativo da plataforma resolve? Use.
4. Uma dependência já instalada resolve? Use. Não adicione dependência para poucas linhas.
5. Caso contrário, escreva o mínimo que funciona.

- Sem abstração, opção, configuração ou código "para o futuro" que a SPEC não pede. Apagar vale mais que adicionar.
- Correção de bug: procure todos os chamadores da função antes de editar e corrija a causa raiz uma vez, no código compartilhado.
- Ao mover ou fundir código, mantenha a validação e o tratamento de erro.
- Atalho com limite conhecido leva um comentário: `shortcut: <limite>, <quando evoluir>`.
- **Nunca corte:** validação de entrada em fronteiras de confiança, tratamento de erro que evita perda de dados, segurança, acessibilidade, o TDD e o que a SPEC pede.

## Fechamento da resposta
1. Uma linha com o que ficou de fora ou não foi verificado, e o risco relevante.
2. Se houve troca de módulo, peça a limpeza de contexto (`AGENTS.md` seção 4).
3. Termine com `### Próximo Passo` (`AGENTS.md` seção 3).
