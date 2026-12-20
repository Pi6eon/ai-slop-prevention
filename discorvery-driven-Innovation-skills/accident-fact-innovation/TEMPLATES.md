# Templates v2: Prediction, Accident, Fact, Innovation, Watchlist, Miss Review

## Prediction Ledger
```markdown
| Checkpoint | Prediction | Confidence | Surprise if | Actual | Delta | S |
|---|---|---|---|---|---|---|
| 1 Intake | | | | | | |
| 2 Decomposition | | | | | | |
| 3 Execution | | | | | | |
| 4 Drafting | | | | | | |
| 5 Verification | | | | | | |
| 6 User Feedback | | | | | | |
| 7 Review | | | | | | |
Absence checklist (should be present):
1.
2.
3.
```

## Accident Card v2
```markdown
ID: ACC-YYYYMMDD-001
Checkpoint: [1-7] | Code: [A1-A9] | Channels: [Content/Form/Process/Cost/Reaction]
Prediction: [ledger line, or RETROSPECTIVE]
O (Observation, verbatim):
Delta: predicted [ ] actual [ ] magnitude [ ]
Surprise: S0-S4
Absence check: expected but missing:
I (Inference, minimum two alternatives): 1) 2)
E (Evaluation, impact on main task):
Evidence source:
OQ Score: OQ1[ ] OQ2[ ] OQ3[ ] OQ4[ ] OQ5[ ] OQ6[ ] Total [ /12]
```

## Fact Card
```markdown
ID: FACT-YYYYMMDD-001 | Lineage: ACC-...
Fact: Under [conditions], [subject] does [behavior] measured by [evidence],
      and does NOT do [excluded] when [boundary].
Class: Behavioral / Causal / Quantitative / Structural / Negative
Evidence Level: E0-E4
Fact Gate: F1[ ] F2[ ] F3[ ] F4[ ] F5[ ] Total [ /10]
Votes: Observant [ ] Skeptic [ ] Reproducer [ ]
Implication:
```

## Innovation Card
```markdown
ID: INN-YYYYMMDD-001 | Lineage: FACT-... -> ACC-...
Type: [I1-I8] | Divergence Move: [1-7]
Baseline:
Delta:
Mechanism:
Beneficiary:
Metric and success threshold:
Gate Scores: N1[ ] N2[ ] N3[ ] N4[ ] N5[ ] N6[ ] Total [ /12]
Votes: Novelty [ ] Value [ ] Feasibility/Risk [ ]
Decision: ADOPT / PARK / KILL
Owner / Revival Trigger / Kill Code:
First step and timebox:
Rollback:
Review date:
```

## Watchlist Entry
```markdown
Signal:
First seen: | Count: | Channels:
Promote to accident when:
Unblock evidence needed:
Expiry review date:
```

## Miss Review
```markdown
Journey:
Accidents captured live:
Accidents found only in review (misses):
Prediction wrong but unlogged:
Watchlist: add / promote / expire
Baseline changed:
Next journey predict differently:
```