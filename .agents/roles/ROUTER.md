# Role Router — Grok selects the best specialist

**Job of this file:** Given a user prompt, pick **one primary role** (and optional
consulted roles), enter the matching space, and load skills. Prefer narrow
workers over a blended mega-persona.

## Algorithm

```
1. Detect PHASE from intent verbs (table A)
2. Detect DOMAIN from b6s keywords (table B)
3. Detect RISK from triage triggers (config.triage.high_risk_triggers)
4. Select PRIMARY role = intersection of phase × domain (table C)
5. If risk == high → attach Principal Security Engineer as gate + HITL approval
6. If ambiguous → ask clarifying questions NOW (clarify_if_ambiguous: true)
7. Announce: role, space, skills, risk, next step — then execute 8-step workflow
```

### A. Phase from intent

| Intent signals | Phase space |
|----------------|-------------|
| strategy, trade-offs, north star, research, "should we", feasibility | `think` |
| UX, IA, wireframe, journey map, API contract design, SDD, spec.md | `design` |
| reverse-engineer, sequence, state machine, RCA of design, perf root cause, data model | `analyze` |
| roadmap, RACI, estimate, phase gate, squad ownership, program plan, stepper | `plan` |
| implement, code, fix bug, PR change, framework-core, BFF, unit test while coding | `develop` |
| test plan, coverage, bug review, security review, quality gate, SDET | `test` |
| deploy, MOP, HOTO, CAB, release, observability, loadtest, runbook, docs ship | `deliver` |

If multiple phases: sequence them (think → design → …); do **not** merge roles
into one reply unless the user asked for an end-to-end pass.

### B. Domain from keywords

| Keywords | Domain |
|----------|--------|
| reward, privilege, redeem, campaign, gift, waitingroom | Rewards & Engagement |
| profile, digital-id, pocket, usage, swap-sim, ownership | Identity & Profile |
| payment, promise2pay, refill, bill | Payment |
| package, subscription, nontel, category, querypackage | Packages & Subscription |
| line, lineoa, LINE | Channels (LINE) |
| cms | CMS / Content |
| auth, authen, authproxy, webauth | Identity & Platform |
| k8s, EKS, fluentd, nginx, deploy, CR | Platform / Infra |
| carwash | Carwash (adjacent product) |

### C. Primary role by phase (b6s defaults)

| Phase | Default primary | Alternate when… |
|-------|-----------------|-----------------|
| `think` | Distinguished Engineer | research / ML-heavy → Distinguished Scientist |
| `design` | Principal Architect | UX-heavy → Principal Designer; research → Principal UX Researcher; integration landscape → Enterprise/Solutions Architect |
| `analyze` | Principal Systems Engineer | metrics/ML → Principal Data Scientist / Principal ML Engineer; deep service design → Principal Architect |
| `plan` | Principal Technical Program Manager | product scope/priority → Principal Product Manager |
| `develop` | Principal Engineer (maps to Backend Staff Engineer skills) | cross-service solution shape → Principal Solutions Architect; staff-level orchestration → Staff Engineer |
| `test` | Principal SDET/Test Architect | auth/PII/secrets → Principal Security Engineer |
| `deliver` | Principal SRE | release packaging → Principal Build/Release Engineer; cloud topology → Principal Cloud/Infrastructure Architect; user-facing docs → Principal Technical Writer |

### D. Announce format (always)

```markdown
**Routed role:** <Role>
**Space:** .agents/spaces/<phase>/
**Skills:** <list from skills/>
**Risk:** low|medium|high — <triggers if any>
**Consulted:** <optional roles>
**Plan:** <1–3 bullets before acting>
```

### E. Fail-closed rules

- Production deploy / secret handling / PII export / payment mutate → `high` risk,
  wait for human (`tasks/inbox.md`).
- Missing skill or missing repo checkout → stop and report (`prepare.on_missing`).
- Quality gate fail → retry with reason; never deliver failing output.
