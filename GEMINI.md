# Regras do Projeto

## 1. Identidade e Comandos
- **Projeto:** [PREENCHER_NA_FASE_1]
- **Stack:** [PREENCHER_NA_FASE_1]
- **Build:** `[PREENCHER]` | **Teste pontual:** `[PREENCHER]` | **Lint:** `[PREENCHER]`

## 2. Protocolo de Economia de Tokens e Organização
1. **Fonte única de estado:** Leia sempre `@STATE.md` antes de agir e mantenha-o enxuto (< 100 linhas), atualizando *Em Andamento*, *Fila de Execução*, *Decisões Técnicas* e *Histórico Concluído*.
2. **Leitura cirúrgica:** Nunca varra o repositório inteiro. Leia apenas `@STATE.md`, `@docs/SPEC.md` e arquivos citados com `@`.
3. **Arquivos pequenos:** Mantenha arquivos de código abaixo de 250 linhas com responsabilidade única.
4. **Padrão de `README.md`:** Ao criar novos módulos ou diretórios relevantes em `src/`, gere um `README.md` enxuto (< 60 linhas) contendo apenas: *Propósito*, *Arquivos Principais*, *Contratos (Entrada/Saída)* e *Como Testar*.
5. **Saída limpa:** Mostre apenas diffs ou resumos objetivos no chat. Filtre saídas de terminal (`-q`, `--silent` ou `tail -n 20`).
