# Model Routing

## Objetivo

Este arquivo define as regras de roteamento de modelos para o Harness.

O roteamento deve selecionar o modelo mais adequado para cada tarefa considerando:

```text
Task Type
+
Complexity
+
Risk
+
Context Size
+
Required Capability
+
Cost
+
Latency
+
Availability
```

O roteamento não deve selecionar modelos apenas com base em preferência fixa.

---

# Core Principle

O Harness deve utilizar o menor tier capaz de realizar a tarefa com a qualidade necessária.

A estratégia padrão é:

```text
FAST
  ↓
BALANCED
  ↓
REASONING
  ↓
DEEP_REASONING
```

A escalada deve ocorrer apenas quando necessária.

---

# Routing Pipeline

Toda solicitação de agente deve passar pelo seguinte processo:

```text
Task
  ↓
Task Classification
  ↓
Complexity Assessment
  ↓
Risk Assessment
  ↓
Context Assessment
  ↓
Capability Selection
  ↓
Model Selection
  ↓
Execution
  ↓
Confidence Evaluation
  ↓
Validation
```

---

# Task Classification

Cada tarefa deve ser classificada como:

```text
EXTRACTION
CLASSIFICATION
INDEXING
STRUCTURAL_ANALYSIS
SEMANTIC_ANALYSIS
CORRELATION
ARCHITECTURE
BUSINESS_ANALYSIS
DOCUMENTATION
VALIDATION
KNOWLEDGE_LEARNING
SPECIFICATION
DEVELOPMENT
QUALITY_ASSURANCE
```

---

# Complexity Levels

```text
LOW
MEDIUM
HIGH
VERY_HIGH
```

## LOW

Características:

* Entrada pequena.
* Estrutura simples.
* Sem necessidade de inferência.
* Resultado objetivo.

Exemplo:

```text
Classificar um arquivo como COBOL ou JCL.
```

Tier:

```text
FAST
```

---

## MEDIUM

Características:

* Contexto limitado.
* Alguma interpretação.
* Baixo risco de inferência incorreta.

Exemplo:

```text
Gerar documentação estrutural de um programa simples.
```

Tier:

```text
BALANCED
```

---

## HIGH

Características:

* Múltiplas fontes.
* Necessidade de raciocínio.
* Dependências.
* Fluxos condicionais.
* Inferência controlada.

Exemplo:

```text
Identificar regras de negócio em um programa COBOL.
```

Tier:

```text
REASONING
```

---

## VERY_HIGH

Características:

* Múltiplos projetos.
* Grande quantidade de relações.
* Ambiguidade.
* Impacto arquitetural.
* Conflitos.

Exemplo:

```text
Construir uma visão arquitetural macro entre diversos
repositórios Mainframe.
```

Tier:

```text
DEEP_REASONING
```

---

# Risk Levels

```text
LOW
MEDIUM
HIGH
CRITICAL
```

O risco deve aumentar o rigor da seleção.

Exemplo:

```text
LOW
    ↓
FAST

MEDIUM
    ↓
BALANCED

HIGH
    ↓
REASONING

CRITICAL
    ↓
REASONING + INDEPENDENT VALIDATION
```

`DEEP_REASONING` deve ser utilizado quando a complexidade também justificar.

---

# Context Routing

O tamanho do contexto deve influenciar o roteamento.

```text
Small Artifact
    ↓
FAST or BALANCED

Single Complex Program
    ↓
REASONING

Multiple Related Programs
    ↓
REASONING

Multiple Projects
    ↓
DEEP_REASONING
```

Quando o contexto exceder a capacidade do modelo:

```text
Split
  ↓
Analyze Chunks
  ↓
Store Intermediate Knowledge
  ↓
Correlate
```

Não enviar indiscriminadamente todo o projeto para um único modelo.

---

# Scan Routing

O Scan Loop utiliza o seguinte roteamento padrão.

| Stage                | Default Tier | Escalation Tier |
| -------------------- | ------------ | --------------- |
| Discovery            | FAST         | BALANCED        |
| Inventory            | FAST         | BALANCED        |
| Structural Analysis  | REASONING    | DEEP_REASONING  |
| Semantic Analysis    | REASONING    | DEEP_REASONING  |
| Integration Analysis | REASONING    | DEEP_REASONING  |
| Correlation          | REASONING    | DEEP_REASONING  |
| Architecture         | REASONING    | DEEP_REASONING  |
| Business Analysis    | REASONING    | DEEP_REASONING  |
| Documentation        | BALANCED     | REASONING       |
| Knowledge            | BALANCED     | REASONING       |
| Validation           | REASONING    | DEEP_REASONING  |
| Learning & Feedback  | REASONING    | DEEP_REASONING  |
| Report               | BALANCED     | REASONING       |

---

# Stage Specific Routing

## Discovery

```yaml
routing:
  task: discovery

  primary:
    tier: FAST
    profile: scan-fast

  escalate-when:
    - unknown-artifact-rate-high
    - classification-confidence-low
```

---

## Inventory

```yaml
routing:
  task: inventory

  primary:
    tier: FAST
    profile: scan-fast

  escalate-when:
    - dependency-structure-complex
    - artifact-format-unknown
```

---

## Structural Analysis

```yaml
routing:
  task: structural-analysis

  primary:
    tier: REASONING
    profile: scan-analysis

  escalate-when:
    - program-size-high
    - control-flow-complex
    - multiple-copybooks
    - dynamic-program-call
```

---

## Semantic Analysis

```yaml
routing:
  task: semantic-analysis

  primary:
    tier: REASONING
    profile: scan-analysis

  escalate-when:
    - ambiguity-high
    - confidence-low
    - multiple-artifact-correlation-required
```

---

## Integration Analysis

```yaml
routing:
  task: integration-analysis

  primary:
    tier: REASONING
    profile: scan-analysis

  escalate-when:
    - cross-project-integration
    - integration-target-unknown
    - indirect-dependency-chain
```

---

## Correlation

```yaml
routing:
  task: correlation

  primary:
    tier: REASONING

  escalate-when:
    - repositories-count-high
    - relationship-graph-complex
    - conflicting-evidence
```

---

## Architecture

```yaml
routing:
  task: architecture

  primary:
    tier: REASONING
    profile: scan-analysis

  escalation:
    tier: DEEP_REASONING
    profile: scan-deep-analysis

  escalate-when:
    - cross-project-architecture
    - conflicting-dependencies
    - high-ambiguity
    - system-landscape-generation
```

---

## Business Analysis

```yaml
routing:
  task: business-analysis

  primary:
    tier: REASONING

  escalate-when:
    - implicit-business-rules
    - multiple-program-flow
    - ambiguous-domain
```

---

## Documentation

```yaml
routing:
  task: documentation

  primary:
    tier: BALANCED
    profile: documentation

  escalate-when:
    - source-conflict
    - high-complexity-summary
```

Documentação não deve utilizar `DEEP_REASONING` por padrão.

A análise deve acontecer antes.

O agente de documentação deve preferencialmente receber conhecimento já consolidado.

---

## Knowledge

```yaml
routing:
  task: knowledge-consolidation

  primary:
    tier: BALANCED

  escalate-when:
    - duplicate-detection-complex
    - conflicting-knowledge
```

---

## Validation

```yaml
routing:
  task: validation

  primary:
    tier: REASONING
    profile: validation

  requirements:
    independent-from-analysis: true

  escalate-when:
    - critical-conflict
    - architecture-conflict
    - business-rule-conflict
```

O modelo responsável pela validação não deve simplesmente repetir a mesma execução do modelo que produziu a análise.

Sempre que possível, utilizar modelo, provider ou configuração diferente.

---

# Learning & Feedback Routing

```yaml
routing:
  task: learning-feedback

  primary:
    tier: REASONING

  responsibilities:
    - knowledge-promotion
    - conflict-detection
    - deduplication
    - confidence-reinforcement
    - contradiction-analysis

  escalate-when:
    - global-knowledge-conflict
    - established-knowledge-contradiction
```

---

# Confidence Escalation

A confiança da resposta deve influenciar o roteamento.

```text
HIGH
    ↓
Accept

MEDIUM
    ↓
Optional Validation

LOW
    ↓
Retry or Escalate

UNKNOWN
    ↓
Deep Analysis or Human Review
```

Exemplo:

```text
FAST
  ↓
Confidence LOW
  ↓
REASONING
  ↓
Confidence MEDIUM
  ↓
Validation
  ↓
Accepted
```

---

# Retry Strategy

O retry não deve repetir indefinidamente a mesma chamada.

Estratégia:

```text
Attempt 1
    ↓
Same Model Retry
    ↓
Failure
    ↓
Alternative Model
    ↓
Failure
    ↓
Higher Tier
    ↓
Failure
    ↓
BLOCKED / REVIEW_REQUIRED
```

Número máximo recomendado:

```text
same-model-retry: 1
alternative-model: 1
tier-escalation: 1
```

---

# Fallback Rules

Fallback deve respeitar a capability necessária.

Exemplo correto:

```text
REASONING MODEL A
        ↓ unavailable
REASONING MODEL B
        ↓ unavailable
DEEP_REASONING MODEL
```

Exemplo incorreto:

```text
REASONING MODEL
        ↓ unavailable
FAST MODEL
```

Exceto quando a tarefa puder ser explicitamente degradada.

---

# Cost-Aware Routing

O custo deve ser otimizado por etapa.

Estratégia:

```text
Many Files
    ↓
FAST Classification

Relevant Files
    ↓
REASONING Analysis

Critical Components
    ↓
DEEP_REASONING

Validated Knowledge
    ↓
BALANCED Documentation
```

O objetivo é evitar:

```text
All Files
    ↓
Most Expensive Model
```

---

# Parallel Routing

Tarefas independentes podem utilizar modelos diferentes simultaneamente.

Exemplo:

```text
Repository
    │
    ├── Program A → REASONING
    ├── Program B → REASONING
    ├── Program C → REASONING
    └── Inventory → FAST
```

A correlação ocorre posteriormente.

```text
Parallel Analysis
        ↓
Knowledge Consolidation
        ↓
Correlation
```

---

# Agent Routing

Cada agente deve declarar apenas sua necessidade.

Exemplo:

```yaml
agent-request:

  task: semantic-analysis

  requirements:
    reasoning: high
    code-understanding: high
    structured-output: true

  complexity: HIGH

  risk: HIGH
```

O router resolve:

```yaml
routing-result:

  tier: REASONING

  selected-model:

  fallback-models:

  validation-required: true
```

Os agentes não devem possuir modelos hardcoded.

---

# Routing Decision Record

Toda decisão relevante de roteamento deve ser registrada.

```yaml
routing-decision:

  id:

  task:

  stage:

  complexity:

  risk:

  context-size:

  selected-tier:

  selected-model:

  reason:

  fallback:

  timestamp:
```

Isso permite posteriormente analisar:

* Custo.
* Qualidade.
* Falhas.
* Eficiência.
* Necessidade de ajuste do catálogo.

---

# Routing Feedback

Os resultados devem retroalimentar o router.

Cada execução deve registrar:

```yaml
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
```

O router pode utilizar esse histórico para ajustar decisões futuras.

---

# Final Routing Principle

O fluxo esperado é:

```text
Agent Request
      ↓
Task Classification
      ↓
Complexity Assessment
      ↓
Risk Assessment
      ↓
Capability Requirements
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
      ↓
Catalog Metrics Update
```

A escolha do modelo deve ser dinâmica.

O Harness não deve depender permanentemente de um único modelo ou provider.

O objetivo é manter:

```text
Quality
+
Cost Efficiency
+
Provider Flexibility
+
Reproducibility
+
Validation
```
