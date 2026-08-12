# Inventory Stage

## Objetivo

Construir um inventário estruturado dos artefatos identificados durante o `Discovery Stage`.

O objetivo é transformar a estrutura física dos arquivos em um catálogo técnico que possa ser utilizado pelos stages posteriores.

Este stage ainda não deve produzir documentação funcional definitiva.

## Input

```text
./knowledge/inventory/<group>/<repository-or-project>/
```

e

```text
./projetos/<group>/<repository-or-project>/
```

## Responsabilidades

Para cada projeto, identificar e registrar:

* Programas COBOL
* Copybooks
* JCLs
* Procedures
* Arquivos SQL
* Tabelas e recursos identificáveis
* Arquivos sequenciais
* VSAM
* Recursos MQ
* Transações CICS
* Programas chamados
* Referências externas
* Configurações relevantes

## Program Inventory

Cada programa identificado deve possuir uma entrada contendo:

```yaml
program:
  name:
  source:
  type: COBOL

references:
  copybooks: []
  programs-called: []
  possible-callers: []

data:
  files-read: []
  files-written: []
  tables-read: []
  tables-written: []

integration:
  mq: []
  cics: []
  external: []

execution:
  jobs: []
  transactions: []

status:
  analysis: pending
```

As informações devem ser classificadas como observadas ou ainda pendentes de confirmação.

## Dependency Index

O stage deve começar a construir um índice de dependências.

Exemplo:

```text
PROG001
├── CALL → PROG002
├── COPY → CUSTOMER-CPY
├── READ → CUSTOMER-FILE
└── EXEC SQL → CUSTOMER
```

Esse índice representa apenas relações técnicas observadas.

Não adicionar relações inferidas sem classificação.

## Output

```text
./knowledge/inventory/
```

Estrutura:

```text
knowledge/
└── inventory/
    └── <group>/
        └── <repository-or-project>/
            ├── programs.md
            ├── copybooks.md
            ├── jobs.md
            ├── data-resources.md
            ├── integrations.md
            └── dependency-index.md
```

## Confidence

Neste stage, relações devem utilizar:

* `HIGH`, quando explicitamente observadas.
* `MEDIUM`, quando identificadas através de referências indiretas.
* `LOW`, quando existe apenas evidência parcial.

## Regras

* Não interpretar intenção de negócio.
* Não atribuir significado funcional baseado apenas no nome.
* Não afirmar que uma tabela pertence a determinado domínio sem análise adicional.
* Separar relações observadas de relações inferidas.
* Manter referência à origem de cada relação.

## Completion Criteria

O stage é concluído quando os principais artefatos possuem um índice técnico navegável e os programas podem ser relacionados às suas dependências diretas.
