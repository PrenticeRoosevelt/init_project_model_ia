<!-- INICIO_INSTRUCOES_TEMPLATE -->
# `init_project_model_ia` — Template de Projeto Guiado por IA (Spec-Driven + TDD + Economia de Tokens)

> [!IMPORTANT]
> **Instrução de início de projeto (leia antes de começar):**
> Todo este bloco (de `<!-- INICIO_INSTRUCOES_TEMPLATE -->` até `<!-- FIM_INSTRUCOES_TEMPLATE -->`) explica como usar este repositório modelo. **Ao iniciar o seu projeto real, remova completamente esta seção** e preencha apenas o template de `README.md` logo abaixo.
> Se você usar o comando `iniciar` no chat com a IA, ela já está instruída a substituir este bloco automaticamente durante a Fase 0.

## O que é este modelo?

O **`init_project_model_ia`** é um template base para iniciar projetos de software com apoio de agentes de IA, evitando *"vibe coding"* desorganizado e desperdício de contexto/tokens. Funciona com **Claude Code**, **Codex** e **Antigravity (`agy`) / Gemini**.

**Você não precisa saber usar skills, comandos ou o fluxo.** A IA conduz: avisa quando está usando um procedimento e, no fim de toda resposta, diz exatamente o que você deve digitar ou fazer em seguida (bloco `### Próximo Passo`).

Ele combina cinco pilares:
1. **Descoberta antes do código (Fase 0):** brainstorming e entrevista estruturada (`grill-me`) esclarecem escopo, bordas e o que fica fora do MVP antes de gerar código.
2. **Especificação e memória viva (`docs/SPEC.md` + `STATE.md`):** estado, decisões e fila de tarefas ficam em Markdown enxuto, permitindo retomar em conversas limpas sem reenviar histórico longo.
3. **Execução em fatias verticais com TDD (Fase 1):** cada tarefa segue `Red → Green → Refactor`, com a menor mudança que resolve (sem abstrações ou dependências desnecessárias).
4. **Mapa do projeto:** um mapa mental (`docs/MAPA.html`) mostra o projeto de relance, sem instalar nada nem enviar dados a terceiros.
5. **Guia na tela:** a sessão orienta o usuário o tempo todo, sem exigir conhecimento do fluxo.

## Estrutura do Template

| Arquivo / Pasta | Papel no fluxo |
| :--- | :--- |
| [`AGENTS.md`](AGENTS.md) | **Fonte única de regras** para os três agentes: identidade do projeto, papel de Condutor, guia na tela e economia de tokens. |
| [`CLAUDE.md`](CLAUDE.md) | Aponta o Claude Code para `AGENTS.md` (ele só lê `AGENTS.md` quando não há `CLAUDE.md`). |
| [`GEMINI.md`](GEMINI.md) | Aponta o Antigravity/Gemini para `AGENTS.md`. |
| [`START_HERE.md`](START_HERE.md) | Resumo rápido para iniciar e conduzir o projeto no chat. |
| [`STATE.md`](STATE.md) | Memória viva: fase atual, foco ativo, fila de execução, decisões e histórico. |
| [`docs/SPEC.md`](docs/SPEC.md) | Especificação técnica, escopo do MVP, fora de escopo e contratos. |
| [`.agents/skills/discovery-interview/SKILL.md`](.agents/skills/discovery-interview/SKILL.md) | Procedimento da Fase 0: usa `grill-me` (recomendada) e tem roteiro próprio se ela não estiver instalada. |
| [`.agents/skills/spec-tdd-flow/SKILL.md`](.agents/skills/spec-tdd-flow/SKILL.md) | Procedimento da Fase 1 (fatias verticais, TDD e simplicidade). |
| [`.agents/skills/idea-brainstorm/SKILL.md`](.agents/skills/idea-brainstorm/SKILL.md) | Brainstorming nativo: entende o objetivo, traz ideias e alternativas e abre caminho para o `grill-me`. A IA aciona sozinha. |
| [`.agents/skills/project-map/SKILL.md`](.agents/skills/project-map/SKILL.md) | Gera `docs/MAPA.html`, mapa mental interativo do projeto que abre offline no navegador. A IA aciona sozinha, ou quando você pedir "mapa". |
| [`.github/TESTE_DO_TEMPLATE.md`](.github/TESTE_DO_TEMPLATE.md) | Roteiro para quem edita o template testar o fluxo nos três agentes. |
| `.gitignore`, `.geminiignore`, `.antigravityignore` | Evitam versionar ou ler builds, dependências e segredos. |

Os procedimentos ficam em `.agents/skills/`. Antigravity e Codex os reconhecem como skills; o Claude Code não procura essa pasta, então `AGENTS.md` manda a IA ler o arquivo diretamente. Para você, não muda nada.

## Como usar este modelo em um novo projeto

### 1. Crie seu projeto a partir do template
Clique em **Use this template** no GitHub (ou clone e reinicialize o repositório):

```bash
git clone https://github.com/PrenticeRoosevelt/init_project_model_ia.git meu-projeto
cd meu-projeto
rm -rf .git && git init
```

### 2. Abra a pasta no agente de sua preferência
Claude Code, Codex ou Antigravity.

**(Recomendado) Instale a skill `grill-me`** uma vez. Ela faz a entrevista crítica que evita dar voltas no mesmo problema e esclarece a tarefa; a IA a aciona sozinha, você nunca precisa chamá-la:

```bash
npx skills add mattpocock/skills --skill grill-me -g
```

> Sem ela, a IA avisa em 1 linha e conduz a entrevista por conta própria, com o roteiro de [`discovery-interview`](.agents/skills/discovery-interview/SKILL.md).

### 3. Inicie a Fase 0 (Descoberta)
Digite no chat:

```text
iniciar
```

A IA entrevista você (com `grill-me`, sem você pedir) para definir problema, stack, escopo do MVP e contratos. Depois de você aprovar, ela preenche [`AGENTS.md`](AGENTS.md), [`docs/SPEC.md`](docs/SPEC.md), [`STATE.md`](STATE.md) e este `README.md` (já removendo estas instruções).

### 4. Execute a Fase 1 (Implementação com TDD)
A IA vai pedir que você comece uma conversa limpa e dirá o comando certo para o seu agente. Em seguida, digite:

```text
executar próximo passo
```

Ela lê `STATE.md` e `docs/SPEC.md`, implementa um item da *Fila de Execução* por vez com TDD e atualiza o progresso.

### 5. Mantenha o contexto leve
Ao mudar de módulo ou quando a conversa ficar longa, a IA salva o ponto de retomada em `STATE.md` e avisa o que fazer:

| Agente | Contexto limpo |
| :--- | :--- |
| Claude Code | `/clear` (ou `/compact`) |
| Codex | `/new` (ou `/compact`) |
| Antigravity | **New Conversation** |

Depois, digite `continuar`.

## Créditos
- As regras de simplicidade da Fase 1 são adaptadas da skill [ponytail](https://github.com/DietrichGebert/ponytail) (licença MIT).
- O brainstorming é inspirado na skill `brainstorming` do projeto [superpowers](https://github.com/obra/superpowers).

---
<!-- FIM_INSTRUCOES_TEMPLATE -->

# [NOME_DO_PROJETO]

> [Resumo técnico de 1 a 2 linhas explicando o que o sistema faz e qual problema resolve.]

## Arquitetura e Mapa de Pastas
- `src/core/` — Regras de negócio puras (sem dependência de framework/I/O)
- `src/services/` — Integrações externas, banco de dados e filas
- `src/api/` — Rotas, controllers, CLI ou interfaces de entrada
- `docs/SPEC.md` — Especificação técnica e contratos de dados
- `STATE.md` — Memória viva do projeto, foco ativo, fila de tarefas e histórico

## Pré-requisitos e Setup
- **Runtime / Stack:** [Ex: Node 22 / Python 3.12 / Go 1.23 / Godot 4]
- **Variáveis de Ambiente:** Copie `.env.example` para `.env` e preencha as chaves obrigatórias.

```bash
# Instalação
[COMANDO_INSTALACAO]

# Execução local
[COMANDO_RUN]

# Testes e Lint
[COMANDO_TESTE]
```

## Convenções para IAs e Contribuidores
- Todo módulo relevante em `src/` deve conter um `README.md` curto (< 200 linhas) descrevendo: **Propósito**, **Arquivos Principais**, **Contratos (Entrada/Saída)** e **Como Testar**.
- Consulte `STATE.md` antes de iniciar qualquer alteração para manter continuidade e evitar retrabalho.
- As regras para agentes de IA estão em `AGENTS.md` (fonte única).
