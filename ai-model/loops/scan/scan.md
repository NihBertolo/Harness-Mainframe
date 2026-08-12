# Scan Loop

## Objetivo

Este arquivo define o workflow principal do Harness para análise, engenharia reversa e documentação de projetos Mainframe.

O `Scan Loop` é responsável por transformar os artefatos disponíveis em `./projetos` em conhecimento técnico e funcional estruturado, documentação padronizada e conhecimento reutilizável pelo RAG interno do Harness.

O processo deve permitir que o Harness evolua progressivamente sua compreensão sobre:

* Programas COBOL.
* Copybooks.
* JCL.
* Procedures.
* Estruturas de dados.
* DB2.
* VSAM.
* MQ.
* CICS.
* IMS.
* Integrações.
* Fluxos de execução.
* Regras de negócio.
* Domínios.
* Dependências.
* Relações entre projetos.
* Arquitetura macro do ecossistema.

O resultado do scan representa o estado identificado do sistema.

O objetivo não é propor uma nova arquitetura ou modificar o código existente.

---

# Core Principle

O fluxo deve seguir:

```text
Source
   ↓
Discovery
   ↓
Inventory
   ↓
Structural Understanding
   ↓
Semantic Understanding
   ↓
Integration Discovery
   ↓
Correlation
   ↓
Architecture Mapping
   ↓
Business Understanding
   ↓
Documentation
   ↓
Knowledge Consolidation
   ↓
Validation
   ↓
Learning & Feedback
   ↓
Report
```

Cada etapa possui responsabilidades específicas.

Uma etapa não deve assumir responsabilidades pertencentes a outra etapa sem necessidade.

---

# Source of Truth

A fonte primária do processo é:

```text
./projetos/
```

Essa pasta contém os artefatos originais utilizados durante o scan.

A estrutura esperada é:

```text
projetos/
└── <group>/
    └── <repository-or-project>/
```

Os arquivos presentes nessa estrutura devem ser tratados como imutáveis.

O Harness não deve:

* Alterar código.
* Refatorar programas.
* Renomear arquivos.
* Excluir arquivos.
* Criar artefatos dentro dos projetos analisados.

---

# Supporting Components

O `Scan Loop` utiliza os seguintes componentes:

```text
./projetos/
    ↓
Source Artifacts

Zoey
    ↓
Mainframe Reading Layer

./knowledge/
    ↓
Structured Knowledge

Internal RAG
    ↓
Reusable Context

./docs/
    ↓
Human Documentation

./ai-model/
    ↓
Agents and Model Routing
```

---

# Execution Model

O fluxo possui uma sequência principal, mas não deve ser considerado estritamente linear.

Determinadas etapas podem solicitar reprocessamento de etapas anteriores.

Exemplo:

```text
Validation
    ↓
Missing Dependency
    ↓
Correlation
    ↓
Architecture
    ↓
Validation
```

Ou:

```text
Learning & Feedback
    ↓
Contradictory Knowledge
    ↓
Semantic Analysis
    ↓
Business Analysis
    ↓
Validation
```

Portanto, o loop deve suportar retroalimentação.

---

# Stage Overview

| Stage | Name                 | Primary Objective                  |
| ----- | -------------------- | ---------------------------------- |
| 01    | Discovery            | Descobrir projetos e artefatos     |
| 02    | Inventory            | Criar inventário técnico           |
| 03    | Structural Analysis  | Entender estrutura dos artefatos   |
| 04    | Semantic Analysis    | Interpretar comportamento          |
| 05    | Integration Analysis | Identificar integrações            |
| 06    | Correlation          | Relacionar informações             |
| 07    | Architecture         | Construir visão arquitetural       |
| 08    | Business Analysis    | Identificar regras e domínios      |
| 09    | Documentation        | Gerar documentação padronizada     |
| 10    | Knowledge            | Consolidar conhecimento            |
| 11    | Validation           | Validar resultados                 |
| 12    | Learning & Feedback  | Alimentar e evoluir o Internal RAG |
| 13    | Report               | Consolidar resultados do scan      |

---

# 01 Discovery

Arquivo:

```text
01-discovery.md
```

## Objetivo

Descobrir a estrutura dos projetos disponíveis.

## Input

```text
./projetos/
```

## Responsabilidades

* Identificar grupos.
* Identificar projetos.
* Mapear diretórios.
* Classificar tipos de arquivos.
* Identificar tecnologias.
* Identificar possíveis artefatos Mainframe.
* Identificar arquivos desconhecidos.
* Identificar possíveis fontes externas.

## Output

```text
./knowledge/inventory/
```

## Completion Condition

Todos os projetos disponíveis devem possuir um inventário inicial.

---

# 02 Inventory

Arquivo:

```text
02-inventory.md
```

## Objetivo

Transformar a descoberta inicial em um catálogo técnico estruturado.

## Input

```text
./projetos/
./knowledge/inventory/
```

## Responsabilidades

Catalogar:

* COBOL.
* Copybooks.
* JCL.
* PROC.
* SQL.
* Tabelas.
* Arquivos.
* Queues.
* Transações.
* Programas.
* Dependências técnicas.

## Output

```text
./knowledge/inventory/
```

## Completion Condition

Os principais artefatos devem possuir identificação e classificação.

---

# 03 Structural Analysis

Arquivo:

```text
03-structural-analysis.md
```

## Objetivo

Entender a estrutura interna dos artefatos.

## Responsabilidades

Para programas COBOL:

* Divisions.
* Sections.
* Paragraphs.
* Variables.
* Conditions.
* PERFORM.
* CALL.
* COPY.
* EXEC SQL.
* EXEC CICS.
* File operations.

Para JCL:

* JOB.
* STEP.
* EXEC.
* DD.
* Dataset.
* Program.

Para Copybooks:

* Estruturas.
* Campos.
* Reutilização.

## Output

```text
./knowledge/structure/
```

## Completion Condition

Os principais componentes devem possuir uma representação estrutural.

---

# 04 Semantic Analysis

Arquivo:

```text
04-semantic-analysis.md
```

## Objetivo

Interpretar o comportamento dos componentes analisados.

## Perguntas

* O que este programa faz?
* Quais são suas entradas?
* Quais decisões toma?
* Quais saídas produz?
* Quais fluxos executa?
* Quais condições alteram seu comportamento?

## Output

```text
./knowledge/semantic/
```

## Important Rule

A análise semântica deve utilizar o Internal RAG como contexto adicional quando disponível.

A ordem de prioridade é:

```text
1. Source Code
2. Direct Evidence
3. Project Knowledge
4. Group Knowledge
5. Global Knowledge
6. Pattern Knowledge
```

O RAG não substitui a evidência encontrada no código.

## Completion Condition

Cada componente relevante deve possuir uma interpretação funcional classificada por confiança.

---

# 05 Integration Analysis

Arquivo:

```text
05-integration-analysis.md
```

## Objetivo

Identificar integrações internas e externas.

## Integration Types

* Program Call.
* DB2.
* VSAM.
* Sequential File.
* MQ.
* CICS.
* IMS.
* HTTP.
* SOAP.
* REST.
* FTP.
* Dataset.
* Scheduler.
* Other.

## Output

```text
./knowledge/integrations/
```

## Completion Condition

As integrações identificadas devem possuir:

* Origem.
* Destino.
* Tipo.
* Mecanismo.
* Operação.
* Evidência.
* Confiança.

---

# 06 Correlation

Arquivo:

```text
06-correlation.md
```

## Objetivo

Correlacionar descobertas produzidas por diferentes análises.

O foco deixa de ser o arquivo individual e passa a ser o relacionamento entre componentes.

## Relationships

Exemplos:

```text
Program
    ↓ CALLS
Program

Program
    ↓ READS
Table

Job
    ↓ EXECUTES
Program

Program
    ↓ USES
Copybook
```

## Output

```text
./knowledge/relationships/
```

## Completion Condition

As principais relações entre componentes devem estar identificadas e possuir evidência.

---

# 07 Architecture

Arquivo:

```text
07-architecture.md
```

## Objetivo

Construir a visão arquitetural dos projetos e do ecossistema.

## Views

Devem ser produzidas quando aplicáveis:

* System Landscape.
* Repository Landscape.
* Program Flow.
* Data Landscape.
* Integration Landscape.
* Execution Landscape.

## Output

```text
./docs/architecture.md
./docs/system-landscape.md
./docs/integrations.md
./docs/data-landscape.md
```

Além das arquiteturas específicas de cada projeto.

## Diagram Format

Utilizar Mermaid.

## Completion Condition

Deve existir uma visão arquitetural global e visões específicas quando necessárias.

---

# 08 Business Analysis

Arquivo:

```text
08-business-analysis.md
```

## Objetivo

Identificar conhecimento de negócio presente no código.

## Responsibilities

* Extrair regras de negócio.
* Identificar conceitos.
* Construir glossário.
* Identificar capacidades.
* Identificar domínios.
* Relacionar regras com programas.
* Relacionar regras com dados.

## Output

```text
./knowledge/business-rules/
./knowledge/domains/
./knowledge/glossary/
```

## Completion Condition

As regras e conceitos identificados devem possuir evidência e classificação de confiança.

---

# 09 Documentation

Arquivo:

```text
09-documentation.md
```

## Objetivo

Transformar o conhecimento consolidado em documentação padronizada para consumo humano.

## Output Structure

```text
docs/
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
        ├── programs/
        ├── copybooks/
        ├── jobs/
        └── rules/
```

## Important Principle

A estrutura de `./docs/` deve espelhar:

```text
./projetos/<group>/<repository-or-project>
```

## Completion Condition

Todos os projetos analisados devem possuir documentação navegável e padronizada.

---

# 10 Knowledge

Arquivo:

```text
10-knowledge.md
```

## Objetivo

Consolidar o conhecimento produzido pelo scan.

O conhecimento deve ser estruturado para consumo por agentes.

## Knowledge Categories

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

## Completion Condition

O conhecimento deve permitir responder perguntas sobre impacto, dependências, fluxos e integrações sem necessidade de reprocessar todos os arquivos.

---

# 11 Validation

Arquivo:

```text
11-validation.md
```

## Objetivo

Validar o conhecimento e a documentação produzidos.

## Validation Scope

* Evidence Validation.
* Dependency Validation.
* Integration Validation.
* Business Rule Validation.
* Architecture Validation.
* Documentation Consistency.
* Confidence Validation.

## Possible Results

```text
PASS
PASS_WITH_WARNINGS
FAIL
REVIEW_REQUIRED
```

## Validation Issues

```text
UNSUPPORTED_CLAIM
MISSING_EVIDENCE
CONTRADICTORY_INFORMATION
MISSING_DEPENDENCY
INVALID_RELATIONSHIP
INCOMPLETE_DOCUMENTATION
CONFIDENCE_MISMATCH
OUTDATED_INFORMATION
```

## Feedback Routes

Dependendo do problema, a validação pode solicitar retorno para:

```text
MISSING_ARTIFACT
    → Discovery

MISSING_STRUCTURE
    → Structural Analysis

INCORRECT_SEMANTICS
    → Semantic Analysis

MISSING_INTEGRATION
    → Integration Analysis

MISSING_RELATIONSHIP
    → Correlation

ARCHITECTURE_INCONSISTENCY
    → Architecture

BUSINESS_RULE_CONFLICT
    → Business Analysis
```

## Completion Condition

Não devem existir problemas críticos não resolvidos ou não explicitamente registrados.

---

# 12 Learning & Feedback

Arquivo:

```text
12-learning-feedback.md
```

## Objetivo

Promover conhecimento validado para o Internal RAG e utilizar novas evidências para reforçar, corrigir ou revisar conhecimento existente.

Este stage fecha o ciclo de aprendizagem.

## Flow

```text
Validated Knowledge
        ↓
Knowledge Curation
        ↓
Deduplication
        ↓
Conflict Detection
        ↓
Knowledge Promotion
        ↓
Internal RAG Update
        ↓
Feedback Registration
```

## Knowledge Scope

O conhecimento deve ser classificado como:

```text
LOCAL
GROUP
GLOBAL
PATTERN
```

## Knowledge Maturity

```text
CANDIDATE
    ↓
VALIDATED
    ↓
REUSABLE
    ↓
ESTABLISHED
```

Estados adicionais:

```text
REVIEW_REQUIRED
DEPRECATED
```

## Positive Feedback

Novas evidências que confirmam conhecimento existente devem reforçar:

* Confidence.
* Evidence Coverage.
* Usage Statistics.
* Reusability.

## Negative Feedback

Contradições devem resultar em:

```text
REVIEW_REQUIRED
```

O conhecimento não deve ser sobrescrito automaticamente.

## RAG Retrieval

Nos scans seguintes:

```text
New Artifact
    ↓
Context Extraction
    ↓
RAG Retrieval
    ↓
Relevant Knowledge
    ↓
Source Analysis
    ↓
Validation
    ↓
Feedback
```

## Completion Condition

Somente conhecimento validado e elegível deve ser promovido para as camadas compartilhadas do Internal RAG.

---

# 13 Report

Arquivo:

```text
13-report.md
```

## Objetivo

Produzir a visão consolidada do scan.

## Metrics

O relatório deve apresentar:

* Projects Discovered.
* Projects Analyzed.
* Artifacts Discovered.
* Artifacts Analyzed.
* COBOL Programs.
* Programs Documented.
* Copybooks.
* Jobs.
* Business Rules Identified.
* Integrations Identified.
* Relationships Identified.
* Cross Project Relationships.
* Documentation Coverage.
* Evidence Coverage.
* Validation Issues.
* Knowledge Promoted.
* Knowledge Reinforced.
* Knowledge Conflicts.

## Output

Global:

```text
./docs/scan-report.md
```

Por projeto:

```text
./docs/<group>/<repository-or-project>/scan-report.md
```

Learning:

```text
./docs/learning-report.md
```

## Completion Condition

O scan é considerado concluído quando todos os stages obrigatórios foram processados e os resultados, lacunas e níveis de confiança foram registrados.

---

# Complete Execution Flow

```text
┌──────────────────────────────────────────────────────┐
│                    SOURCE PROJECTS                   │
│                     ./projetos                       │
└──────────────────────────┬───────────────────────────┘
                           │
                           ▼
                    01 DISCOVERY
                           │
                           ▼
                    02 INVENTORY
                           │
                           ▼
               03 STRUCTURAL ANALYSIS
                           │
                           │◀──────── Internal RAG Context
                           ▼
                04 SEMANTIC ANALYSIS
                           │
                           ▼
              05 INTEGRATION ANALYSIS
                           │
                           ▼
                   06 CORRELATION
                           │
                           ▼
                   07 ARCHITECTURE
                           │
                           ▼
                 08 BUSINESS ANALYSIS
                           │
                           ▼
                  09 DOCUMENTATION
                           │
                           ▼
                    10 KNOWLEDGE
                           │
                           ▼
                    11 VALIDATION
                           │
              ┌────────────┴────────────┐
              │                         │
              │ Issues                  │ Validated
              ▼                         ▼
        Previous Stages        12 LEARNING & FEEDBACK
                                        │
                                        ▼
                                  INTERNAL RAG
                                        │
                                        ▼
                                    13 REPORT
```

---

# Feedback Loop

O Harness não deve considerar o processo concluído após o `Report`.

O resultado do scan deve melhorar os próximos scans.

```text
                         ┌──────────────────┐
                         │   Internal RAG   │
                         └────────┬─────────┘
                                  │
                                  ▼
                           New Scan Context
                                  │
                                  ▼
                              SCAN LOOP
                                  │
                                  ▼
                              VALIDATION
                                  │
                       ┌──────────┴──────────┐
                       ▼                     ▼
                   CONFIRMS              CONTRADICTS
                       │                     │
                       ▼                     ▼
                    Reinforce          Review Required
                       │                     │
                       └──────────┬──────────┘
                                  ▼
                           LEARNING & FEEDBACK
                                  │
                                  ▼
                             INTERNAL RAG
```

---

# Stage Execution Rules

## Source First

Nenhuma informação recuperada do RAG possui prioridade sobre evidência direta encontrada na fonte.

```text
Source Code
    >
Direct Evidence
    >
Project Knowledge
    >
Group Knowledge
    >
Global Knowledge
    >
Pattern Knowledge
```

---

## Evidence First

Afirmações relevantes devem possuir evidência.

---

## No Hallucinated Knowledge

Conhecimento não confirmado não deve ser promovido automaticamente para o Internal RAG compartilhado.

---

## Fact and Inference Separation

O Harness deve diferenciar:

```text
FACT
STRONGLY_INFERRED
WEAKLY_INFERRED
UNKNOWN
```

---

## Immutable Source

`./projetos/` é somente leitura.

---

## Documentation Is Not Knowledge

`docs/` é otimizado para humanos.

`knowledge/` é otimizado para agentes e recuperação estruturada.

---

## RAG Is Context, Not Truth

O Internal RAG auxilia o processo de interpretação.

Ele não substitui:

* Código fonte.
* Evidência direta.
* Validação.

---

# Retry Strategy

Um stage pode ser reexecutado quando:

* Novas evidências forem encontradas.
* Existirem conflitos.
* A validação identificar inconsistências.
* O conhecimento recuperado for contradito.
* Novos projetos relacionados forem adicionados.
* O usuário solicitar novo scan.

O reprocessamento deve ser preferencialmente incremental.

Exemplo:

```text
New Repository
      ↓
Discovery
      ↓
Analysis
      ↓
Correlation with Existing Knowledge
      ↓
Architecture Update
      ↓
Validation
      ↓
RAG Feedback
```

Não é necessário executar novamente todo o ecossistema quando apenas um conjunto isolado de artefatos foi alterado.

---

# Final State

Ao término do `Scan Loop`, o Harness deve possuir:

```text
projetos/
    ↓
Original Source

knowledge/
    ↓
Structured Project Knowledge

docs/
    ↓
Human Documentation

Internal RAG
    ↓
Reusable Validated Knowledge

scan-report.md
    ↓
Coverage and Quality

learning-report.md
    ↓
Knowledge Evolution
```

O resultado final deve permitir que futuros agentes, incluindo os agentes de `spec`, `dev` e `qa`, utilizem o conhecimento adquirido para compreender o sistema existente antes de propor ou implementar mudanças.

O `Scan Loop` representa, portanto, a camada de descoberta e entendimento do Harness.

A evolução posterior para SDD deve utilizar o conhecimento produzido pelo scan como contexto de entrada, mantendo a separação entre:

```text
docs/
    =
AS-IS

spec/
    =
TO-BE
```
