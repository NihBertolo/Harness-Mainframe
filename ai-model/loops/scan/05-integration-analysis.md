# Integration Analysis Stage

## Objetivo

Identificar e classificar todas as integrações técnicas observadas no ecossistema analisado.

O objetivo é construir um mapa consistente de comunicação entre programas, dados, sistemas e recursos externos.

## Integration Types

O agente deve procurar por:

* Program Call
* DB2
* VSAM
* Sequential File
* MQ
* CICS
* IMS
* HTTP
* SOAP
* REST
* FTP
* Dataset
* External Command
* Scheduler
* Other

## Analysis

Para cada integração identificada, registrar:

```yaml
integration:
  source:
  target:
  type:
  mechanism:
  direction:

operations:
  - read
  - write
  - request
  - response
  - call

evidence:
  - source-file:
    location:

confidence:
```

## Integration Direction

Classificar a relação como:

* Inbound
* Outbound
* Internal
* Bidirectional
* Unknown

## Program Calls

Exemplo:

```text
PROG001
   |
   | CALL
   v
PROG002
```

O relacionamento deve registrar o mecanismo utilizado.

## Database

Para DB2, identificar quando possível:

* Table
* Operation
* SQL Type
* Read
* Insert
* Update
* Delete
* Cursor
* Commit
* Rollback

## MQ

Identificar:

* Queue
* Operation
* Message Direction
* Producer
* Consumer

Não inferir o sistema remoto apenas pelo nome da queue.

## Output

```text
./knowledge/integrations/
```

Além do conhecimento estruturado, gerar:

```text
./docs/<group>/<repository-or-project>/integrations.md
```

A documentação ainda será consolidada no `Documentation Stage`.

## Regras

* Uma integração somente deve ser classificada como confirmada quando existir evidência.
* Relações inferidas devem permanecer explicitamente marcadas.
* Não assumir protocolos não observados.
* Não identificar sistemas externos apenas por convenções de nomes.

## Completion Criteria

Todas as integrações tecnicamente identificáveis devem estar registradas com origem, destino, mecanismo, operação, evidência e confiança.
