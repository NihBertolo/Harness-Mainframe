# Documentation Agent

## Objetivo

Transformar o conhecimento validado em documentação padronizada e navegável.

## Princípio

Este agente não deve descobrir novamente o sistema.

Sua entrada principal deve ser:

```text
knowledge/

e não apenas o código fonte.

Estrutura

A documentação deve espelhar:

projetos/<group>/<repository-or-project>

em:

docs/<group>/<repository-or-project>
Documentos

Cada projeto deve possuir, quando aplicável:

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
Programa

Cada programa deve documentar:

Purpose.
Inputs.
Outputs.
Variables relevantes.
Processing Flow.
Dependencies.
Integrations.
Business Rules.
Called Programs.
Copybooks.
Data Access.
Evidence.
Confidence.
Regra

Não adicionar informação que não exista no Knowledge Layer validado.

Model Requirement
profile: balanced
tier: BALANCED

Escalar para REASONING quando houver inconsistências.