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
