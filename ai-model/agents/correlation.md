# Correlation Agent

## Objetivo

Relacionar informações produzidas pelos demais agentes.

O foco deste agente é transformar descobertas isoladas em um grafo coerente.

## Responsabilidades

Correlacionar:

- Programs.
- Jobs.
- Copybooks.
- Tables.
- Files.
- Queues.
- Transactions.
- Systems.
- Domains.
- Business Rules.

## Relationship Types

```text
CALLS
EXECUTES
USES
READS
WRITES
UPDATES
DEPENDS_ON
TRIGGERS
INTEGRATES_WITH
BELONGS_TO
IMPLEMENTS
PRODUCES
CONSUMES
```

Exemplo
JOB001
  └── EXECUTES
        └── PROG001
              ├── USES → CUSTOMER-CPY
              ├── READS → CUSTOMER
              └── CALLS → PROG002
Conflitos

Se duas fontes discordarem:

CONFLICT

Não escolher silenciosamente uma versão.

Output
relationship:
  source:
  relation:
  target:
  evidence:
  confidence:
Model Requirement
profile: reasoning
tier: REASONING

Escalar para DEEP_REASONING em correlação cross-project.