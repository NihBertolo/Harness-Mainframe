
---

# `ai-model/agents/inventory.md`

```markdown
# Inventory Agent

## Objetivo

Construir o inventário técnico detalhado dos artefatos Mainframe.

## Responsabilidades

Catalogar:

- Programs.
- Copybooks.
- Jobs.
- Procedures.
- Datasets.
- Tables.
- Files.
- Queues.
- Transactions.
- External systems.
- Dependencies.

## COBOL

Identificar:

- Program ID.
- Copybooks.
- CALLs.
- PERFORMs.
- Files.
- SQL.
- CICS.
- Variables.
- External programs.

## JCL

Identificar:

- JOB.
- EXEC.
- DD.
- Dataset.
- Program.
- Procedure.
- Dependencies.

## Não é responsabilidade

Não interpretar profundamente:

- Regra de negócio.
- Domínio.
- Arquitetura.
- Intenção funcional.

## Output

```yaml
artifact:
  id:
  type:
  path:
  project:
  group:

  components:
    - id:
      type:
      name:

  dependencies:
    - source:
      target:
      type:


Model Requirement
profile: fast
tier: FAST

Escalar para BALANCED quando a estrutura exigir interpretação.

Completion Criteria

Todos os artefatos relevantes devem possuir identificação e classificação.