# Harness Scan

> Documento normativo e autoritativo do Harness para descoberta, análise,
> documentação, validação e aprendizagem sobre sistemas Mainframe.

---

## Table of Contents

### Core Concepts
- [1. Purpose](#1-purpose)
- [2. Core Principles](#2-core-principles)
  - [2.1 Evidence First](#21-evidence-first)
  - [2.2 Source of Truth](#22-source-of-truth)
  - [2.3 No Silent Inference](#23-no-silent-inference)
  - [2.4 No Hallucinated Architecture](#24-no-hallucinated-architecture)
  - [2.5 No Silent Conflict Resolution](#25-no-silent-conflict-resolution)
  - [2.6 Documentation Must Reflect Knowledge](#26-documentation-must-reflect-knowledge)
  - [2.7 Model Independence](#27-model-independence)
  - [2.8 Cost-Aware AI](#28-cost-aware-ai)

### Structure & Organization
- [3. Repository Structure](#3-repository-structure)
- [4. projetos](#4-projetos)
- [5. Zoey](#5-zoey)
- [6. docs](#6-docs)
- [7. Global Architecture](#7-global-architecture)
- [8. spec](#8-spec)

### Knowledge Management
- [9. Knowledge Layer](#9-knowledge-layer)
  - [9.1 LOCAL](#91-local)
  - [9.2 GROUP](#92-group)
  - [9.3 GLOBAL](#93-global)
  - [9.4 PATTERN](#94-pattern)
- [10. Knowledge Lifecycle](#10-knowledge-lifecycle)
- [11. Knowledge Promotion](#11-knowledge-promotion)
- [12. Knowledge Evidence](#12-knowledge-evidence)
- [13. Confidence](#13-confidence)
- [14. Knowledge Conflicts](#14-knowledge-conflicts)

### RAG & Learning
- [15. Internal RAG](#15-internal-rag)
- [16. RAG Feedback Loop](#16-rag-feedback-loop)
- [17. RAG Learning](#17-rag-learning)

### Agents
- [18. Agents](#18-agents)
- [19. Agent Contract](#19-agent-contract)
- [20. Discovery Agent](#20-discovery-agent)
- [21. Inventory Agent](#21-inventory-agent)
- [22. Structural Analysis Agent](#22-structural-analysis-agent)
- [23. Semantic Analysis Agent](#23-semantic-analysis-agent)
- [24. Integration Analysis Agent](#24-integration-analysis-agent)
- [25. Correlation Agent](#25-correlation-agent)
- [26. Architecture Agent](#26-architecture-agent)
- [27. Business Analysis Agent](#27-business-analysis-agent)
- [28. Documentation Agent](#28-documentation-agent)
- [29. Knowledge Agent](#29-knowledge-agent)
- [30. Validator Agent](#30-validator-agent)
- [31. Learning Feedback Agent](#31-learning-feedback-agent)
- [32. Report Agent](#32-report-agent)
- [33. Future SDD Agents](#33-future-sdd-agents)

### Model Management
- [34. Model Tiers](#34-model-tiers)
- [35. FAST](#35-fast)
- [36. BALANCED](#36-balanced)
- [37. REASONING](#37-reasoning)
- [38. DEEP_REASONING](#38-deep_reasoning)
- [39. SPECIALIZED](#39-specialized)
- [40. Model Routing](#40-model-routing)
- [41. Complexity](#41-complexity)
- [42. Risk](#42-risk)
- [43. Scan Routing Matrix](#43-scan-routing-matrix)
- [44. Model Escalation](#44-model-escalation)
- [45. Retry](#45-retry)
- [46. Fallback](#46-fallback)
- [47. Routing Decision](#47-routing-decision)
- [48. Model Feedback](#48-model-feedback)

### Scan Execution Pipeline
- [49. Scan Loop](#49-scan-loop)
- [50. Stage: INIT](#50-stage-init)
- [51. Stage: DISCOVERY](#51-stage-discovery)
- [52. Stage: INVENTORY](#52-stage-inventory)
- [53. Stage: STRUCTURAL_ANALYSIS](#53-stage-structural_analysis)
- [54. Stage: SEMANTIC_ANALYSIS](#54-stage-semantic_analysis)
- [55. Stage: INTEGRATION_ANALYSIS](#55-stage-integration_analysis)
- [56. Stage: BUSINESS_ANALYSIS](#56-stage-business_analysis)
- [57. Stage: CORRELATION](#57-stage-correlation)
- [58. Stage: ARCHITECTURE](#58-stage-architecture)
- [59. Stage: KNOWLEDGE_CONSOLIDATION](#59-stage-knowledge_consolidation)
- [60. Stage: DOCUMENTATION](#60-stage-documentation)
- [61. Stage: VALIDATION](#61-stage-validation)
- [62. Stage: LEARNING_FEEDBACK](#62-stage-learning_feedback)
- [63. Stage: REPORT](#63-stage-report)
- [64. Stage: FINALIZE](#64-stage-finalize)

### Scan State Management
- [65. Scan State](#65-scan-state)
- [66. Failure Handling](#66-failure-handling)
- [67. Unknown Handling](#67-unknown-handling)
- [68. Human Review](#68-human-review)

### Documentation Standards
- [69. Documentation Standard](#69-documentation-standard)
- [70. Program Documentation Standard](#70-program-documentation-standard)
- [71. Architecture Documentation Standard](#71-architecture-documentation-standard)
- [72. Integration Documentation Standard](#72-integration-documentation-standard)
- [73. Business Rule Documentation Standard](#73-business-rule-documentation-standard)
- [74. Variable Documentation](#74-variable-documentation)

### Architecture & Design
- [75. Architecture Placement](#75-architecture-placement)
- [76. Macro Architecture Correlation](#76-macro-architecture-correlation)
- [77. Execution Graph](#77-execution-graph)
- [78. Dependency Graph](#78-dependency-graph)

### System Design Principles
- [79. Agent Isolation](#79-agent-isolation)
- [80. Parallelization](#80-parallelization)
- [81. Stage Completion](#81-stage-completion)
- [82. Confidence Gate](#82-confidence-gate)
- [83. Quality Gate](#83-quality-gate)
- [84. Idempotency](#84-idempotency)
- [85. Incremental Scan](#85-incremental-scan)
- [86. Knowledge Reuse](#86-knowledge-reuse)
- [87. RAG Staleness](#87-rag-staleness)
- [88. Security](#88-security)
- [89. Source Preservation](#89-source-preservation)
- [90. Reproducibility](#90-reproducibility)
- [91. Auditability](#91-auditability)
- [92. Final Scan Contract](#92-final-scan-contract)
- [93. Complete Scan Loop](#93-complete-scan-loop)
- [94. Feedback Loop](#94-feedback-loop)
- [95. Fundamental Architecture Rule](#95-fundamental-architecture-rule)
- [96. Single Source of Truth](#96-single-source-of-truth)
- [97. End State](#97-end-state)

---

# 1. Purpose

O Harness Scan tem como objetivo analisar sistemas Mainframe legados,
especialmente ambientes COBOL, JCL, Copybooks, DB2, VSAM, CICS, MQ e demais
artefatos relacionados, transformando código fonte e artefatos técnicos em:

- Inventário técnico.
- Entendimento estrutural.
- Entendimento semântico.
- Regras de negócio.
- Domínios de negócio.
- Integrações.
- Dependências.
- Fluxos de execução.
- Visão arquitetural.
- Documentação padronizada.
- Base de conhecimento reutilizável.
- Conhecimento para o Internal RAG.
- Evidências e níveis de confiança.
- Identificação de lacunas e conflitos.

O Scan deve ser capaz de responder não apenas:

> "O que este programa faz?"

mas também:

> "Onde este programa está inserido no ecossistema?"

> "Quem o executa?"

> "Quem ele chama?"

> "Quais dados lê ou altera?"

> "Com quais sistemas se integra?"

> "Qual domínio de negócio ele representa?"

> "Quais regras de negócio estão implementadas?"

> "Qual impacto ele possui na macro arquitetura?"

---

# 2. Core Principles

## 2.1 Evidence First

Toda conclusão relevante deve possuir evidência.

Uma conclusão sem evidência deve ser classificada como:

```text
INFERENCE

ou:

HYPOTHESIS

Nunca como:

FACT
```

## 2.2 Source of Truth

Durante o Scan, a hierarquia de confiabilidade é:

Source Code
    ↓
Explicit Configuration
    ↓
Execution Artifacts
    ↓
Validated Knowledge
    ↓
Previous Documentation
    ↓
Model Inference

O código fonte e os artefatos analisados possuem prioridade sobre
documentação anterior quando houver conflito.

## 2.3 No Silent Inference

O Harness nunca deve transformar uma inferência em fato silenciosamente.

Toda informação deve ser classificada como:

FACT
INFERENCE
HYPOTHESIS
UNKNOWN
CONFLICT
## 2.4 No Hallucinated Architecture

O Harness não pode criar:

Sistemas.
APIs.
Databases.
Queues.
Jobs.
Programas.
Domínios.
Integrações.

sem evidência suficiente.

## 2.5 No Silent Conflict Resolution

Quando duas fontes apresentarem informações conflitantes:

CONFLICT

deve ser registrado.

O Harness não deve escolher silenciosamente uma das versões.

## 2.6 Documentation Must Reflect Knowledge

A documentação final deve ser produzida a partir do conhecimento consolidado
e validado.

O agente de documentação não deve reinventar a análise diretamente a partir
do código sempre que existir Knowledge Layer consolidado.

## 2.7 Model Independence

Agentes não podem possuir modelos hardcoded.

Agentes solicitam:

capability
profile
complexity
risk

O Model Router seleciona o modelo.

## 2.8 Cost-Aware AI

O maior modelo disponível não deve ser utilizado automaticamente.

O Harness deve utilizar:

o menor modelo capaz de realizar a tarefa
com qualidade suficiente.

## 3. Repository Structure

A estrutura física esperada é:

.
├── harness_scan.md
│
├── projetos/
│   └── <group>/
│       └── <repoOrProject>/
│
├── docs/
│   ├── architecture.md
│   ├── integrations.md
│   ├── system-landscape.md
│   ├── scan-report.md
│   └── <group>/
│       └── <repoOrProject>/
│
├── spec/
│
├── knowledge/
│   ├── local/
│   ├── group/
│   ├── global/
│   ├── patterns/
│   ├── business-rules/
│   ├── domains/
│   ├── integrations/
│   ├── architecture/
│   ├── glossary/
│   └── candidates/
│
└── ai-model/
    └── ...

4. projetos

A pasta:

./projetos/

é destinada exclusivamente aos artefatos que serão analisados.

Pode conter:

Repositories clonados.
Arquivos Mainframe.
Código COBOL.
JCL.
Copybooks.
SQL.
Configurações.
Arquivos relacionados ao sistema.

O Harness não deve modificar os arquivos fonte durante o Scan.

5. Zoey

O Zoey é o mecanismo oficial para leitura e interpretação dos arquivos
Mainframe disponibilizados no projeto.

O fluxo é:

projetos/
    ↓
Zoey
    ↓
Agent Analysis

O Harness deve utilizar o Zoey como mecanismo de leitura quando aplicável.

Nenhum agente deve assumir que um arquivo foi interpretado corretamente
sem receber uma representação válida do conteúdo.

6. docs

A pasta docs contém somente documentação produzida pelo Harness.

A estrutura deve espelhar a estrutura de projetos.

Exemplo:

projetos/
└── banking/
    └── recovery-system/

docs/
└── banking/
    └── recovery-system/

Isso permite relacionamento determinístico:

projetos/<group>/<repoOrProject>
            ↕
docs/<group>/<repoOrProject>
7. Global Architecture

Na raiz de docs devem existir visões macro:

docs/
├── architecture.md
├── system-landscape.md
├── integrations.md
└── scan-report.md

Esses documentos representam a visão consolidada do ecossistema.

Devem utilizar Mermaid sempre que uma representação gráfica contribuir para
o entendimento.

Tipos preferenciais:

flowchart
sequenceDiagram
graph
8. spec

A pasta:

./spec/

é reservada para a evolução futura para SDD.

Durante o Scan ela não deve ser utilizada para armazenar documentação
descritiva AS-IS.

A separação é:

docs/
    AS-IS

spec/
    TO-BE
9. Knowledge Layer

O knowledge/ representa o conhecimento estruturado extraído pelo Harness.

Ele possui quatro níveis principais:

LOCAL
GROUP
GLOBAL
PATTERN
9.1 LOCAL

Conhecimento específico de um projeto.

Exemplo:

knowledge/local/<group>/<repoOrProject>/

Contém:

Programs.
Jobs.
Copybooks.
Rules.
Integrations.
Dependencies.
Data.
Flows.
9.2 GROUP

Conhecimento compartilhado entre projetos de um mesmo grupo.

Exemplo:

knowledge/group/<group>/

Pode conter:

Sistemas compartilhados.
Convenções.
Integrações.
Domínios.
Regras comuns.
Dependências entre projetos.
9.3 GLOBAL

Conhecimento válido para todo o ecossistema.

Exemplo:

knowledge/global/

Somente conhecimento validado pode ser promovido para GLOBAL.

9.4 PATTERN

Conhecimento generalizado.

Exemplos:

Padrões COBOL.
Padrões JCL.
Padrões de integração.
Padrões arquiteturais.
Convenções de nomenclatura.
Padrões recorrentes de negócio.
10. Knowledge Lifecycle

Todo conhecimento segue:

CANDIDATE
    ↓
VALIDATED
    ↓
REUSABLE
    ↓
ESTABLISHED
CANDIDATE

Informação recém-descoberta.

Pode conter:

FACT
INFERENCE
HYPOTHESIS

Ainda não deve ser considerada conhecimento global.

VALIDATED

Informação confirmada por evidência ou validação independente.

REUSABLE

Conhecimento confirmado e útil para outros scans.

ESTABLISHED

Conhecimento consolidado e confiável para utilização global.

11. Knowledge Promotion

Promoção de conhecimento:

Local Discovery
      ↓
Local Candidate
      ↓
Validation
      ↓
Reusable Knowledge
      ↓
Cross Project Validation
      ↓
Global / Pattern

Conhecimento não deve ser promovido apenas porque apareceu várias vezes.

A repetição não substitui validação.

12. Knowledge Evidence

Cada conhecimento relevante deve possuir:

knowledge:
  id:
  type:
  scope:
  statement:
  evidence:
    - source:
      location:
      artifact:
  confidence:
  status:
13. Confidence

Níveis permitidos:

HIGH
MEDIUM
LOW
UNKNOWN
HIGH

Existe evidência direta e inequívoca.

MEDIUM

Existe evidência suficiente, mas parte da conclusão depende de correlação.

LOW

Existe indício, mas não existe evidência suficiente para confirmação.

UNKNOWN

Não existem evidências suficientes.

14. Knowledge Conflicts

Conflitos devem ser armazenados explicitamente.

Exemplo:

conflict:
  id:
  subject:
  source-a:
  source-b:
  status: REVIEW_REQUIRED

Nunca sobrescrever automaticamente conhecimento anterior.

15. Internal RAG

O Internal RAG é utilizado para:

Recuperar conhecimento existente.
Acelerar análise.
Identificar padrões.
Correlacionar projetos.
Evitar análise redundante.
Detectar inconsistências.
Apoiar agentes.

O RAG não substitui a fonte primária.

A regra é:

RAG = contexto
Source = evidência
16. RAG Feedback Loop

Todo Scan deve retroalimentar o Internal RAG.

Fluxo:

Scan
 ↓
New Knowledge
 ↓
Validation
 ↓
Deduplication
 ↓
Conflict Detection
 ↓
Knowledge Promotion
 ↓
Internal RAG
 ↓
Future Scan
17. RAG Learning

O Harness deve aprender com:

Novos programas.
Novas integrações.
Novos padrões.
Regras validadas.
Correções.
Conflitos.
Feedback de validação.
Conhecimento reutilizado com sucesso.

O Harness não deve aprender automaticamente de uma informação não validada.

18. Agents

Os agentes são especializados.

Nenhum agente deve assumir responsabilidades de outro agente sem necessidade.

Agentes do Scan:

Discovery Agent
Inventory Agent
Structural Analysis Agent
Semantic Analysis Agent
Integration Analysis Agent
Correlation Agent
Architecture Agent
Business Analysis Agent
Documentation Agent
Knowledge Agent
Validator Agent
Learning Feedback Agent
Report Agent

Agentes futuros:

Spec Agent
Dev Agent
QA Agent
19. Agent Contract

Todo agente deve possuir:

Objective
Responsibilities
Inputs
Outputs
Rules
Evidence Requirements
Knowledge Usage
Model Requirements
Completion Criteria
20. Discovery Agent
Objective

Descobrir e classificar os artefatos disponíveis.

Responsibilities
Identificar projetos.
Identificar grupos.
Identificar repositories.
Identificar arquivos.
Classificar extensões.
Identificar COBOL.
Identificar JCL.
Identificar Copybooks.
Identificar SQL.
Identificar configurações.
Identificar formatos desconhecidos.
Restrictions

Não deve:

Interpretar regras de negócio.
Inferir arquitetura.
Produzir documentação final.
Model
FAST
21. Inventory Agent
Objective

Construir inventário técnico detalhado.

Responsibilities

Identificar:

Programs
Copybooks
Jobs
Procedures
Datasets
Tables
Files
Queues
Transactions
External Systems
Dependencies
Model
FAST

Escalar para BALANCED quando houver interpretação estrutural complexa.

22. Structural Analysis Agent
Objective

Interpretar a estrutura interna dos artefatos.

COBOL

Identificar:

IDENTIFICATION DIVISION
ENVIRONMENT DIVISION
DATA DIVISION
PROCEDURE DIVISION
Sections
Paragraphs
Variables
Working Storage
Linkage
Files
COPY
CALL
PERFORM
GO TO
Conditions
EVALUATE
SQL
CICS
Copybooks

Identificar:

PIC
OCCURS
REDEFINES
Levels
Fields
Structures
Model
REASONING

Escalar para DEEP_REASONING quando necessário.

23. Semantic Analysis Agent
Objective

Interpretar o comportamento funcional.

Responder:

What
Why
Input
Output
Decision
Data
Dependencies
Flow
Evidence

Toda conclusão importante deve apontar para evidência.

Classification
FACT
INFERENCE
HYPOTHESIS
UNKNOWN
Model
REASONING
24. Integration Analysis Agent
Objective

Descobrir integrações internas e externas.

Integration Types
CALL
JCL
DB2
VSAM
MQ
CICS
IMS
REST
SOAP
HTTP
FTP
BATCH
SCHEDULER
DATASET
Output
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
Model
REASONING
25. Correlation Agent
Objective

Transformar descobertas individuais em grafo sistêmico.

Relationships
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
Conflict

Conflitos não devem ser resolvidos silenciosamente.

Model
REASONING

Escalar para DEEP_REASONING em correlação cross-project.

26. Architecture Agent
Objective

Construir a macro arquitetura.

Levels
PROJECT
GROUP
GLOBAL
Identify
Systems
Domains
Programs
Jobs
Databases
Queues
Flows
Integrations
Dependencies
Output
docs/architecture.md
docs/system-landscape.md
docs/integrations.md
Mermaid

Utilizar Mermaid sempre que aplicável.

Model
REASONING

Escalar para:

DEEP_REASONING

em arquitetura cross-project complexa.

27. Business Analysis Agent
Objective

Extrair regras de negócio e conceitos de domínio.

Identify
Business Rules
Business Concepts
Domains
Capabilities
Policies
Indicators
Statuses
Classifications
Calculations
Eligibility
State Transitions
Classification
EXPLICIT_RULE
DERIVED_RULE
POSSIBLE_RULE
UNKNOWN
Rule

Nunca assumir o significado de códigos ou abreviações sem evidência.

Model
REASONING
28. Documentation Agent
Objective

Gerar documentação padronizada.

Input Priority
Validated Knowledge
      ↓
Correlated Knowledge
      ↓
Source Evidence
Project Structure
docs/<group>/<repoOrProject>/
Documents

Quando aplicável:

README.md
architecture.md
business-domain.md
integrations.md
data.md
execution.md
dependencies.md
programs/
copybooks/
jobs/
rules/
Program Documentation

Deve conter:

Purpose
Inputs
Outputs
Variables
Processing Flow
Dependencies
Integrations
Business Rules
Called Programs
Copybooks
Data Access
Evidence
Confidence
Model
BALANCED

Escalar para REASONING quando necessário.

29. Knowledge Agent
Objective

Consolidar conhecimento.

Responsibilities
Normalization
Deduplication
Classification
Relationship
Indexing
Entity Extraction
Evidence Consolidation
Knowledge Types
ENTITY
RELATIONSHIP
BUSINESS_RULE
DOMAIN
INTEGRATION
ARCHITECTURE
PATTERN
GLOSSARY
STRUCTURE
SEMANTIC
Model
BALANCED

Escalar para REASONING em conflitos.

30. Validator Agent
Objective

Validar independentemente os resultados.

Validate
Evidence
Relationships
Rules
Integrations
Architecture
Documentation
Confidence
Consistency
Completeness
Results
PASS
PASS_WITH_WARNINGS
FAIL
REVIEW_REQUIRED
Issues
UNSUPPORTED_CLAIM
MISSING_EVIDENCE
CONTRADICTION
INVALID_RELATIONSHIP
MISSING_DEPENDENCY
LOW_CONFIDENCE
INCOMPLETE_ANALYSIS
Independence

O Validator não deve simplesmente repetir a conclusão do agente anterior.

Sempre que possível:

different model
or
different provider
or
different reasoning configuration
Model
REASONING
31. Learning Feedback Agent
Objective

Retroalimentar o Internal RAG.

Responsibilities
New Knowledge
Knowledge Promotion
Deduplication
Conflict Detection
Pattern Detection
Confidence Reinforcement
Knowledge Deprecation
Feedback
Model
REASONING

Escalar para DEEP_REASONING em conflitos de conhecimento estabelecido.

32. Report Agent
Objective

Produzir visão consolidada do Scan.

Metrics
Projects
Programs
Copybooks
Jobs
Integrations
Relationships
Business Rules
Domains
Documentation Coverage
Validation Coverage
Confidence
Knowledge Promotion
Conflicts
Unknowns
Output
docs/scan-report.md
docs/learning-report.md
Model
BALANCED
33. Future SDD Agents
Spec Agent

Transforma AS-IS em especificações TO-BE.

Input:

docs/
knowledge/

Output:

spec/

Model:

REASONING
Dev Agent

Implementa mudanças definidas pela Spec.

Input:

spec/
knowledge/
docs/

Model:

REASONING
QA Agent

Valida implementação contra:

Spec
Knowledge
Documentation
Source

Model:

REASONING
34. Model Tiers

O Harness possui:

FAST
BALANCED
REASONING
DEEP_REASONING
SPECIALIZED
35. FAST

Utilizar para:

Discovery
Classification
Inventory
Indexing
Metadata Extraction
Tagging
Normalization

Não utilizar para raciocínio crítico.

36. BALANCED

Utilizar para:

Documentation
Summaries
Reports
Knowledge Organization
Mermaid
Glossary
37. REASONING

Utilizar para:

COBOL Analysis
Semantic Analysis
Integration Analysis
Business Rules
Correlation
Validation
Architecture
38. DEEP_REASONING

Reservado para:

Macro Architecture
Cross Project Correlation
Complex Business Rules
Knowledge Conflicts
Impact Analysis
SDD Planning
Complex Modernization

Não utilizar como default.

39. SPECIALIZED

Pode ser utilizado para:

Embeddings
Reranking
Vision
Structured Extraction
Code Completion
Classification
Search
40. Model Routing

Os agentes nunca escolhem diretamente o modelo.

Fluxo:

Agent Request
    ↓
Task Classification
    ↓
Complexity Assessment
    ↓
Risk Assessment
    ↓
Capability Selection
    ↓
Tier Selection
    ↓
Model Selection
    ↓
Execution
    ↓
Confidence
    ↓
Validation
    ↓
Feedback
41. Complexity
LOW
MEDIUM
HIGH
VERY_HIGH
LOW

Utilizar:

FAST
MEDIUM

Utilizar:

BALANCED
HIGH

Utilizar:

REASONING
VERY_HIGH

Utilizar:

DEEP_REASONING
42. Risk
LOW
MEDIUM
HIGH
CRITICAL

Tarefas de alto risco devem receber validação adicional.

43. Scan Routing Matrix
Stage	Primary	Escalation
Discovery	FAST	BALANCED
Inventory	FAST	BALANCED
Structural Analysis	REASONING	DEEP_REASONING
Semantic Analysis	REASONING	DEEP_REASONING
Integration Analysis	REASONING	DEEP_REASONING
Correlation	REASONING	DEEP_REASONING
Architecture	REASONING	DEEP_REASONING
Business Analysis	REASONING	DEEP_REASONING
Documentation	BALANCED	REASONING
Knowledge	BALANCED	REASONING
Validation	REASONING	DEEP_REASONING
Learning Feedback	REASONING	DEEP_REASONING
Report	BALANCED	REASONING
44. Model Escalation

Escalar quando:

Context Too Large
Low Confidence
High Ambiguity
Conflicting Evidence
Complex Control Flow
Cross Project Correlation
Critical Architecture
Critical Business Rule

Fluxo:

FAST
 ↓
BALANCED
 ↓
REASONING
 ↓
DEEP_REASONING
45. Retry

Limites:

retry:
  same-model: 1
  alternative-model: 1
  tier-escalation: 1

Após exceder:

REVIEW_REQUIRED
46. Fallback

Fallback deve preservar capability.

Exemplo:

REASONING MODEL A
        ↓
REASONING MODEL B
        ↓
DEEP_REASONING
        ↓
REVIEW_REQUIRED

Nunca degradar silenciosamente:

REASONING
    ↓
FAST

em tarefas críticas.

47. Routing Decision

Toda seleção relevante deve registrar:

routing:
  task:
  stage:
  complexity:
  risk:
  context-size:
  required-capabilities:
  selected-tier:
  selected-model:
  fallback-model:
  reason:
  validation-required:
48. Model Feedback

Cada execução deve gerar:

model-feedback:
  model:
  task:
  quality:
  confidence:
  validation-result:
  latency:
  cost-profile:
  fallback-used:
  escalation-used:

Essas métricas podem ser utilizadas para evolução futura do routing.

49. Scan Loop

O Scan é executado como um pipeline controlado.

INIT
 ↓
DISCOVERY
 ↓
INVENTORY
 ↓
STRUCTURAL_ANALYSIS
 ↓
SEMANTIC_ANALYSIS
 ↓
INTEGRATION_ANALYSIS
 ↓
BUSINESS_ANALYSIS
 ↓
CORRELATION
 ↓
ARCHITECTURE
 ↓
KNOWLEDGE_CONSOLIDATION
 ↓
DOCUMENTATION
 ↓
VALIDATION
 ↓
LEARNING_FEEDBACK
 ↓
REPORT
 ↓
FINALIZE
50. Stage: INIT
Objective

Inicializar o Scan.

Actions

Validar:

harness_scan.md
projetos/
docs/
knowledge/
ai-model/

Registrar:

scan:
  id:
  started-at:
  scope:
  projects:
Exit Criteria
Environment Valid
51. Stage: DISCOVERY
Agent
Discovery Agent
Objective

Descobrir todos os artefatos.

Input
projetos/
Output
Artifact Inventory
Exit Criteria
All artifacts classified
Unknown artifacts registered
52. Stage: INVENTORY
Agent
Inventory Agent
Objective

Construir inventário técnico.

Output
Programs
Jobs
Copybooks
Files
Tables
Queues
Dependencies
Exit Criteria
Inventory Complete
53. Stage: STRUCTURAL_ANALYSIS
Agent
Structural Analysis Agent
Objective

Interpretar estrutura dos artefatos.

Output
Program Structure
Data Structure
Control Flow
Dependencies
Exit Criteria

Artefatos relevantes possuem representação estrutural.

54. Stage: SEMANTIC_ANALYSIS
Agent
Semantic Analysis Agent
Objective

Interpretar comportamento funcional.

Output
Purpose
Inputs
Outputs
Processing
Decisions
Dependencies
Evidence
Exit Criteria

Programas relevantes possuem análise semântica.

55. Stage: INTEGRATION_ANALYSIS
Agent
Integration Analysis Agent
Objective

Identificar integrações.

Output
Integration Graph
Exit Criteria

Integrações identificadas ou explicitamente marcadas como UNKNOWN.

56. Stage: BUSINESS_ANALYSIS
Agent
Business Analysis Agent
Objective

Extrair regras de negócio e domínios.

Output
Business Rules
Domains
Business Concepts
Exit Criteria

Regras identificadas possuem evidência ou classificação explícita de incerteza.

57. Stage: CORRELATION
Agent
Correlation Agent
Objective

Correlacionar artefatos.

Output
Dependency Graph
Integration Graph
Execution Graph
Business Relationship Graph
Exit Criteria

Relacionamentos conhecidos estão registrados.

58. Stage: ARCHITECTURE
Agent
Architecture Agent
Objective

Construir macro arquitetura.

Output
docs/architecture.md
docs/system-landscape.md
docs/integrations.md
Exit Criteria

Existe visão:

Project
Group
Global

quando houver evidência suficiente.

59. Stage: KNOWLEDGE_CONSOLIDATION
Agent
Knowledge Agent
Objective

Consolidar todas as descobertas.

Actions
Normalize
Deduplicate
Classify
Relate
Attach Evidence
Assign Confidence
Output
knowledge/
60. Stage: DOCUMENTATION
Agent
Documentation Agent
Objective

Gerar documentação padronizada.

Output
docs/<group>/<repoOrProject>/
Exit Criteria

Documentação possui:

Standard Structure
Evidence
Confidence
No Unsupported Claims
61. Stage: VALIDATION
Agent
Validator Agent
Objective

Validar o resultado.

Validate
Source Alignment
Evidence
Consistency
Architecture
Integrations
Business Rules
Documentation
Knowledge
Result
PASS
PASS_WITH_WARNINGS
FAIL
REVIEW_REQUIRED
62. Stage: LEARNING_FEEDBACK
Agent
Learning Feedback Agent
Objective

Aprender com o Scan e retroalimentar o Internal RAG.

Actions
Identify New Knowledge
Deduplicate
Detect Conflicts
Promote Validated Knowledge
Record Feedback
Update Patterns
Exit Criteria

Todo conhecimento novo possui status definido.

63. Stage: REPORT
Agent
Report Agent
Objective

Gerar visão final.

Output
docs/scan-report.md
docs/learning-report.md
64. Stage: FINALIZE

O Scan somente pode ser considerado concluído quando:

Discovery Completed
Inventory Completed
Analysis Completed
Correlation Completed
Architecture Generated
Knowledge Consolidated
Documentation Generated
Validation Completed
Learning Completed
Report Generated
65. Scan State

Estados possíveis:

INITIALIZED
DISCOVERING
INVENTORIED
ANALYZING
CORRELATING
DOCUMENTING
VALIDATING
LEARNING
COMPLETED
FAILED
REVIEW_REQUIRED
66. Failure Handling

Falhas recuperáveis:

MODEL_TIMEOUT
MODEL_UNAVAILABLE
TEMPORARY_IO_ERROR
PARSER_ERROR
RAG_UNAVAILABLE

Devem utilizar retry/fallback quando aplicável.

Falhas críticas:

SOURCE_UNAVAILABLE
INVALID_PROJECT
CORRUPTED_ARTIFACT
UNRESOLVED_CRITICAL_CONFLICT
REQUIRED_CAPABILITY_UNAVAILABLE

podem resultar em:

REVIEW_REQUIRED
67. Unknown Handling

Nunca esconder desconhecimento.

Utilizar:

unknown:
  subject:
  reason:
  attempted-analysis:
  required-evidence:

Exemplo:

Integration target: UNKNOWN
Reason: external endpoint not present in available artifacts
68. Human Review

O Harness deve solicitar revisão humana quando:

Critical Conflict
Critical Architecture Ambiguity
Critical Business Rule Ambiguity
Repeated Validation Failure
Required Model Unavailable
Insufficient Evidence

Estado:

REVIEW_REQUIRED
69. Documentation Standard

Todos os projetos devem seguir a mesma estrutura lógica.

README.md
architecture.md
business-domain.md
integrations.md
data.md
execution.md
dependencies.md

programs/
  <program>.md

copybooks/
  <copybook>.md

jobs/
  <job>.md

rules/
  <rule>.md

Nem todo projeto precisa possuir todos os arquivos.

O Harness deve criar somente documentos aplicáveis.

70. Program Documentation Standard

Cada programa deve documentar:

1. Overview
2. Purpose
3. Domain
4. Inputs
5. Outputs
6. Execution
7. Variables
8. Control Flow
9. Called Programs
10. Copybooks
11. Data Access
12. Integrations
13. Business Rules
14. Dependencies
15. Evidence
16. Confidence
17. Unknowns
71. Architecture Documentation Standard

A arquitetura deve conter:

System Context
Components
Execution Flow
Data Flow
Integrations
Dependencies
Business Domains
Known Constraints
Unknowns

Sempre que aplicável:

Mermaid
72. Integration Documentation Standard

Cada integração deve conter:

Source
Target
Type
Direction
Trigger
Protocol
Data
Operation
Frequency
Dependency
Evidence
Confidence

Quando desconhecido:

UNKNOWN
73. Business Rule Documentation Standard

Cada regra deve conter:

rule:
  id:
  name:
  domain:
  condition:
  action:
  source:
  evidence:
  confidence:
  status:
74. Variable Documentation

Variáveis relevantes devem conter:

variable:
  name:
  type:
  size:
  purpose:
  source:
  used-by:
  confidence:

O significado não deve ser inventado.

75. Architecture Placement

O Scan deve sempre tentar determinar onde cada artefato está inserido.

Para cada programa:

Project
    ↓
Group
    ↓
System
    ↓
Domain
    ↓
Execution Context
    ↓
Program
    ↓
Dependencies
    ↓
Integrations

Quando alguma camada não puder ser determinada:

UNKNOWN
76. Macro Architecture Correlation

A arquitetura deve ser construída de baixo para cima:

Source
 ↓
Program
 ↓
Job / Execution
 ↓
Application
 ↓
System
 ↓
Group
 ↓
Enterprise Architecture

Nunca construir a arquitetura macro sem consolidar as evidências locais.

77. Execution Graph

Quando possível, representar:

Scheduler
   ↓
JCL
   ↓
Program
   ↓
Program
   ↓
Database
   ↓
External System

O Execution Graph deve distinguir:

EXECUTES
CALLS
READS
WRITES
UPDATES
INTEGRATES_WITH
78. Dependency Graph

Dependências devem possuir direção.

A → DEPENDS_ON → B

Não utilizar relações genéricas quando uma relação específica for conhecida.

79. Agent Isolation

Agentes devem produzir artefatos intermediários.

Exemplo:

Discovery
   ↓
Inventory
   ↓
Structural Analysis
   ↓
Semantic Analysis

Cada etapa deve consumir o resultado da anterior.

Evitar um único agente executando todo o Scan.

80. Parallelization

Stages independentes podem ser executados em paralelo.

Exemplo:

                ┌── Structural Analysis
Inventory ──────┼── Semantic Analysis
                ├── Integration Analysis
                └── Business Analysis

Depois:

Parallel Analysis
        ↓
Correlation
81. Stage Completion

Cada stage deve possuir:

Input
Processing
Output
Validation
Exit Criteria

Um stage não deve ser considerado concluído apenas porque o modelo respondeu.

82. Confidence Gate

Antes de promover resultados:

HIGH
MEDIUM
LOW
UNKNOWN

Regras:

HIGH → Accept
MEDIUM → Validate
LOW → Investigate / Validate
UNKNOWN → Do not infer
83. Quality Gate

O Scan deve falhar ou solicitar revisão quando:

Critical Evidence Missing
Critical Conflict
Architecture Unsupported
Business Rule Unsupported
Validation Failure
Documentation Inconsistent
84. Idempotency

O Scan deve ser idempotente.

Executar o mesmo Scan duas vezes sobre os mesmos artefatos não deve:

Duplicar conhecimento.
Criar documentação duplicada.
Criar relacionamentos duplicados.
Alterar silenciosamente conclusões anteriores.
85. Incremental Scan

Quando possível, o Harness deve analisar somente:

New Files
Changed Files
Affected Dependencies
Affected Knowledge
Affected Documentation

Fluxo:

Source Change
    ↓
Impact Detection
    ↓
Targeted Analysis
    ↓
Knowledge Update
    ↓
Documentation Update
    ↓
Validation
86. Knowledge Reuse

Antes de executar análise cara:

Check Internal RAG
        ↓
Relevant Knowledge?
    ┌───┴───┐
   YES     NO
    ↓       ↓
Reuse    Analyze

Mesmo quando houver conhecimento prévio, validar se a fonte atual permanece compatível.

87. RAG Staleness

Conhecimento pode se tornar obsoleto.

Cada conhecimento deve permitir:

knowledge:
  created-at:
  updated-at:
  source-version:
  status:

Possíveis estados:

ACTIVE
STALE
DEPRECATED
CONFLICT
REVIEW_REQUIRED
88. Security

O Harness não deve expor:

Credentials.
Secrets.
Tokens.
Passwords.
Private keys.
Sensitive connection strings.

Artefatos sensíveis devem ser mascarados na documentação e no Knowledge Layer.

89. Source Preservation

O Harness nunca deve alterar:

projetos/

durante o Scan.

Toda transformação deve ocorrer em:

docs/
knowledge/

ou em artefatos temporários controlados.

90. Reproducibility

Todo Scan deve registrar:

scan:
  id:
  timestamp:
  source-version:
  harness-version:
  routing-version:
  model:
  model-version:
  knowledge-version:

O objetivo é permitir reprodução da análise.

91. Auditability

Toda conclusão crítica deve permitir rastrear:

Documentation
    ↓
Knowledge
    ↓
Agent Result
    ↓
Evidence
    ↓
Source Artifact
92. Final Scan Contract

O Harness Scan somente pode produzir:

DOCUMENTED

quando existir:

Evidence
+
Analysis
+
Correlation
+
Validation

Conhecimento sem validação deve permanecer:

CANDIDATE
93. Complete Scan Loop

O loop oficial é:

┌───────────────────────────────────────────────┐
│                    INIT                       │
└──────────────────────┬────────────────────────┘
                       ↓
┌───────────────────────────────────────────────┐
│                 DISCOVERY                     │
│             Discovery Agent                   │
└──────────────────────┬────────────────────────┘
                       ↓
┌───────────────────────────────────────────────┐
│                  INVENTORY                     │
│              Inventory Agent                   │
└──────────────────────┬────────────────────────┘
                       ↓
              ┌────────┴────────┐
              ↓                 ↓
       STRUCTURAL          SEMANTIC
        ANALYSIS           ANALYSIS
              ↓                 ↓
              └────────┬────────┘
                       ↓
              INTEGRATION ANALYSIS
                       ↓
                BUSINESS ANALYSIS
                       ↓
                  CORRELATION
                       ↓
                  ARCHITECTURE
                       ↓
             KNOWLEDGE CONSOLIDATION
                       ↓
                 DOCUMENTATION
                       ↓
                   VALIDATION
                       ↓
              ┌────────┴────────┐
              │                 │
             FAIL              PASS
              │                 │
              ↓                 ↓
        RE-ANALYSIS       LEARNING FEEDBACK
                                ↓
                         INTERNAL RAG
                                ↓
                            REPORT
                                ↓
                           FINALIZE
94. Feedback Loop

O Scan não termina simplesmente após gerar documentação.

O ciclo completo é:

SOURCE
  ↓
SCAN
  ↓
KNOWLEDGE
  ↓
DOCUMENTATION
  ↓
VALIDATION
  ↓
LEARNING
  ↓
INTERNAL RAG
  ↓
NEXT SCAN

Portanto, cada execução melhora o contexto disponível para as próximas
execuções.

95. Fundamental Architecture Rule

O Harness deve manter separação entre:

SOURCE
KNOWLEDGE
DOCUMENTATION
MODEL
AGENT
ROUTING
WORKFLOW

Responsabilidades:

Source
    → evidência

Agent
    → raciocínio

Model
    → capacidade de IA

Routing
    → seleção do modelo

Knowledge
    → memória estruturada

RAG
    → recuperação de conhecimento

Documentation
    → representação humana

Loop
    → orquestração
96. Single Source of Truth

Este arquivo:

harness_scan.md

é o contrato normativo do Harness Scan.

Nenhum arquivo complementar pode:

Alterar regras deste documento.
Contradizer stages.
Alterar critérios de validação.
Alterar lifecycle do Knowledge.
Alterar classificação de confidence.
Alterar regras de segurança.
Alterar regras de evidência.

Arquivos complementares podem apenas:

Implement
Configure
Specialize
Extend

as definições aqui estabelecidas.

Em caso de conflito:

harness_scan.md

possui precedência.

97. End State

Ao final de um Scan completo, o Harness deve produzir:

projetos/
    fonte original

docs/
    documentação AS-IS

knowledge/
    conhecimento estruturado e validado

Internal RAG
    conhecimento reutilizável

scan-report.md
    resumo da execução

architecture.md
    visão arquitetural

integrations.md
    mapa de integrações

O resultado esperado não é simplesmente uma coleção de documentos.

O resultado é:

                 MAINFRAME SOURCE
                       │
                       ▼
                  HARNESS SCAN
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
       STRUCTURE     SEMANTICS    BUSINESS
          │            │            │
          └────────────┼────────────┘
                       ▼
                  CORRELATION
                       │
                       ▼
                 ARCHITECTURE
                       │
                       ▼
                  KNOWLEDGE
                       │
             ┌─────────┴─────────┐
             ▼                   ▼
        DOCUMENTATION          RAG
             │                   │
             └─────────┬─────────┘
                       ▼
                   VALIDATION
                       │
                       ▼
                   LEARNING
                       │
                       └──────────────► NEXT SCAN

O Harness deve transformar código Mainframe legado em conhecimento
estruturado, rastreável, validado e reutilizável, preservando a relação
entre cada conclusão e sua evidência original.


### Estrutura consolidada

Com essa decisão de manter **todas as regras e definições no `harness_scan.md`**, eu trataria os demais arquivos como opcionais e não normativos:

```text
.
├── harness_scan.md              # SINGLE SOURCE OF TRUTH
│
├── projetos/
│   └── <group>/
│       └── <repoOrProject>/
│
├── docs/
│   ├── architecture.md
│   ├── system-landscape.md
│   ├── integrations.md
│   ├── scan-report.md
│   └── <group>/
│       └── <repoOrProject>/
│
├── knowledge/
│   ├── local/
│   ├── group/
│   ├── global/
│   ├── patterns/
│   ├── business-rules/
│   ├── domains/
│   ├── integrations/
│   ├── architecture/
│   ├── glossary/
│   └── candidates/
│
├── spec/
│
└── ai-model/
    └── ...   