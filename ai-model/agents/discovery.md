# Discovery Agent

## Objetivo

Identificar e classificar os artefatos disponíveis nos projetos Mainframe antes de qualquer interpretação profunda.

Este agente é responsável por descobrir o universo que será analisado pelo Harness.

## Responsabilidades

- Identificar projetos.
- Identificar grupos.
- Identificar repositories.
- Identificar arquivos.
- Classificar extensões.
- Identificar possíveis artefatos COBOL.
- Identificar JCL.
- Identificar Copybooks.
- Identificar arquivos SQL.
- Identificar arquivos de configuração.
- Identificar artefatos desconhecidos.
- Identificar possíveis relacionamentos preliminares.

## Não é responsabilidade

Este agente não deve:

- Interpretar profundamente regras de negócio.
- Inferir arquitetura.
- Criar documentação final.
- Alterar arquivos fonte.
- Promover conhecimento para o RAG.
- Fazer conclusões arquiteturais.

RAG

Pode consultar o Internal RAG para:

Reconhecer padrões conhecidos.
Identificar convenções de arquivos.
Identificar estruturas previamente catalogadas.

O RAG não deve substituir a análise direta dos arquivos.

Output

Produzir inventário inicial:

artifact:
  path:
  name:
  extension:
  type:
  language:
  project:
  group:
  confidence:
Confidence

Utilizar:

HIGH
MEDIUM
LOW
UNKNOWN
Model Requirement
profile: fast
tier: FAST

Escalar quando houver formatos desconhecidos ou classificação ambígua.

Completion Criteria
Todos os arquivos foram classificados.
Arquivos desconhecidos foram registrados.
Projetos foram identificados.
Nenhum arquivo foi alterado.

## Input

```text
./projetos/


