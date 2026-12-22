# Role router

**Job of this file:** Given a user prompt, pick **one primary role** (and optional
consulted roles), enter the matching space, and load skills. Prefer narrow
workers over a blended mega-persona.

## Algorithm

```
1. Detect PHASE from intent verbs (table A)
2. Detect DOMAIN from the keywords in table B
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

| Keywords | Domain | Also load |
|----------|--------|-----------|
| spec, BRD, PRD, FSD, SDD, acceptance criteria | Specs | `skills/specs-driven-development/SKILL.md` |
| slop, lazy draft, quorum, audit the draft | Slop prevention | `skills/ai-slop-prevention/` |
| discover, anomaly, surprise, innovation, serendipity | Discovery | `skills/discovery-driven-innovation/SKILL.md` |
| name, rename, kebab, vocabulary, identifier, schema name | Data design | `skills/canonical-keyword-vocabulary/SKILL.md` |
| load test, jmeter, throughput, TPS, stress | Load testing | `skills/load-testing/README.md` |
| auth, secret, pii, threat, token | Security | `skills/SECURITY-REVIEW.md` |
| test plan, bug ticket, coverage | Quality | `skills/QA-*.md` |
| deploy, incident, observability, release, CAB | Delivery | `skills/DEVOPS-*.md` |
| implement, code, fix, unit test | Implementation | `skills/BACKEND-DEVELOPMENT.md` |
| roadmap, estimate, phase gate, RACI | Planning | `skills/LEAD-*.md` |

Product-specific words (a squad name, a campaign, a channel) do not change the role. They only tell you which target system to open. If that system is not in this workspace, say so.

### C. Primary role by phase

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
