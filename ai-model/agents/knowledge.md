# Knowledge Agent

## Objetivo

Consolidar os resultados do Scan em conhecimento estruturado para consumo por agentes e pelo Internal RAG.

## Responsabilidades

- Normalização.
- Deduplicação.
- Classificação.
- Relacionamento.
- Indexação.
- Extração de entidades.
- Consolidação de evidências.

## Knowledge Types

```text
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
```

Scope
LOCAL
GROUP
GLOBAL
PATTERN
Regra

Conhecimento não validado pode existir como:

CANDIDATE

mas não deve ser automaticamente promovido ao conhecimento global.

Model Requirement
profile: balanced
tier: BALANCED

Escalar para REASONING em conflitos ou deduplicação complexa.