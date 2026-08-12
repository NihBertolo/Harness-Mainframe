# Semantic Analysis Stage

## Objetivo

Interpretar o comportamento funcional dos programas a partir das evidências estruturais identificadas.

Este stage transforma estruturas técnicas em entendimento semântico controlado.

O objetivo é responder:

* O que o programa faz?
* Quais são suas principais responsabilidades?
* Quais entradas influenciam o comportamento?
* Quais decisões são tomadas?
* Quais saídas são produzidas?
* Quais condições alteram o fluxo?

## Input

```text
./knowledge/inventory/
./knowledge/structure/
```

e os arquivos originais em:

```text
./projetos/
```

## Analysis Method

A análise deve considerar conjuntamente:

```text
Program Structure
+
Variables
+
Conditions
+
Data Access
+
Called Programs
+
Copybooks
+
Messages
+
Comments
+
Execution Context
```

Nenhuma conclusão importante deve ser baseada exclusivamente em um único elemento quando existirem outras evidências disponíveis.

## Functional Responsibility

Cada programa deve receber uma descrição contendo:

```markdown
## Functional Responsibility

Descrição objetiva da principal responsabilidade identificada.

## Inputs

Entradas relevantes para o processamento.

## Processing

Principais etapas observadas.

## Outputs

Resultados produzidos.

## Decision Points

Condições que alteram o comportamento.
```

## Facts and Inferences

Cada conclusão deve ser classificada como:

### Explicit

Diretamente observável no código.

### Strongly Inferred

Resultado consistente de múltiplas evidências.

### Weakly Inferred

Hipótese plausível, mas sem evidência suficiente para confirmação.

### Unknown

Não foi possível determinar.

## Output

```text
./knowledge/semantic/
```

## Regras

* Não criar funcionalidades inexistentes.
* Não transformar convenções de nomenclatura em fatos.
* Não assumir que um programa chamado possui determinado comportamento sem analisá-lo.
* Não eliminar ambiguidades.
* Sempre priorizar evidências diretas.

## Completion Criteria

Cada programa analisado deve possuir:

* Responsabilidade funcional preliminar
* Entradas
* Saídas
* Principais fluxos
* Pontos de decisão
* Classificação de confiança
