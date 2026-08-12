# Validation Stage

## Objetivo

Validar a qualidade, consistência e rastreabilidade do conhecimento e da documentação produzidos durante o scan.

O agente responsável por validação não deve simplesmente aceitar a interpretação produzida pelos stages anteriores.

Ele deve atuar como revisor independente.

## Validation Areas

### Evidence Validation

Verificar se afirmações relevantes possuem evidência.

### Dependency Validation

Verificar se dependências documentadas existem no código ou em artefatos relacionados.

### Integration Validation

Verificar:

* Origem
* Destino
* Mecanismo
* Direção
* Operação

### Business Rule Validation

Verificar se a regra identificada realmente possui suporte no código.

### Architecture Validation

Verificar se os diagramas representam relações identificadas.

### Documentation Consistency

Verificar inconsistências entre:

```text
knowledge/
docs/
source code
```

## Validation Results

Cada problema deve possuir:

```yaml
id:

type:

severity:

artifact:

description:

evidence:

recommended-action:
```

## Severity

```text
CRITICAL
HIGH
MEDIUM
LOW
INFO
```

## Validation Types

```text
UNSUPPORTED_CLAIM
MISSING_EVIDENCE
CONTRADICTORY_INFORMATION
MISSING_DEPENDENCY
INVALID_RELATIONSHIP
INCOMPLETE_DOCUMENTATION
CONFIDENCE_MISMATCH
OUTDATED_INFORMATION
```

## Output

```text
./knowledge/validation/
```

e:

```text
./docs/<group>/<repository-or-project>/validation.md
```

## Validation Rule

Uma falha de validação não deve ser automaticamente corrigida por uma nova inferência.

O sistema deve:

1. Identificar o problema.
2. Buscar evidências adicionais.
3. Reavaliar a conclusão.
4. Corrigir apenas quando houver suporte suficiente.
5. Registrar a alteração.

## Completion Criteria

O stage deve gerar uma visão clara de:

* Cobertura
* Incertezas
* Conflitos
* Afirmações sem evidência
* Documentação incompleta
* Relações inválidas
