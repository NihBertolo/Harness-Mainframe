# Correlation Stage

## Objetivo

Correlacionar informações produzidas pelos stages anteriores para construir relações que não são visíveis através da análise isolada de um único arquivo.

Este stage representa a transição entre análise local e compreensão sistêmica.

## Input

```text
./knowledge/inventory/
./knowledge/structure/
./knowledge/semantic/
./knowledge/integrations/
```

## Correlation Scope

O agente deve correlacionar:

```text
Programs
↕
Copybooks
↕
Jobs
↕
Data Resources
↕
Integrations
↕
Repositories
↕
Business Concepts
```

## Examples

### Shared Data

Quando múltiplos programas acessam o mesmo recurso:

```text
PROG001 ─┐
         ├── READ → CUSTOMER
PROG900 ─┘
```

Registrar a relação compartilhada.

### Execution Chain

```text
JOB001
   |
   v
PROG001
   |
   v
PROG002
   |
   v
MQ.REQUEST
```

### Cross Repository

Identificar relações entre projetos diferentes quando houver evidência.

```text
repository-a/PROG001
          |
          v
repository-b/PROG900
```

## Correlation Rules

Uma correlação deve possuir:

* Source
* Target
* Relationship
* Evidence
* Confidence

Exemplo:

```yaml
relationship:
  source: PROG001
  type: CALLS
  target: PROG002

evidence:
  - PROG001.cbl

confidence: HIGH
```

## Cross Evidence

Inferências mais complexas podem utilizar múltiplas fontes.

Exemplo:

```text
JOB001
+
PROG001
+
PROG002
+
Shared Copybook
+
Shared DB2 Table
```

Nesse caso, registrar todas as evidências utilizadas.

## Output

```text
./knowledge/relationships/
```

Estrutura:

```text
knowledge/
└── relationships/
    ├── calls/
    ├── data-access/
    ├── execution/
    ├── integrations/
    └── cross-project/
```

## Regras

* Não criar relações apenas por similaridade de nomes.
* Relações entre projetos exigem evidência.
* Uma tabela compartilhada não significa automaticamente que dois sistemas pertencem ao mesmo domínio.
* Uma dependência indireta deve ser identificada como indireta.

## Completion Criteria

O ecossistema deve possuir uma representação navegável de relações técnicas e funcionais identificadas.
