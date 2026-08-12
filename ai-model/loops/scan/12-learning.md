# Learning & Feedback Stage

## Objetivo

Consolidar conhecimentos validados durante o processo de scan e retroalimentar a base interna de conhecimento do Harness.

Este stage transforma descobertas específicas de projetos em conhecimento reutilizável por futuros scans, agentes e workflows.

O objetivo não é simplesmente armazenar toda a documentação produzida.

O processo deve identificar conhecimentos que possuem valor reutilizável, validar sua consistência, evitar duplicações e atualizar o RAG interno de forma controlada.

## Princípio Fundamental

O RAG interno do Harness não deve ser tratado como uma cópia automática de:

```text
docs/
knowledge/
```

O processo de aprendizagem deve seguir:

```text
Discovery
    ↓
Analysis
    ↓
Knowledge Extraction
    ↓
Validation
    ↓
Knowledge Curation
    ↓
Deduplication
    ↓
Generalization
    ↓
RAG Update
```

Somente conhecimento suficientemente confiável deve ser promovido para a base compartilhada.

---

# Learning Scope

O Harness deve aprender progressivamente sobre:

* Estruturas COBOL recorrentes.
* Padrões arquiteturais.
* Convenções de nomenclatura.
* Copybooks reutilizados.
* Estruturas de dados.
* Relações entre programas.
* Relações entre projetos.
* Integrações.
* Padrões JCL.
* Fluxos de execução.
* Regras de negócio recorrentes.
* Conceitos de domínio.
* Glossário corporativo.
* Significado de códigos e indicadores.
* Convenções específicas do ecossistema analisado.
* Sistemas externos identificados.
* Recursos compartilhados.
* Padrões técnicos recorrentes.

O conhecimento deve ser classificado de acordo com seu escopo.

---

# Knowledge Scope

## Local

Conhecimento válido apenas para um projeto específico.

Exemplo:

```text
PROG001
realiza o processamento de determinada etapa dentro de
repo-mainframe-a.
```

Armazenamento:

```text
knowledge/local/
```

---

## Group

Conhecimento compartilhado entre projetos pertencentes ao mesmo grupo.

Exemplo:

```text
CUSTOMER-CPY
é utilizado por diversos programas dentro do grupo.
```

Armazenamento:

```text
knowledge/group/
```

---

## Global

Conhecimento reutilizável por todo o Harness.

Exemplo:

```text
Uma determinada queue é utilizada como padrão de integração
entre múltiplos projetos.
```

Armazenamento:

```text
knowledge/global/
```

---

## Pattern

Conhecimento relacionado a padrões técnicos ou funcionais.

Exemplo:

```text
Programas que utilizam determinado padrão de JCL possuem
uma estrutura recorrente de processamento.
```

Armazenamento:

```text
knowledge/patterns/
```

---

# Learning Inputs

O stage deve consumir:

```text
./knowledge/
./docs/
./knowledge/validation/
```

Principalmente:

```text
semantic
integrations
relationships
architecture
domains
business-rules
glossary
validation
```

Somente informações que passaram por validação devem ser consideradas para promoção automática.

---

# Knowledge Promotion

Cada conhecimento deve possuir um estado de maturidade.

```text
CANDIDATE
    ↓
VALIDATED
    ↓
REUSABLE
    ↓
ESTABLISHED
```

## CANDIDATE

Conhecimento recém-identificado.

Ainda não deve influenciar decisões futuras.

Exemplo:

```text
Um programa aparentemente representa determinado conceito.
```

---

## VALIDATED

Conhecimento que possui evidência suficiente e passou pela validação.

Pode ser utilizado como contexto adicional.

---

## REUSABLE

Conhecimento identificado em múltiplos contextos ou considerado relevante para outros scans.

Pode ser recuperado pelo RAG.

---

## ESTABLISHED

Conhecimento consolidado e confirmado por múltiplas evidências.

Pode ser utilizado como conhecimento preferencial pelos agentes.

---

# Promotion Rules

Um conhecimento pode ser promovido automaticamente apenas quando:

* Possuir evidência identificável.
* Não possuir conflitos críticos.
* Possuir nível mínimo de confiança definido.
* Ter sido aprovado pelo `Validation Stage`.

Exemplo:

```yaml
knowledge:
  id: kb-integration-001

  status: VALIDATED

  confidence: HIGH

  scope: GROUP

  evidence:
    - project-a/PROG001
    - project-b/PROG200

  validation:
    status: PASS
```

---

# Confidence Decay

Conhecimento reutilizado não deve ser considerado verdade absoluta.

Quando uma nova evidência contradizer conhecimento existente, o Harness deve reavaliar sua confiança.

Exemplo:

```text
ESTABLISHED
     ↓
Contradictory Evidence
     ↓
REVIEW_REQUIRED
```

Estados possíveis:

```text
CANDIDATE
VALIDATED
REUSABLE
ESTABLISHED
REVIEW_REQUIRED
DEPRECATED
```

---

# RAG Internal Structure

A base interna deve possuir uma estrutura própria.

```text
knowledge/
├── local/
├── group/
├── global/
├── patterns/
├── glossary/
├── architecture/
├── business/
├── integrations/
├── data/
└── feedback/
```

O RAG deve armazenar conhecimento com contexto suficiente para permitir recuperação precisa.

---

# Knowledge Entry

Cada entrada promovida deve possuir:

```yaml
id:

type:

scope:

status:

content:

source-projects:

evidence:

relationships:

confidence:

validation-status:

created-at:

updated-at:

usage-count:

contradictions:

tags:
```

Exemplo:

```yaml
id: kb-customer-copybook

type: COPYBOOK_CONCEPT

scope: GROUP

status: REUSABLE

content: |
  CUSTOMER-CPY representa uma estrutura compartilhada
  relacionada aos dados de cliente.

source-projects:
  - group-a/project-a
  - group-a/project-b

relationships:
  used-by:
    - PROG001
    - PROG002
    - PROG100

confidence: HIGH

validation-status: PASS

usage-count: 0

contradictions: []

tags:
  - customer
  - copybook
  - shared-data
```

---

# Retrieval Before Analysis

Antes de iniciar análises semânticas complexas, os agentes podem consultar o RAG interno.

O fluxo deve ser:

```text
New Artifact
     ↓
Artifact Context
     ↓
RAG Retrieval
     ↓
Relevant Knowledge
     ↓
Source Analysis
     ↓
Comparison
     ↓
New Conclusion
```

O RAG deve auxiliar a interpretação.

Ele nunca deve substituir a análise da fonte.

A prioridade deve ser:

```text
1. Source Code
2. Direct Evidence
3. Project Knowledge
4. Group Knowledge
5. Global Knowledge
6. Pattern Knowledge
```

Conhecimento recuperado do RAG deve ser tratado como contexto, não como evidência suficiente por si só.

---

# Feedback Loop

A retroalimentação deve permitir que novos scans atualizem o conhecimento existente.

```text
                ┌───────────────┐
                │ Existing RAG  │
                └───────┬───────┘
                        │
                        ▼
                   New Scan
                        │
                        ▼
                    Analysis
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
        Confirms               Contradicts
             │                     │
             ▼                     ▼
        Increase               Review
        Confidence             Required
             │                     │
             └──────────┬──────────┘
                        ▼
                 RAG Update
```

---

# Positive Feedback

Quando uma nova análise confirmar conhecimento existente:

```text
Existing Knowledge
+
New Independent Evidence
=
Confidence Reinforcement
```

Exemplo:

```text
Knowledge:
CUSTOMER-CPY representa dados de cliente.

Evidence:
Projeto A
+
Projeto B
+
Projeto C

Result:
Confidence aumenta.
```

O aumento de confiança deve registrar as novas evidências.

---

# Negative Feedback

Quando uma nova análise contradizer conhecimento existente:

```text
Existing Knowledge
+
Contradictory Evidence
=
REVIEW_REQUIRED
```

O Harness não deve simplesmente substituir o conhecimento anterior.

Deve registrar:

```yaml
conflict:
  existing-knowledge:

  new-evidence:

  affected-artifacts:

  status: REVIEW_REQUIRED
```

---

# Knowledge Deduplication

Antes de adicionar conhecimento ao RAG, verificar:

* Mesma entidade.
* Mesmo relacionamento.
* Mesmo conceito.
* Mesmo domínio.
* Mesmo recurso técnico.
* Mesma regra com variação de descrição.

Quando duas entradas representarem o mesmo conhecimento, consolidar as evidências.

Exemplo:

```text
PROG001 CALLS PROG002
```

e:

```text
PROG001 invokes PROG002
```

Devem ser normalizados para:

```text
PROG001
CALLS
PROG002
```

---

# Knowledge Generalization

Nem todo conhecimento deve ser promovido como específico.

O stage deve identificar quando um conhecimento pode ser generalizado.

Exemplo local:

```text
JOB001 executa PROG001.
```

Conhecimento global potencial:

```text
Jobs do domínio X utilizam programas de inicialização
antes do processamento principal.
```

A generalização deve possuir:

* Evidências múltiplas.
* Contextos diferentes.
* Validação.
* Classificação explícita como `Pattern`.

Nunca generalizar a partir de um único caso.

---

# Feedback from Agent Usage

O Harness deve registrar quando conhecimento recuperado foi útil ou incorreto.

Cada utilização deve produzir:

```yaml
feedback:
  knowledge-id:

  agent:

  task:

  result:
    HELPFUL
    NEUTRAL
    MISLEADING

  reason:

  evidence:
```

Exemplo:

```yaml
feedback:
  knowledge-id: kb-customer-copybook

  agent: semantic-analysis

  task: program-analysis

  result: HELPFUL

  reason: |
    O conhecimento recuperado foi confirmado pelo programa
    analisado.

  evidence:
    - PROG500.cbl
```

---

# Usage Score

O Harness deve manter métricas de utilização.

```text
usage-count
confirmation-count
contradiction-count
helpful-count
misleading-count
```

Essas métricas podem auxiliar a determinar a maturidade do conhecimento.

Exemplo:

```text
CANDIDATE

Validation
    ↓

VALIDATED

Repeated Confirmation
    ↓

REUSABLE

Multiple Independent Confirmations
    ↓

ESTABLISHED
```

---

# Learning Restrictions

O Harness não deve aprender automaticamente:

* Inferências de baixa confiança.
* Afirmações sem evidência.
* Hipóteses.
* Conteúdo contraditório sem resolução.
* Erros identificados pelo Validation Stage.
* Resumos puramente narrativos.
* Conclusões baseadas apenas em nomenclatura.

Esses conteúdos podem permanecer como contexto local, mas não devem contaminar o RAG compartilhado.

---

# Human Feedback

Quando houver intervenção humana futura, ela deve possuir prioridade especial.

Classificação:

```text
SOURCE_EVIDENCE
HUMAN_VALIDATED
AI_VALIDATED
AI_INFERRED
```

A ordem de prioridade padrão deve ser:

```text
1. SOURCE_EVIDENCE
2. HUMAN_VALIDATED
3. AI_VALIDATED
4. AI_INFERRED
```

Uma correção humana deve gerar:

```text
feedback/
└── corrections/
    └── correction-<id>.md
```

E disparar reavaliação dos conhecimentos relacionados.

---

# Learning Output

O stage deve produzir:

```text
knowledge/
├── feedback/
│   ├── confirmations/
│   ├── contradictions/
│   ├── corrections/
│   └── usage/
│
├── global/
├── group/
├── local/
└── patterns/
```

Além disso, gerar:

```text
./docs/learning-report.md
```

---

# Learning Report

O relatório deve apresentar:

```markdown
# Learning Report

## New Knowledge

Quantidade de novos conhecimentos identificados.

## Promoted Knowledge

Conhecimentos promovidos para:

- VALIDATED
- REUSABLE
- ESTABLISHED

## Reinforced Knowledge

Conhecimentos existentes confirmados.

## Contradictions

Conhecimentos marcados como:

REVIEW_REQUIRED

## Deprecated Knowledge

Conhecimentos substituídos ou descontinuados.

## RAG Statistics

- Total Entries
- Local Knowledge
- Group Knowledge
- Global Knowledge
- Patterns
- Average Confidence
- Validation Coverage

## Open Knowledge Questions

Questões ainda não resolvidas.
```

---

# Completion Criteria

O stage é considerado concluído quando:

* O conhecimento validado foi avaliado para promoção.
* Duplicações foram identificadas.
* Conhecimentos conflitantes foram marcados.
* Novas evidências foram associadas ao conhecimento existente.
* Conhecimentos reutilizáveis foram adicionados ao RAG.
* Nenhuma informação de baixa confiança foi promovida automaticamente.
* Foi produzido um relatório de aprendizagem.

````

Além desse stage, eu faria uma alteração no próprio comportamento do loop: o **RAG passa a ser consultado antes da análise**, e não apenas alimentado no final.

O fluxo completo ficaria assim:

```text
                         ┌─────────────────┐
                         │  Internal RAG   │
                         │   Knowledge     │
                         └────────┬────────┘
                                  │
                                  │ Retrieve Context
                                  ▼
┌───────────┐     ┌───────────────────────────┐
│ Discovery │────▶│ Inventory / Structural    │
└───────────┘     └─────────────┬─────────────┘
                                │
                                ▼
                         Semantic Analysis
                                │
                                ▼
                        Integration Analysis
                                │
                                ▼
                           Correlation
                                │
                                ▼
                           Architecture
                                │
                                ▼
                        Business Analysis
                                │
                                ▼
                          Documentation
                                │
                                ▼
                            Knowledge
                                │
                                ▼
                            Validation
                                │
                                ▼
                      Learning & Feedback
                                │
                     ┌──────────┴──────────┐
                     │                     │
                     ▼                     ▼
              RAG Reinforcement      Conflict Review
                     │                     │
                     └──────────┬──────────┘
                                │
                                ▼
                           Internal RAG
                                │
                                └──────▶ Próximo Scan
````

Eu também recomendo formalizar uma distinção arquitetural entre **Project Knowledge** e **Harness Knowledge**:

```text
knowledge/
├── projects/
│   └── <group>/<project>/
│
├── shared/
│   ├── group/
│   ├── global/
│   └── patterns/
│
└── feedback/
```

Assim, um projeto específico pode possuir conhecimento ainda incerto sem contaminar a inteligência compartilhada do Harness.

O resultado é que o sistema passa a evoluir de um simples pipeline de documentação para um **motor incremental de entendimento do legado**:

```text
Projeto 1
    ↓
Scan
    ↓
Conhecimento validado
    ↓
Internal RAG
    ↓
Projeto 2
    ↓
Scan mais contextualizado
    ↓
Novo conhecimento
    ↓
Validation
    ↓
Internal RAG enriquecido
    ↓
Projeto 3
    ↓
Entendimento progressivamente mais preciso
```

Essa etapa também será muito útil quando o Harness evoluir para SDD, porque o agente `spec` poderá consultar não apenas o código atual do projeto, mas todo o **conhecimento validado acumulado sobre domínios, integrações, padrões COBOL, dados e arquitetura do ecossistema**.
