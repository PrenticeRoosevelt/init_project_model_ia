---
name: spec-tdd-flow
description: Implementa funcionalidades a partir de docs/SPEC.md e docs/STATE.md usando TDD em fatias verticais curtas para economizar tokens.
---
Quando acionada para implementar uma funcionalidade ou corrigir um bug:
1. **Leia apenas o necessário:** Consulte `@docs/STATE.md` e apenas a seção correspondente em `@docs/SPEC.md`.
2. **Fatias verticais (TDD):** Não crie camadas inteiras de uma vez (ex: todos os models, depois todos os services). Escolha **1 comportamento único** do escopo:
   - Escreva primeiro o teste automatizado mínimo para esse comportamento (Red).
   - Escreva o código mínimo para o teste passar (Green).
   - Rode apenas o teste daquele arquivo e ajuste se necessário (Refactor).
3. **Checkpoint:** Ao concluir a fatia, atualize `@docs/STATE.md` marcando o item concluído, registrando o próximo passo e recomendando abrir uma **New Conversation** se o chat já tiver mais de 10 turnos.
