# Harness Mainframe

Plataforma de descoberta, análise, documentação e modernização de sistemas Mainframe legados.

## Visão Geral

**Harness** é um framework normativo e automatizado para transformar código Mainframe legado em conhecimento estruturado, rastreável, validado e reutilizável.

A plataforma analisa sistemas complexos (COBOL, JCL, Copybooks, DB2, VSAM, CICS, MQ) respondendo não apenas:

> "O que este programa faz?"

mas também:

> "Onde está inserido no ecossistema?"
> "Quem o executa?"
> "Com quais sistemas se integra?"
> "Qual domínio de negócio representa?"
> "Quais impactos possui na arquitetura?"

---

## 🎯 Objetivos Principais

- **Descoberta Automatizada**: Identificar e classificar todos os artefatos Mainframe
- **Análise Estrutural**: Interpretar estrutura interna (COBOL, data divisions, control flow)
- **Análise Semântica**: Compreender comportamento funcional e fluxos de negócio
- **Mapeamento de Integrações**: Descobrir conexões internas e externas
- **Documentação Padronizada**: Gerar documentação estruturada e rastreável
- **Gestão de Conhecimento**: Consolidar e reutilizar conhecimento através de RAG
- **Validação Independente**: Validar análises com múltiplos modelos e raciocínios

---

## 📋 Estrutura do Projeto

```
Harness Mainframe/
│
├── harness_scan.md                 # Contrato normativo (SINGLE SOURCE OF TRUTH)
├── README.md                        # Este arquivo
│
├── projetos/                        # Artefatos a serem analisados
│   ├── grupo-a/
│   │   ├── repo-mainframe-01/
│   │   └── repo-mainframe-02/
│   └── grupo-b/
│
├── docs/                            # Documentação AS-IS (produzida pelo Harness)
│   ├── architecture.md              # Visão macro da arquitetura
│   ├── system-landscape.md          # Mapa dos sistemas
│   ├── integrations.md              # Mapa de integrações
│   ├── scan-report.md               # Relatório consolidado
│   └── <group>/<repoOrProject>/     # Documentação por projeto
│
├── spec/                            # Especificações TO-BE (futuro)
│
├── knowledge/                       # Conhecimento estruturado e validado
│   ├── local/                       # Conhecimento específico por projeto
│   ├── group/                       # Conhecimento compartilhado por grupo
│   ├── global/                      # Conhecimento validado para todo ecossistema
│   ├── patterns/                    # Padrões generalizados
│   ├── business-rules/              # Regras de negócio
│   ├── domains/                     # Domínios de negócio
│   ├── glossary/                    # Glossário técnico
│   └── candidates/                  # Conhecimento em validação
│
└── ai-model/                        # Configuração de modelos de IA
    ├── routing/                     # Matriz de roteamento de modelos
    ├── profiles/                    # Perfis de execução
    └── agents/                      # Definições de agentes especializados
```

---

## 🤖 Componentes Principais

### Agentes Especializados

O Harness utiliza 13 agentes especializados, cada um com responsabilidade clara:

| Agente | Objetivo | Modelo |
|--------|----------|--------|
| **Discovery** | Descobrir e classificar artefatos | FAST |
| **Inventory** | Construir inventário técnico | FAST → BALANCED |
| **Structural Analysis** | Interpretar estrutura interna | REASONING |
| **Semantic Analysis** | Interpretar comportamento funcional | REASONING |
| **Integration Analysis** | Descobrir integrações | REASONING |
| **Business Analysis** | Extrair regras de negócio | REASONING |
| **Correlation** | Correlacionar artefatos | REASONING → DEEP_REASONING |
| **Architecture** | Construir macro arquitetura | REASONING → DEEP_REASONING |
| **Documentation** | Gerar documentação padronizada | BALANCED → REASONING |
| **Knowledge** | Consolidar e normalizar conhecimento | BALANCED → REASONING |
| **Validator** | Validar independentemente resultados | REASONING |
| **Learning Feedback** | Retroalimentar RAG | REASONING → DEEP_REASONING |
| **Report** | Gerar visão consolidada | BALANCED |

### Tiers de Modelos

- **FAST**: Discovery, Classification, Inventory
- **BALANCED**: Documentation, Summaries, Reports
- **REASONING**: COBOL Analysis, Semantic Analysis, Validation
- **DEEP_REASONING**: Macro Architecture, Cross-Project Correlation
- **SPECIALIZED**: Embeddings, Vision, Structured Extraction

---

## 🔄 Pipeline de Execução

O Harness executa em 16 estágios controlados:

```
INIT
  ↓
DISCOVERY          ← Descobrir artefatos
  ↓
INVENTORY          ← Inventário técnico
  ↓
STRUCTURAL_ANALYSIS ─┐
SEMANTIC_ANALYSIS   ├─→ INTEGRATION_ANALYSIS
BUSINESS_ANALYSIS  ─┘
  ↓
CORRELATION        ← Correlacionar descobertas
  ↓
ARCHITECTURE       ← Macro arquitetura
  ↓
KNOWLEDGE_CONSOLIDATION  ← Normalizar & deduplicate
  ↓
DOCUMENTATION     ← Gerar documentação
  ↓
VALIDATION        ← Validar independentemente
  ├─ PASS → LEARNING_FEEDBACK
  ├─ PASS_WITH_WARNINGS → LEARNING_FEEDBACK
  └─ FAIL/REVIEW_REQUIRED → RE-ANALYSIS
  ↓
LEARNING_FEEDBACK  ← Retroalimentar Internal RAG
  ↓
REPORT            ← Relatório consolidado
  ↓
FINALIZE          ← Marcar como concluído
```

---

## 📐 Princípios Fundamentais

### 1. **Evidence First**
Toda conclusão relevante deve possuir evidência. Classificação obrigatória:
- FACT (com evidência direta)
- INFERENCE (com correlação)
- HYPOTHESIS (com indicios)
- UNKNOWN (sem evidência)

### 2. **Source of Truth**
Hierarquia de confiabilidade:
1. Source Code
2. Explicit Configuration
3. Execution Artifacts
4. Validated Knowledge
5. Previous Documentation
6. Model Inference

### 3. **No Silent Inference**
Nunca transformar inferência em fato silenciosamente. Sempre classificar e documentar.

### 4. **No Hallucinated Architecture**
Não criar sistemas, APIs, databases, integrações sem evidência suficiente.

### 5. **No Silent Conflict Resolution**
Conflitos explícitos devem ser registrados, nunca resolvidos automaticamente.

### 6. **Idempotency**
Mesmo Scan sobre mesmos artefatos não deve:
- Duplicar conhecimento
- Alterar silenciosamente conclusões
- Criar documentação duplicada

### 7. **Cost-Aware AI**
Usar o menor modelo capaz de realizar a tarefa com qualidade suficiente.

---

## 📊 Gestão de Conhecimento

### Knowledge Lifecycle

```
CANDIDATE          → Informação recém-descoberta
  ↓
VALIDATED          → Confirmada por evidência independente
  ↓
REUSABLE           → Útil para outros scans
  ↓
ESTABLISHED        → Consolidada para uso global
```

### Knowledge Levels

- **LOCAL**: Específico de um projeto
- **GROUP**: Compartilhado entre projetos do mesmo grupo
- **GLOBAL**: Válido para todo o ecossistema (apenas validado)
- **PATTERN**: Conhecimento generalizado e reutilizável

### RAG (Retrieval-Augmented Generation)

O Internal RAG:
- Recupera conhecimento existente
- Acelera análise de novos artefatos
- Identifica padrões recorrentes
- Detecta inconsistências
- Melhora continuamente a cada Scan

---

## 📖 Documentação Padrão

Cada projeto inclui:

```
docs/<group>/<repoOrProject>/
├── README.md                    # Visão geral do projeto
├── architecture.md              # Arquitetura técnica
├── business-domain.md           # Domínios de negócio
├── integrations.md              # Mapa de integrações
├── data.md                      # Estrutura de dados
├── execution.md                 # Fluxos de execução
├── dependencies.md              # Dependências externas
│
├── programs/
│   ├── PROG001.md              # Documentação por programa
│   └── PROG002.md
│
├── copybooks/
│   └── CUSTOMER.md             # Estrutura de copybooks
│
├── jobs/
│   └── JOB001.md               # Definição de jobs
│
└── rules/
    └── <rule>.md               # Regras de negócio
```

### Documentação de Programa

Cada programa documenta:
1. Overview e purpose
2. Domínio de negócio
3. Inputs e outputs
4. Variáveis e tipos de dados
5. Control flow
6. Programas chamados
7. Copybooks utilizados
8. Acesso a dados
9. Integrações
10. Regras de negócio implementadas
11. Dependências
12. Evidências e nível de confiança

---

## ⚙️ Modelo de Roteamento

O Harness seleciona automaticamente o modelo mais apropriado baseado em:

- **Tarefa**: Tipo de análise necessária
- **Complexidade**: LOW, MEDIUM, HIGH, VERY_HIGH
- **Risco**: LOW, MEDIUM, HIGH, CRITICAL
- **Contexto**: Tamanho e complexidade do contexto
- **Capabilidades Requeridas**: Análise COBOL, Semantic, etc.

### Matriz de Roteamento

| Estágio | Modelo Primário | Escalação |
|---------|-----------------|-----------|
| Discovery | FAST | BALANCED |
| Inventory | FAST | BALANCED |
| Structural Analysis | REASONING | DEEP_REASONING |
| Semantic Analysis | REASONING | DEEP_REASONING |
| Integration Analysis | REASONING | DEEP_REASONING |
| Correlation | REASONING | DEEP_REASONING |
| Architecture | REASONING | DEEP_REASONING |
| Documentation | BALANCED | REASONING |
| Validation | REASONING | DEEP_REASONING |

---

## 🔍 Validação e Qualidade

### Validator Agent

Valida independentemente:
- Alinhamento com source code
- Evidências suficientes
- Consistência de análise
- Integração e arquitetura
- Regras de negócio
- Documentação sem claims infundados

### Quality Gates

O Scan falha ou solicita revisão quando:
- ❌ Evidência crítica ausente
- ❌ Conflitos não resolvidos
- ❌ Arquitetura não suportada
- ❌ Falha de validação crítica
- ❌ Documentação inconsistente
- ❌ Modelo requerido indisponível

---

## 📚 Saiba Mais

Para documentação completa e detalhada, consulte:

- **[harness_scan.md](harness_scan.md)** - Contrato normativo completo (SINGLE SOURCE OF TRUTH)
  - Princípios fundamentais
  - Definições de todos os 13 agentes
  - Pipeline de execução
  - Gestão de conhecimento
  - Padrões de documentação
  - Casos de uso

- **[constitution.md](constitution.md)** - Constituição do projeto

- **docs/** - Documentação gerada
  - `docs/architecture.md` - Visão arquitetural consolidada
  - `docs/integrations.md` - Mapa de integrações
  - `docs/system-landscape.md` - Paisagem de sistemas

---

## 🚀 Começando

### Pré-requisitos

- Python 3.10+
- Acesso aos sistemas Mainframe (COBOL, JCL, etc.)
- Modelos de IA configurados (OpenAI, Anthropic, etc.)

### Estrutura de Diretórios Mínima

```bash
# Criar estrutura básica
mkdir -p projetos/{grupo-a,grupo-b}
mkdir -p docs
mkdir -p knowledge/{local,group,global,patterns}
mkdir -p ai-model

# Adicionar código/artefatos Mainframe
cp seu-codigo-cobol projetos/grupo-a/repo-mainframe-01/
```

### Executar Scan

```bash
# Inicializar projeto
harness init

# Executar scan completo
harness scan --project=grupo-a/repo-mainframe-01

# Executar scan incremental (apenas mudanças)
harness scan --incremental --project=grupo-a/repo-mainframe-01

# Executar com perfil específico
harness scan --profile=deep-reasoning --project=grupo-a/repo-mainframe-01
```

### Outputs Esperados

Após execução bem-sucedida:

✅ `docs/` - Documentação completa
✅ `knowledge/` - Conhecimento estruturado
✅ `docs/scan-report.md` - Relatório de execução
✅ `docs/architecture.md` - Visão arquitetural
✅ `docs/integrations.md` - Mapa de integrações

---

## 🔐 Segurança

O Harness **nunca** expõe:
- Credentials
- Secrets
- Tokens
- Passwords
- Private keys
- Sensitive connection strings

Artefatos sensíveis são mascarados na documentação e no Knowledge Layer.

---

## 📊 Métricas e Relatórios

Cada Scan gera:

**docs/scan-report.md**
- Projetos analisados
- Total de programas, copybooks, jobs
- Integrações descobertas
- Relacionamentos mapeados
- Regras de negócio extraídas
- Domínios identificados
- Cobertura de documentação
- Nível de confiança geral
- Conflitos não resolvidos
- Incógnitas (UNKNOWN)

**docs/learning-report.md**
- Novo conhecimento descoberto
- Conhecimento promovido para GLOBAL
- Padrões recorrentes
- Correções necessárias
- Recomendações de modernização

---

## 🔄 Feedback Loop

O Harness melhora continuamente:

```
SCAN
  ↓
KNOWLEDGE CONSOLIDADO
  ↓
DOCUMENTAÇÃO GERADA
  ↓
VALIDAÇÃO
  ↓
APRENDIZAGEM
  ↓
INTERNAL RAG ATUALIZADO
  ↓
PRÓXIMO SCAN (com mais contexto)
```

Cada execução aproveita e melhora o conhecimento coletado anteriormente.

---

## 🛠️ Perfis de Execução

### Fast Profile
- Modelo: FAST
- Foco: Discovery e Inventory
- Tempo: Mínimo
- Cobertura: Básica

### Balanced Profile
- Modelo: BALANCED
- Foco: Documentação e Relatórios
- Tempo: Médio
- Cobertura: Equilibrada

### Reasoning Profile
- Modelo: REASONING
- Foco: Análise Semântica e Integrações
- Tempo: Maior
- Cobertura: Completa

### Deep Reasoning Profile
- Modelo: DEEP_REASONING
- Foco: Arquitetura Macro e Correlações Cross-Project
- Tempo: Máximo
- Cobertura: Muito Completa

---

## 📝 Licença

Projeto desenvolvido internamente para análise de sistemas Mainframe.

---

## 📞 Suporte

Para dúvidas ou issues:

1. Consulte [harness_scan.md](harness_scan.md) - Documentação normativa completa
2. Verifique `docs/scan-report.md` - Últimas análises executadas
3. Consulte `knowledge/global/` - Conhecimento consolidado

---

## 📌 Última Atualização

Documentação: **2026-08-12**
Versão: **1.0**
Status: **Operacional**

---

**Harness Mainframe** - Transformando código legado em conhecimento estruturado.
