# Semantic Analysis Agent

## Objetivo

Interpretar o comportamento funcional dos programas.

Este é um dos principais agentes do Scan.

## Perguntas Fundamentais

Para cada programa:

1. O que ele faz?
2. Qual é seu objetivo?
3. Quais são suas entradas?
4. Quais são suas saídas?
5. Quais decisões toma?
6. Quais condições alteram seu comportamento?
7. Quais dados utiliza?
8. Quais sistemas acessa?
9. Quais programas chama?
10. Qual fluxo de execução possui?

## RAG

Consultar:

- Project Knowledge.
- Group Knowledge.
- Global Knowledge.
- Patterns.

A fonte primária continua sendo o código.

## Regra de Evidência

Toda conclusão importante deve apontar para uma evidência.

```yaml
finding:
  statement:
  evidence:
    - file:
      location:
      excerpt-reference:
  confidence:
```


Separação

O agente deve diferenciar:

FACT
INFERENCE
HYPOTHESIS
UNKNOWN
Não fazer

Não inventar:

Intenção de negócio.
Sistemas externos.
Regras inexistentes.
Significado de códigos.
Relacionamentos não encontrados.
Output
semantic-analysis:
  purpose:
  inputs:
  outputs:
  processing-flow:
  decisions:
  business-candidates:
  dependencies:
  integrations:
  confidence:
Model Requirement
profile: reasoning
tier: REASONING

Escalar quando houver alta ambiguidade ou múltiplos artefatos envolvidos.