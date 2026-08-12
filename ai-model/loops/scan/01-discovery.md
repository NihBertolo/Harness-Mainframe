# Discovery Stage

## Objetivo

Realizar a descoberta inicial dos projetos disponíveis em `./projetos`.

Este stage tem como responsabilidade identificar a estrutura dos projetos, os tipos de artefatos existentes, as tecnologias utilizadas e as possíveis fontes disponíveis para análise.

Neste momento, o objetivo não é interpretar profundamente regras de negócio ou comportamento dos programas.

O foco é responder:

* Quais projetos estão disponíveis?
* Qual é a estrutura de cada projeto?
* Quais tipos de arquivos existem?
* Quais tecnologias e componentes podem ser identificados?
* Quais diretórios representam código fonte, copybooks, jobs, procedures, scripts ou outros artefatos?
* Existem referências a outros projetos?
* Existem arquivos que precisam ser lidos através do Zoey?

## Input

```text
./projetos/
```

A estrutura deve seguir o padrão:

```text
./projetos/<group>/<repository-or-project>
```

## Responsabilidades

O agente deve:

1. Percorrer todos os grupos disponíveis.
2. Identificar todos os projetos dentro de cada grupo.
3. Mapear a estrutura de diretórios.
4. Classificar os arquivos encontrados.
5. Identificar tecnologias e padrões presentes.
6. Detectar artefatos potencialmente relacionados ao ecossistema Mainframe.
7. Identificar arquivos que não podem ser interpretados diretamente.
8. Registrar possíveis dependências externas identificadas superficialmente.
9. Não realizar inferências de negócio neste stage.

## Artifact Types

O agente deve tentar classificar arquivos e diretórios em categorias como:

* COBOL
* Copybook
* JCL
* PROC
* SQL
* DB2
* CICS
* IMS
* MQ
* VSAM
* Scheduler
* Configuration
* Documentation
* Script
* Unknown

Novas categorias podem ser adicionadas quando identificadas.

## Output

O resultado deve ser armazenado em:

```text
./knowledge/inventory/
```

Estrutura esperada:

```text
knowledge/
└── inventory/
    └── <group>/
        └── <repository-or-project>/
            ├── project-inventory.md
            └── artifact-index.md
```

## project-inventory.md

Deve conter:

```markdown
# Project Inventory

## Project

Nome do projeto.

## Group

Grupo ao qual o projeto pertence.

## Source Location

Caminho relativo dentro de `./projetos`.

## Detected Technologies

Tecnologias identificadas.

## Artifact Summary

Quantidade aproximada de cada tipo de artefato.

| Type | Count |
|---|---:|
| COBOL | |
| Copybook | |
| JCL | |
| PROC | |
| SQL | |
| Other | |

## Directory Structure

Estrutura relevante do projeto.

## Initial Observations

Observações objetivas identificadas durante a descoberta.

## Unknown Artifacts

Arquivos ou formatos cuja finalidade não pôde ser identificada.
```

## Regras

* Não modificar arquivos em `./projetos`.
* Não inventar tecnologias.
* Não inferir domínio de negócio.
* Não concluir funcionalidades baseado apenas no nome de arquivos.
* Registrar incertezas explicitamente.
* Artefatos desconhecidos devem permanecer classificados como `Unknown`.
* Todas as informações devem possuir referência ao arquivo ou diretório de origem.

## Completion Criteria

Este stage é considerado concluído quando:

* Todos os projetos foram identificados.
* Todos os diretórios relevantes foram catalogados.
* Os principais tipos de artefatos foram classificados.
* Existe um inventário inicial para cada projeto.
* Não houve alteração em `./projetos`.
