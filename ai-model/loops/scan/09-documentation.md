# Documentation Stage

## Objetivo

Transformar o conhecimento consolidado em documentação técnica e funcional padronizada.

A documentação deve representar o estado atual identificado do sistema.

`docs/` representa o conhecimento voltado para consumo humano.

Não utilizar este stage para armazenar dados intermediários do processo.

## Input

```text
./knowledge/
```

## Output Structure

A estrutura deve espelhar `./projetos`.

```text
./docs/
├── architecture.md
├── system-landscape.md
├── integrations.md
├── business-domains.md
│
└── <group>/
    └── <repository-or-project>/
        ├── README.md
        ├── architecture.md
        ├── business-domain.md
        ├── integrations.md
        ├── data.md
        ├── execution.md
        ├── dependencies.md
        │
        ├── programs/
        ├── copybooks/
        ├── jobs/
        └── rules/
```

## Project README

Cada projeto deve possuir:

```markdown
# Project Name

## Overview

## Functional Purpose

## Business Domain

## Main Components

## Entry Points

## Main Integrations

## Data Resources

## Execution Context

## Architecture Summary

## Known Dependencies

## Documentation Confidence
```

## Program Documentation

Cada programa deve possuir documentação contendo:

* Overview
* Functional Responsibility
* Business Domain
* Inputs
* Outputs
* Variables
* Processing Flow
* Called Programs
* Callers
* Copybooks
* Data Access
* Integrations
* Business Rules
* Error Handling
* Evidence
* Confidence

## Writing Rules

A documentação deve:

* Ser objetiva.
* Diferenciar fato e inferência.
* Não repetir informações sem necessidade.
* Manter consistência entre projetos.
* Utilizar tabelas para informações estruturadas.
* Utilizar Mermaid para fluxos relevantes.
* Referenciar evidências quando necessário.

## Unknown Information

Quando não for possível determinar algo:

```markdown
Não foi possível determinar com segurança a partir dos artefatos analisados.
```

Não preencher lacunas com hipóteses apresentadas como fatos.

## Completion Criteria

Todos os projetos analisados devem possuir documentação padronizada e navegável.
