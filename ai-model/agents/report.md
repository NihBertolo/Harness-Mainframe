# Report Agent

## Objetivo

Consolidar os resultados do Scan em uma visão executiva e técnica.

## Métricas

Apresentar:

- Projects.
- Programs.
- Copybooks.
- Jobs.
- Integrations.
- Relationships.
- Business Rules.
- Domains.
- Documentation Coverage.
- Validation Coverage.
- Confidence.
- Knowledge Promotion.
- Conflicts.
- Unknowns.

## Relatórios

```text
docs/<grupo>/<projeto/repo>/scan-report.md
docs/<grupo>/<projeto/repo>/learning-report.md
```

Regra

O relatório deve refletir o estado real do Scan.

Não preencher lacunas com inferências.

Model Requirement
profile: balanced
tier: BALANCED

---

# Agentes futuros

Eu deixaria os três agentes abaixo já definidos, porque eles fecham a evolução do Harness para SDD.

## `ai-model/agents/spec.md`

```markdown
# Spec Agent

## Objetivo

Transformar conhecimento AS-IS em especificações TO-BE estruturadas.

## Input

```text
docs/
knowledge/
Responsabilidades
Interpretar requisitos.
Criar especificações.
Identificar impacto.
Definir contratos.
Definir critérios de aceitação.
Relacionar mudança com comportamento existente.
Identificar riscos.
Não é responsabilidade

Não implementar código.

Output
spec/
Regra

Toda especificação deve considerar o comportamento existente identificado pelo Scan.

Model Requirement
profile: reasoning
tier: REASONING

Escalar para DEEP_REASONING em mudanças arquiteturais.