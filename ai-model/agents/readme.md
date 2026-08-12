# Fallback Profile

## Objetivo

Definir o comportamento quando o modelo primário não estiver disponível ou não atingir os critérios mínimos de qualidade.

## Fallback Order

```text
Same Capability
        ↓
Equivalent Capability
        ↓
Higher Capability
        ↓
REVIEW_REQUIRED
```

## Rules

Nunca degradar silenciosamente uma tarefa crítica.

Exemplo:

```text
DEEP_REASONING
      ↓ unavailable
REASONING
```

Só é permitido quando:

```text
task-complexity <= HIGH
```

Caso contrário:

```text
status: BLOCKED
reason: REQUIRED_CAPABILITY_UNAVAILABLE
```

## Retry

```yaml
retry:
  same-model: 1
  alternative-model: 1
  escalation: 1
```

Após os limites:

```text
REVIEW_REQUIRED
```
