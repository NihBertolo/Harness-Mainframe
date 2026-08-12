# Business Analysis Stage

## Objetivo

Identificar regras de negócio, conceitos, capacidades e possíveis domínios a partir das evidências encontradas no código e nas relações arquiteturais.

Este stage não deve inventar uma taxonomia de negócio.

O domínio deve emergir das evidências disponíveis.

## Input

```text
./knowledge/semantic/
./knowledge/relationships/
./knowledge/integrations/
./knowledge/structure/
```

## Business Rule Extraction

Cada regra identificada deve possuir:

```markdown
# BR-XXX

## Description

Descrição da regra.

## Classification

Explicit
Strongly Inferred
Weakly Inferred

## Evidence

Arquivos e estruturas que sustentam a regra.

## Affected Programs

Programas envolvidos.

## Inputs

Variáveis ou dados utilizados.

## Outputs

Resultados produzidos.

## Confidence

HIGH
MEDIUM
LOW
```

## Domain Identification

O agente deve analisar:

* Entidades
* Tabelas
* Arquivos
* Variáveis
* Regras
* Mensagens
* Programas relacionados
* Fluxos

Possíveis domínios podem ser identificados como:

```text
Customer
Account
Credit
Collection
Payment
Transaction
Fraud
Insurance
Other
Unknown
```

Essas categorias não são obrigatórias.

## Business Capability

Sempre que possível, identificar capacidades como:

```text
Customer Validation
Payment Processing
Debt Collection
Contract Management
Transaction Processing
```

Capacidades devem possuir evidência suficiente.

## Output

```text
./knowledge/business-rules/
./knowledge/domains/
./knowledge/glossary/
```

## Regras

* Não classificar um domínio baseado exclusivamente no nome de um programa.
* Uma regra técnica não deve ser automaticamente classificada como regra de negócio.
* Validações de infraestrutura devem ser diferenciadas de regras funcionais.
* Não assumir significado de códigos sem evidência.
* Termos ambíguos devem entrar no glossário como `Unknown` quando necessário.

## Completion Criteria

O stage deve produzir:

* Regras identificadas
* Conceitos recorrentes
* Glossário inicial
* Capacidades identificadas
* Relação entre regras e programas
* Domínios com nível de confiança
