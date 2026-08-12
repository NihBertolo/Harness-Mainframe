# Fast Profile

## Objetivo

Perfil destinado a tarefas simples, repetitivas e de alto volume.

## Tier

```text
FAST
```

## Capabilities Required

```yaml
requirements:
  structured-output: true
  classification: high
  extraction: high

preferences:
  low-latency: true
  low-cost: true
```

## Recommended Tasks

* Discovery.
* File Classification.
* Inventory.
* Metadata Extraction.
* Indexing.
* Tagging.
* Simple Normalization.

## Restrictions

Não utilizar para:

* Regras de negócio.
* Arquitetura.
* Correlação complexa.
* Inferências críticas.
* Conflitos de conhecimento.
