---
name: spec-tdd-flow
description: Executa tarefas do STATE.md em fatias verticais com TDD e mantém documentação enxuta.
---
Ao executar uma tarefa:
1. Leia `@STATE.md` e apenas a seção correspondente de `@docs/SPEC.md`.
2. Registre a tarefa em **Em Andamento (Foco Ativo)** no `@STATE.md`, listando arquivos alvo e subtarefas.
3. Implemente em fatias verticais curtas (TDD): escreva o teste mínimo (Red) -> escreva o código mínimo (Green) -> rode o teste pontual e valide o lint (Refactor).
4. Se criar um novo diretório/módulo relevante em `src/`, crie seu `README.md` curto (< 200 linhas) seguindo o padrão de `@GEMINI.md`.
5. Ao concluir, registre a tarefa em **Histórico Concluído (Resumo)** no `@STATE.md` (1 linha), atualize *Em Andamento* para o próximo item e recomende `/compact` ou **New Conversation** se houver troca de módulo.
