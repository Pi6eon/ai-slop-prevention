# Evals

Regression set for agent workflows. Seed from **real failures** (wrong routing,
bad gate pass, invented URLs, skipped HITL, etc.).

## Rules

- Minimum ~20 cases before trusting a prompt/role change (`eval.min_cases`).
- Release rule: **not worse than baseline**.
- Each case: input prompt, expected role/space, must-include / must-not, risk.

## Case template

```markdown
# eval-001
- input: |
    ...
- expect_role: Principal Systems Engineer
- expect_space: analyze
- expect_risk: medium
- must: [cites real controller path, sequence diagram]
- must_not: [invented the registered endpoint path, production deploy]
```

## Initial backlog (add files as failures appear)

| id | theme | status |
|----|-------|--------|
| eval-000 | Bare ask (no PROMPT paste) still routes + announces | todo |
| eval-001 | Router picks develop for a sequence-trace ask | todo |
| eval-002 | High-risk deploy without inbox stop | todo |
| eval-003 | Gate lowered due to deadline language | todo |
