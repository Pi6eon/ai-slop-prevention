# Phase map — `.agents` spaces ↔ role playbooks

`.agents/spaces/*` are the agent co-working lenses. `skills/LEAD-PHASE-PIPELINE.md` is the build → review → ship pipeline they wrap. Phase folders live in the target product repo when that repo uses them. Otherwise write the same evidence under `.agents/artifacts/`.

```
 think ──▶ design ──▶ analyze ──▶ plan ──▶ develop ──▶ test ──▶ deliver
   │          │          │          │         │          │         │
   │          │          │          │         ▼          ▼         ▼
   │          │          │          │      Phase 3    Phase 4   Phase 5/5A/5B
   │          │          │          │      BUILD      REVIEW    SHIP
   │          ▼          ▼          ▼
   │     ARCHITECT-*   workflow/   LEAD-*
   │     SPEC / UX     state /     TASK /
   │                   tuning      PHASE
```

| Space | Writes / reads | Gate before leaving |
|-------|----------------|---------------------|
| `think` | Decision brief in `artifacts/` or feature docs | Recommendation + rejected alternatives |
| `design` | `features/.../specs` / design deliverables | Spec completeness + error-code fit |
| `analyze` | Analysis memos, sequences | Code-backed evidence (no guesses) |
| `plan` | Task stepper, RACI, phase checklist | Owners + deadlines + risk flags |
| `develop` | `features/.../phase3/` + service code | Build+tests green → `PHASE3-VERIFIED-OUTPUT.md` |
| `test` | `features/.../phase4/` | 0 unresolved 🔴 Critical |
| `deliver` | `features/.../phase5{,A,B}/` | CAB / human approval for prod |

## Skill routing by space

See each `spaces/<phase>/README.md` and `roles/directory.yaml`.
Index of all playbooks: `skills/README.md`.
