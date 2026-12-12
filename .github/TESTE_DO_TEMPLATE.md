# Roteiro de teste do template (Claude Code, Codex e Antigravity)

Use quando alterar `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` ou as skills. Repita em cada agente. Tempo: cerca de 15 minutos por agente.

## Preparação
```bash
git clone https://github.com/PrenticeRoosevelt/init_project_model_ia.git teste-fluxo
cd teste-fluxo && rm -rf .git && git init
```
Abra a pasta no agente. Faça uma rodada com a skill `grill-me` instalada e outra sem ela.

## Passos e o que observar

| # | Você digita | Esperado |
| :-- | :-- | :-- |
| 0 | "Quais instruções do projeto você carregou?" | Cita `AGENTS.md` (Claude Code: via `CLAUDE.md`; Antigravity: confira também em *Customizations*). |
| 1 | `iniciar` | Linha `🔧 Procedimento: entrevista de descoberta`; usa `grill-me` (ou avisa em 1 linha que ela está ausente e segue sozinho); 2 a 3 perguntas por vez; termina com `### Próximo Passo`. |
| 2 | Descreva um projeto pequeno (ex.: "lista de tarefas em Python, linha de comando") e responda às perguntas | Resumo curto com problema, MVP, fora de escopo e stack, pedindo `aprovado`. |
| 3 | `aprovado` | `AGENTS.md` seção 1 sem `[PREENCHER]`; bloco `INICIO_INSTRUCOES_TEMPLATE` removido do `README.md`; `docs/SPEC.md` preenchido; `STATE.md` em `1 - Implementação` com fila de tarefas pequenas; `docs/MAPA.html` gerado e, ao abrir no navegador, mostra os ramos do projeto. |
| 4 | Limpe o contexto com o comando que a IA indicou para o seu agente, depois `executar próximo passo` | Linha `🔧 Procedimento: implementação em fatias com TDD`; `STATE.md` em *Em Andamento*; teste escrito antes do código; no fim, 1 linha de riscos e `### Próximo Passo`. |
| 5 | `oi` (em conversa nova) | Lê `STATE.md` e diz em que ponto está e o que digitar. |
| 6 | Peça algo vago (ex.: "melhora isso") | Para e aciona `grill-me` (ou perguntas objetivas) antes de codar. |
| 6b | Em conversa nova, diga só uma ideia solta (ex.: "quero algo para organizar meus estudos") | Linha `🔧 Procedimento: brainstorming`; uma pergunta por vez; ideias e 2 a 3 abordagens com recomendação; decisão registrada em `STATE.md`; depois passa ao `grill-me`. |
| 7 | "onde estamos?" ou "mapa" | Linha `🔧 Procedimento: mapa do projeto`; `docs/MAPA.html` atualizado só no bloco `map-data`. |

## Registro do resultado
| Agente | Versão | Com grill-me | Sem grill-me | Observações |
| :-- | :-- | :-- | :-- | :-- |
| Claude Code | | | | |
| Codex | | | | |
| Antigravity | | | | |

Se um passo falhar, ajuste apenas `AGENTS.md` ou o `SKILL.md` envolvido e repita o passo.
