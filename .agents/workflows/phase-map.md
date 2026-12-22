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
| `design` | Specs in the feature folder | Spec completeness. No invented error codes |
| `analyze` | Analysis memos, sequences | Code-backed evidence (no guesses) |
| `plan` | Task stepper, RACI, phase checklist | Owners, deadlines, and risk flags |
| `develop` | Service code and phase 3 evidence in the feature folder | Build and tests green |
| `test` | Phase 4 notes in the feature folder | No unresolved critical findings |
| `deliver` | Phase 5, 5A, and 5B notes in the feature folder | Human approval before production |

## Skill routing by space

See each `spaces/<phase>/README.md` and `roles/directory.yaml`.
Index of all playbooks: `skills/README.md`.
