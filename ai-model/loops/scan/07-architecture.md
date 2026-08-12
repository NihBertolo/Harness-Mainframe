# Architecture Stage

## Objetivo

Construir a visão arquitetural dos projetos analisados e consolidar uma visão holística do ecossistema Mainframe.

Este stage utiliza informações já processadas. Não deve realizar interpretações isoladas diretamente sem consultar o conhecimento existente.

## Input

```text
./knowledge/
```

Principalmente:

```text
inventory
structure
semantic
integrations
relationships
```

## Architecture Views

Devem ser produzidas múltiplas visões.

### System Landscape

Visão geral dos sistemas e projetos.

### Repository Landscape

Relação entre os repositórios e projetos analisados.

### Program Flow

Principais fluxos entre programas.

### Data Landscape

Relação entre programas e recursos de dados.

### Integration Landscape

Relação entre componentes internos e externos.

### Execution Landscape

Fluxos iniciados por:

* JCL
* Scheduler
* CICS
* Program Call
* Other

## Mermaid

Os diagramas devem utilizar Mermaid.

Exemplo:

```mermaid
flowchart LR

    JOB[JOB001]

    JOB --> PROG001
    PROG001 --> PROG002

    PROG001 --> DB2[(CUSTOMER)]

    PROG002 --> MQ[MQ.REQUEST]
```

Diagramas devem representar somente relações confirmadas ou explicitamente classificadas.

Relações inferidas podem utilizar identificação textual adicional.

## Output

Na raiz:

```text
./docs/
├── architecture.md
├── system-landscape.md
├── integrations.md
└── data-landscape.md
```

Por projeto:

```text
./docs/<group>/<repository-or-project>/architecture.md
```

## Regras

* Não criar uma arquitetura idealizada.
* Representar o estado identificado no código.
* Não ocultar dependências complexas.
* Separar arquitetura confirmada de hipóteses.
* Diagramas excessivamente grandes devem ser divididos por domínio, fluxo ou contexto.

## Completion Criteria

Deve existir uma visão arquitetural:

* Global
* Por projeto
* Por integração
* Por fluxo relevante
* Por recurso de dados compartilhado
