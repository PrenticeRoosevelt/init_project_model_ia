<!-- INICIO_INSTRUCOES_TEMPLATE -->
# `init_project_model_ia` — Template de Projeto Guiado por IA (Spec-Driven + TDD + Economia de Tokens)

> [!IMPORTANT]
> **Instrução de início de projeto (leia antes de começar):**
> Todo este bloco (de `<!-- INICIO_INSTRUCOES_TEMPLATE -->` até `<!-- FIM_INSTRUCOES_TEMPLATE -->`) explica como usar este repositório modelo. **Ao iniciar o seu projeto real, remova completamente esta seção** e preencha apenas o template de `README.md` logo abaixo.
> Se você usar o comando `iniciar` no chat com a IA, ela já está instruída a substituir este bloco automaticamente durante a Fase 0.

## O que é este modelo?

O **`init_project_model_ia`** é um template base para iniciar projetos de software com apoio de agentes de IA (como **Antigravity / `agy`**, **Gemini CLI**, **Codex** e **Claude Code**), evitando *"vibe coding"* desorganizado e desperdício de contexto/tokens.

Ele combina três pilares:
1. **Descoberta antes do código (Fase 0):** uma entrevista estruturada (`grill-me`) esclarece escopo, bordas e o que fica fora do MVP antes de gerar código.
2. **Especificação e memória viva (`docs/SPEC.md` + `STATE.md`):** o estado atual, decisões técnicas e fila de tarefas ficam persistidos em Markdown enxuto, permitindo retomar em chats limpos sem reenviar histórico longo.
3. **Execução em fatias verticais com TDD (Fase 1):** cada tarefa é implementada no ciclo `Red → Green → Refactor` com leitura cirúrgica e documentação modular curta.

## Estrutura do Template

| Arquivo / Pasta | Papel no fluxo |
| :--- | :--- |
| [`START_HERE.md`](START_HERE.md) | Resumo rápido dos comandos para iniciar e conduzir o projeto no chat. |
| [`STATE.md`](STATE.md) | Memória viva do projeto: fase atual, foco ativo, fila de execução, decisões técnicas e histórico. |
| [`docs/SPEC.md`](docs/SPEC.md) | Especificação técnica, escopo do MVP, fora de escopo e contratos de dados/APIs. |
| [`GEMINI.md`](GEMINI.md) | Identidade do projeto, comandos de build/teste/lint e protocolo de economia de tokens. |
| [`.agents/rules/conductor.md`](.agents/rules/conductor.md) | Regra `always_on` que transforma a IA em um Condutor Técnico passo a passo. |
| [`.agents/rules/token-economy.md`](.agents/rules/token-economy.md) | Regra `always_on` de leitura cirúrgica, validação de contratos e logs enxutos. |
| [`.agents/skills/spec-tdd-flow/SKILL.md`](.agents/skills/spec-tdd-flow/SKILL.md) | Skill de implementação em fatias verticais com TDD na Fase 1. |
| `.gitignore`, `.geminiignore`, `.antigravityignore` | Padrões para evitar leitura/versionamento de builds, dependências e segredos. |

## Como usar este modelo em um novo projeto

### 1. Crie seu projeto a partir do template
Clique em **Use this template** no GitHub (ou clone e reinicialize o repositório):

```bash
git clone https://github.com/PrenticeRoosevelt/init_project_model_ia.git meu-projeto
cd meu-projeto
rm -rf .git && git init
```

### 2. (Opcional recomendado) Instale a skill `grill-me`
Se ainda não tiver a skill global `grill-me` instalada:

```bash
npx skills add mattpocock/skills --skill grill-me -g
```

> Caso não esteja instalada, a regra [`conductor.md`](.agents/rules/conductor.md) possui um fallback automático para conduzir a entrevista crítica diretamente.

### 3. Inicie a Fase 0 (Descoberta)
Abra o projeto no **Antigravity (`agy`)** ou em outro agente compatível e digite no chat:

```text
iniciar
```

A IA vai entrevistar você para definir o problema, stack, escopo do MVP e contratos, e preencherá automaticamente [`GEMINI.md`](GEMINI.md), [`docs/SPEC.md`](docs/SPEC.md), [`STATE.md`](STATE.md) e este `README.md` (já removendo estas instruções do template).

### 4. Execute a Fase 1 (Implementação com TDD)
Após aprovar a especificação inicial, abra uma **New Conversation** (para começar com contexto limpo) e digite:

```text
executar próximo passo
```

A IA lerá `STATE.md` e `docs/SPEC.md`, implementará um item da `Fila de Execução` por vez com TDD e atualizará o progresso ao concluir.

### 5. Mantenha o contexto leve entre módulos
Sempre que mudar de módulo/assunto ou a conversa ficar longa, aceite a recomendação de rodar `/compact` ou abrir uma **New Conversation** — o [`STATE.md`](STATE.md) preserva o ponto exato de retomada.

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
- Consulte `@STATE.md` antes de iniciar qualquer alteração para manter continuidade e evitar retrabalho.
