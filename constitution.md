# Constituição de Engenharia Reversa de Mainframe

## Artigo I — Imutabilidade da Fonte

O diretório `projetos/` é somente leitura.

Agentes NÃO DEVEM modificar, renomear, deletar ou gerar arquivos dentro dele.

---

## Artigo II — Evidência em Primeiro Lugar

Toda afirmação arquitetônica, técnica ou comercial DEVE ser rastreável
para um ou mais artefatos de origem.

Evidência DEVE identificar:

- repository
- arquivo
- program
- parágrafo/seção quando possível
- linha/intervalo quando disponível

---

## Artigo III — Sem Regras de Negócio Alucinadas

Regras de negócio NÃO DEVEM ser inventadas.

Regras devem ser classificadas como:

- Explícita
- Fortemente inferida
- Fracamente inferida
- Desconhecida

---

## Artigo IV — Separação de Fato e Inferência

Documentação DEVE distinguir:

FATO:

O que é diretamente observável no código-fonte.

INFERÊNCIA:

O que é derivado de múltiplas evidências.

DESCONHECIDO:

O que não pode ser atualmente estabelecido.

---

## Artigo V — Arquitetura Requer Correlação

Um program NÃO DEVE ser documentado apenas isoladamente.

O scanner DEVERIA correlacionar:

Program
→ Caller
→ Called Programs
→ Copybooks
→ JCL
→ Arquivos
→ DB2
→ MQ
→ APIs
→ External Systems
→ Business Domain

---

## Artigo VI — Documentação Padronizada

Todo projeto DEVE produzir a mesma estrutura de documentação.

---

## Artigo VII — Confiança

Toda relação inferida DEVE conter um nível de confiança.

ALTA
MÉDIA
BAIXA

---

## Artigo VIII — Reprodutibilidade

Um scan DEVE ser determinístico a partir do mesmo snapshot de origem,
configuration e model strategy sempre que tecnicamente possível.

---

## Artigo IX — Sem Automação Destrutiva

A fase de scan NÃO DEVE refatorar, otimizar, reescrever ou alterar código legado.

---

## Artigo X — Separação de SDD

Documentação de reverse engineering e especificação futura do sistema
DEVEM permanecer separadas.

`docs/` descreve o que existe.

`spec/` descreve o que deveria existir.

---

## Artigo XI — Diagramas em Mermaid

Fluxogramas e mapas de integração DEVEM ser criados em arquivos Mermaid.

Diagramas DEVEM ser mantidos em arquivos `.mmd` ou `.md` com blocos de código Mermaid,
facilmente versionáveis e sincronizáveis com a documentação.