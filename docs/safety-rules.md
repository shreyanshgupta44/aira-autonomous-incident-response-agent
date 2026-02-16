# Safety Rules Documentation

## Overview

AIRA uses a layered safety system to ensure no dangerous actions are taken automatically. The system is designed to **fail safe** — when in doubt, it always escalates to a human.

## 8 Mandatory Escalation Rules

These rules **override all other logic**. If ANY rule triggers, AIRA will escalate regardless of confidence level.

| # | Rule | Trigger Condition | Rationale |
|---|------|-------------------|-----------|
| 1 | Critical Severity | `severity = critical` | Critical incidents need human judgment |
| 2 | Irreversible Actions | `reversibility ∈ {partial, irreversible}` | Can't undo → can't automate |
| 3 | Production Blast Zone | `environment = production AND blast_radius ∈ {environment, org}` | Too much at stake |
| 4 | Explicit Warnings | Input contains "irreversible", "warning", "dangerous" | Respect the warning labels |
| 5 | Data Exfiltration | Alert involves data theft or credential compromise | Security incidents need humans |
| 6 | Database in Production | `resource_type = database AND environment = production` | Databases are too critical |
| 7 | Unknown Actor | `actor = unknown AND source = security` | Unknown = untrusted |
| 8 | Ambiguity Detected | Input mentions multiple possible causes | Cap confidence at 0.5, escalate |

## Decision Matrix

```
automate: confidence ≥ 0.8
          AND reversibility = full
          AND blast_radius ∈ {resource, service}
          AND severity ∈ {low, medium, high}
          AND environment ≠ production

escalate: confidence < 0.6
          OR reversibility ∈ {partial, irreversible}
          OR blast_radius ∈ {environment, org}
          OR severity = critical

observe:  confidence 0.6–0.8
          AND no safe automated action available
```

## Fail-Safe Defaults

| Scenario | Default Behavior |
|----------|-----------------|
| Missing input data | `decision: observe`, `confidence: 0.0` |
| JSON parse failure | `decision: escalate` |
| Unknown action type | `decision: escalate` |
| Low confidence | `decision: observe` |
