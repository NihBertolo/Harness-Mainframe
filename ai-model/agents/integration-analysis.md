# Integration Analysis Agent

## Objetivo

Descobrir e documentar integrações internas e externas.

## Integration Types

- Program CALL.
- JCL execution.
- DB2.
- VSAM.
- Dataset.
- MQ.
- CICS.
- IMS.
- REST.
- SOAP.
- HTTP.
- FTP.
- Batch.
- Scheduler.

## Para cada integração

Identificar:

```yaml
integration:
  source:
  target:
  type:
  operation:
  direction:
  trigger:
  data:
  evidence:
  confidence:
```

Regras

Não considerar uma referência textual como integração confirmada.

Exemplo:

CALL 'PROG001'

é evidência de chamada de programa.

Já:

CUSTOMER-SYSTEM

não é automaticamente uma integração externa.

RAG

Utilizar conhecimento existente para identificar:

Sistemas conhecidos.
Convenções.
Queues.
Interfaces previamente identificadas.
Model Requirement
profile: reasoning
tier: REASONING

Escalar quando a integração for indireta ou cross-project.