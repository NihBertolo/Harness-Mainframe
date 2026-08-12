# Knowledge Stage

## Objetivo

Consolidar o conhecimento extraído durante o scan em uma base reutilizável por agentes futuros.

A pasta `knowledge/` não deve ser apenas uma cópia da documentação.

Ela deve representar fatos, relações, conceitos e evidências de forma estruturada e reutilizável.

## Knowledge Model

O conhecimento deve ser organizado em:

```text
knowledge/
├── inventory/
├── structure/
├── semantic/
├── integrations/
├── relationships/
├── architecture/
├── domains/
├── business-rules/
├── glossary/
├── entities/
└── validation/
```

## Entity Types

Sempre que possível, representar:

* Program
* Copybook
* Job
* Procedure
* Table
* File
* Queue
* Transaction
* Domain
* Business Rule
* Integration
* Repository

## Relationships

Relações devem utilizar verbos consistentes:

```text
CALLS
CALLED_BY
READS
WRITES
UPDATES
INSERTS
DELETES
USES
EXECUTES
TRIGGERS
PUBLISHES
CONSUMES
DEPENDS_ON
BELONGS_TO
```

## Knowledge Requirements

Cada conhecimento relevante deve possuir:

```yaml
id:

type:

source:

attributes:

relationships:

evidence:

confidence:

last-updated:
```

## Deduplication

Antes de criar uma nova entrada, verificar se o conhecimento já existe.

Exemplo:

Uma tabela compartilhada por diversos programas deve possuir uma representação única.

Os relacionamentos devem apontar para essa entidade.

## Conflict Detection

Quando existirem informações conflitantes:

```text
status: CONFLICT
```

Registrar:

* Informações conflitantes
* Fontes
* Evidências
* Impacto
* Necessidade de revisão

Não escolher arbitrariamente uma interpretação.

## Output

```text
./knowledge/
```

## Completion Criteria

A base deve permitir que agentes futuros respondam perguntas como:

* Quais programas utilizam determinada tabela?
* Quem chama determinado programa?
* Quais fluxos dependem de determinada queue?
* Quais regras estão associadas a determinado domínio?
* Quais projetos participam de determinado fluxo?
* Quais componentes podem ser impactados por uma alteração?

Sem necessidade de realizar novamente o scan completo do código.
