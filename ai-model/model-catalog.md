# Models Catalog

## Objetivo

Este arquivo define o catálogo de modelos de IA disponíveis para o Harness.

O catálogo não deve ser utilizado diretamente pelos agentes para decidir qual modelo utilizar.

A seleção deve ocorrer através das regras definidas em:

```text
ai-model/routing.md
```

O objetivo deste catálogo é fornecer uma visão centralizada das capacidades, limitações, custos relativos e casos de uso de cada modelo disponível.

---

# Core Principle

Os modelos devem ser classificados por capacidade e não apenas por provider.

O Harness deve utilizar os seguintes tiers:

```text
FAST
BALANCED
REASONING
DEEP_REASONING
SPECIALIZED
```

Um agente não deve solicitar diretamente:

```text
use model X
```

Sempre que possível, deve solicitar uma capability:

```text
tier: REASONING
capability: code-analysis
```

O router será responsável por resolver o modelo mais adequado.

---

# Model Capability Matrix

Cada modelo deve ser catalogado utilizando:

* Provider
* Model
* Tier
* Context Capacity
* Reasoning
* Code Understanding
* Long Context
* Structured Output
* Cost Profile
* Latency Profile
* Availability
* Recommended Tasks
* Restrictions

---

# Tiers

## FAST

Modelos utilizados para tarefas de baixo custo computacional e baixa necessidade de raciocínio profundo.

Casos de uso:

* Classificação de arquivos.
* Inventário.
* Extração simples.
* Normalização.
* Identificação de extensões.
* Indexação.
* Tagging.
* Deduplicação preliminar.
* Formatação.
* Geração de metadados.

Não utilizar `FAST` para:

* Regras complexas de negócio.
* Correlação arquitetural.
* Análise profunda de COBOL.
* Resolução de conflitos.
* Inferências críticas.

---

## BALANCED

Modelos adequados para tarefas gerais que exigem compreensão contextual, mas não necessariamente raciocínio profundo.

Casos de uso:

* Documentação.
* Resumos técnicos.
* Descrição de programas.
* Explicação de estruturas.
* Organização de conhecimento.
* Geração de Mermaid.
* Consolidação de informações.

---

## REASONING

Modelos utilizados quando existe necessidade de raciocínio estruturado.

Casos de uso:

* Análise COBOL.
* Interpretação semântica.
* Extração de regras.
* Correlação entre programas.
* Análise de integrações.
* Análise de dependências.
* Validação de conclusões.

---

## DEEP_REASONING

Modelos reservados para tarefas complexas, ambíguas ou com alto impacto.

Casos de uso:

* Arquitetura macro.
* Correlação entre múltiplos projetos.
* Conflitos de conhecimento.
* Regras de negócio complexas.
* Modernização de sistemas.
* Planejamento SDD.
* Análise de impacto crítica.

O uso deve ser controlado devido ao maior custo e latência.

---

## SPECIALIZED

Modelos especializados para determinadas capacidades.

Exemplos:

* Code completion.
* Embeddings.
* Reranking.
* Vision.
* Structured extraction.
* Search.
* Small classification models.

---

# Catalog Entry Format

Cada modelo deve possuir uma entrada com a seguinte estrutura:

```yaml
model:
  id:
  provider:
  name:

  tier:

  capabilities:
    reasoning:
    code:
    long-context:
    structured-output:
    tool-use:

  performance:
    latency:
    throughput:

  cost:
    profile:

  context:
    size:

  recommended-for:
    - 

  avoid-for:
    - 

  availability:
    enabled:

  fallback:
    - 

  status:
```

---

# Recommended Capability Profiles

## Profile: scan-fast

```yaml
profile:
  id: scan-fast

  tier: FAST

  requirements:
    structured-output: true
    low-latency: true
    low-cost: true

  use-cases:
    - discovery
    - inventory
    - classification
    - indexing
```

---

## Profile: scan-analysis

```yaml
profile:
  id: scan-analysis

  tier: REASONING

  requirements:
    code-understanding: high
    structured-output: true
    long-context: medium

  use-cases:
    - cobol-analysis
    - structural-analysis
    - semantic-analysis
    - dependency-analysis
```

---

## Profile: scan-deep-analysis

```yaml
profile:
  id: scan-deep-analysis

  tier: DEEP_REASONING

  requirements:
    reasoning: very-high
    long-context: high
    multi-source-correlation: true

  use-cases:
    - architecture
    - cross-project-correlation
    - complex-business-rules
    - conflict-resolution
```

---

## Profile: documentation

```yaml
profile:
  id: documentation

  tier: BALANCED

  requirements:
    structured-output: true
    markdown-quality: high
    consistency: high

  use-cases:
    - project-documentation
    - program-documentation
    - architecture-documentation
```

---

## Profile: validation

```yaml
profile:
  id: validation

  tier: REASONING

  requirements:
    independent-analysis: true
    evidence-checking: high
    contradiction-detection: high

  use-cases:
    - validation
    - hallucination-detection
    - evidence-validation
```

---

# Model Registration

O catálogo deve permitir múltiplos modelos para a mesma capability.

Exemplo:

```yaml
models:

  - id: provider-a-fast
    provider: provider-a
    name: model-fast

    tier: FAST

    capabilities:
      reasoning: low
      code: medium
      long-context: medium
      structured-output: high

    cost:
      profile: LOW

    availability:
      enabled: true

  - id: provider-b-reasoning
    provider: provider-b
    name: model-reasoning

    tier: REASONING

    capabilities:
      reasoning: high
      code: high
      long-context: high
      structured-output: high

    cost:
      profile: MEDIUM

    availability:
      enabled: true
```

---

# Model Selection Principles

A escolha do modelo deve considerar:

```text
Task Complexity
+
Artifact Size
+
Required Reasoning
+
Risk Level
+
Cost Budget
+
Latency Requirement
+
Model Availability
```

O maior modelo disponível não deve ser automaticamente selecionado.

O modelo escolhido deve ser o menor modelo capaz de executar a tarefa com a qualidade necessária.

---

# Context Escalation

Quando um modelo não possuir contexto suficiente:

```text
FAST
  ↓
BALANCED
  ↓
REASONING
  ↓
DEEP_REASONING
```

A escalada deve ocorrer apenas quando:

* O contexto exceder a capacidade disponível.
* A confiança estiver abaixo do mínimo.
* A validação identificar inconsistências.
* A complexidade da tarefa exigir maior capacidade.

---

# Cost Optimization

O Harness deve priorizar:

```text
FAST
    ↓
BALANCED
    ↓
REASONING
    ↓
DEEP_REASONING
```

O fluxo ideal é:

```text
Cheap Discovery
        ↓
Targeted Analysis
        ↓
Deep Analysis Only Where Necessary
```

Não utilizar `DEEP_REASONING` para processar todo o código indiscriminadamente.

---

# Fallback

Todo modelo utilizado em produção deve possuir fallback.

Exemplo:

```yaml
fallback:
  primary: reasoning-model-a

  alternatives:
    - reasoning-model-b
    - balanced-model-a

  behavior:
    retry: 1
    then-fallback: true
```

O fallback não deve reduzir silenciosamente o tier quando a tarefa exigir capacidade crítica.

Se nenhum modelo adequado estiver disponível:

```text
status: BLOCKED
reason: REQUIRED_MODEL_CAPABILITY_UNAVAILABLE
```

---

# Catalog Maintenance

O catálogo deve ser atualizado quando:

* Um novo modelo for disponibilizado.
* Um modelo for removido.
* Custos mudarem significativamente.
* A qualidade observada mudar.
* Um modelo apresentar comportamento inadequado.
* Um provider se tornar indisponível.

O catálogo deve registrar:

```yaml
evaluation:
  quality-score:
  cost-efficiency:
  reliability:
  last-reviewed:
```

---

# Default Model Strategy

```text
FAST

Utilizar para:
Discovery
Inventory
Classification
Indexing


BALANCED

Utilizar para:
Documentation
Summaries
Formatting
Knowledge Organization


REASONING

Utilizar para:
COBOL Analysis
Semantic Analysis
Integration Analysis
Business Rules
Validation


DEEP_REASONING

Utilizar para:
Architecture
Cross Project Correlation
Complex Conflicts
High Impact Decisions
```

O catálogo deve permanecer independente dos workflows.

A associação entre workflow, tarefa e capability pertence ao:

```text
ai-model/routing.md
```
