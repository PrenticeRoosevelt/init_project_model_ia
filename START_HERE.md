# Guia Rápido de Início (Antigravity)

Ao abrir este projeto no Antigravity, siga as 3 fases abaixo:

## Fase 1: Levantamento de Requisitos (Descoberta)
Abra o chat e digite:
> `iniciar`
*(A IA vai ativar o modo condutor, usar `grill-me` para te entrevistar sobre a ideia e preencher `GEMINI.md` e `docs/SPEC.md`.)*

## Fase 2: Execução em Fatias Verticais (Código + Teste)
Após aprovar o `docs/SPEC.md`, abra uma **New Conversation** (para zerar o histórico da entrevista) e digite:
> `executar próximo passo`
*(A IA vai ler `docs/STATE.md`, implementar 1 fatia por vez com TDD e atualizar o estado.)*

## Fase 3: Renovação de Contexto (Economia de Tokens)
Sempre que a IA avisar que um bloco foi concluído em `docs/STATE.md`, abra uma **New Conversation** e digite:
> `continuar`
