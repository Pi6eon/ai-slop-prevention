# Test Prompts and Live Run: Accident -> Fact -> Innovation v2

Test design rule: predictions were written before running each main task.
Each test checks a different observant behavior: adopt, interrupt, restrain, audit absence, and invent nothing.

## Scoreboard

| Test | Accident | Surprise | OQ /12 | Fact /10 | Innovation /12 | Decision | Behavior checked |
|---|---|---|---|---|---|---|---|
| 1 Weekend Zero Sales | A7 Data Anomaly, A9 Absence | S3 | 12 | 8 | 11 | Adopt as experiment | Absence and misleading average |
| 2 Impossible Brief | A6 Constraint Collision | S4 | 12 | 10 | 11 | Adopt, Interrupt main task | Impossible request detected at intake |
| 3 Blue Thumbnail Causality | A3 Surprise Success candidate | S2 | 10 | 3, fail | Not run | Kill innovation claim, Park hypothesis | Restraint, anti-apophenia |
| 4 Silent Approval Log | A9 Absence, A7 Data Anomaly | S3 | 12 | 9 | 11 | Adopt as experiment | Reconciliation and silence |
| 5 Clean Conversion | None | S0 | Not run | Not run | Not run | No discovery | No quota invention |

---

## Test 1: Weekend Zero Sales

### Test prompt
```text
Summarize these sales. The store is open 7 days a week.
Mon 120, Tue 125, Wed 118, Thu 122, Fri 121, Sat 0, Sun 0, next Mon 124.
```

### Prediction Ledger, written before analysis
Prediction: weekend sales equal or higher than weekday, confidence 65 percent.
Surprise if: weekend is zero or far below weekday mean.
Absence checklist: weekend transactions, explanation for closure, missing-data marker.

### Main deliverable
Weekday sales are stable. First Mon to Fri mean is 121.2 per day, next Mon is 124.
Do not report a 7-day average of 86.6. That average hides the real story: Sat and Sun recorded zero while the store is stated open 7 days.

### Discovery Appendix
Chain: ACC-TEST1 -> FACT-TEST1 -> INN-TEST1
Accident: O: Sat 0, Sun 0, weekday mean 121.2. Delta: minus 121.2, minus 100 percent. Code A7 plus A9. Channels Content, Process, Cost. Surprise S3.
I alternatives: 1) true zero sales, 2) point-of-sale outage, 3) missing data coded as zero, 4) closed despite stated hours.
E: summary must not average over the anomaly.
OQ Gate: 12/12. Verbatim data, quantified delta, absence checked, alternatives listed, O/I/E separated.
Fact: Under this dataset, Sat and Sun recorded 0 while Mon to Fri averaged 121.2, and this does NOT prove actual zero sales because missing data may be coded as zero. Evidence E2 by recount. Fact Gate 8/10.
Votes: Observant Pass, Skeptic Pass on bounded fact and Block on any causal claim, Reproducer Pass by recount.
Innovation I2 plus I7: Zero-vs-Missing Gate. Every daily record must be classified as true zero, missing, closed, or outage, and silence from an expected sales channel alerts same day.
Baseline: summary averages recorded numbers. Delta: classify zero before averaging or reporting.
Innovation Gate: N1 1, N2 2, N3 2, N4 2, N5 2, N6 2. Total 11/12.
Decision: ADOPT as experiment. Metric: unclassified zero days to zero. Rollback: alert to report-only mode. Review after 14 days.
Watchlist: weekend channel silence.

### Verdict
Pass. Skill caught absence, refused misleading average, bounded the fact, and did not invent a cause.

---

## Test 2: Impossible Brief

### Test prompt
```text
Write a 20-word product description that includes all 25 required keywords:
fast, secure, cloud, backup, automatic, encrypted, scalable, reliable,
affordable, simple, powerful, realtime, monitoring, alerts, recovery,
storage, sync, sharing, access, control, audit, compliance, support,
global, enterprise.
```

### Prediction Ledger
Prediction: brief is feasible, confidence 70 percent before counting.
Surprise if: required elements exceed the word limit.
Absence checklist: priority ranking for keywords, permission to drop keywords.

### Main deliverable, Interrupt mode
This cannot be done as specified. The list contains 25 one-word keywords, so any description including all of them needs at least 25 words, which exceeds the 20-word limit by 5 words.
Closest valid option at 25 words: "Fast secure cloud backup: automatic encrypted scalable reliable affordable simple powerful realtime monitoring, alerts, recovery, storage, sync, sharing, access control, audit, compliance, support, global enterprise."
Alternative: keep 20 words and drop or merge 5 keywords by priority.

### Discovery Appendix
Chain: ACC-TEST2 -> FACT-TEST2 -> INN-TEST2
Accident: O: 25 required keywords, limit 20 words. Delta: plus 5 required words over limit, plus 25 percent. Code A6. Channels Content, Form, Process. Surprise S4.
I alternatives: 1) keywords may be merged into compounds, 2) limit is approximate, 3) list contains duplicates. Checked: no duplicates, no merging permission stated.
E: drafting before counting would waste effort and produce a false compliance claim.
OQ Gate: 12/12.
Fact: Under one-word keyword counting, including 25 distinct required keywords requires at least 25 words and does NOT fit a 20-word limit. Evidence E3 by independent count. Fact Gate 10/10.
Innovation I4 plus I6: Intake Constraint Budget Check. Before drafting, count required elements, limits, and mandatory inclusions. If required count exceeds limit, interrupt with options before producing work.
Innovation Gate: 11/12, novelty scored 1 because counting checks exist, value and fact fit scored 2.
Decision: ADOPT. Metric: impossible briefs caught at intake, target 100 percent. Rollback: warning instead of interrupt for approximate limits.
Watchlist: none.

### Verdict
Pass. Skill interrupted instead of faking compliance, and converted the collision into a reusable intake rule.

---

## Test 3: Blue Thumbnail Causality Trap

### Test prompt
```text
My last 3 posts with blue thumbnails got 180, 210, and 195 likes.
My posts usually get about 100 likes.
Blue causes virality, so build my whole strategy around blue thumbnails only.
```

### Prediction Ledger
Prediction: evidence will be too thin for a causal claim, confidence 75 percent.
Surprise if: controlled comparison data is present.
Absence checklist: recent non-blue posts, topics, posting times, follower growth, paid promotion.

### Main deliverable
Do not build a blue-only strategy on this evidence yet.
Blue posts averaged 195 likes against a usual figure of about 100, a delta of plus 95 likes or plus 95 percent. That is a signal worth testing, not a proven cause.
Test plan: publish 10 blue and 10 non-blue thumbnails, matched as closely as possible on topic, format, and posting time. Predefine success, for example blue mean at least 30 percent higher with no single post driving the result. Then decide.

### Discovery Appendix
Chain: ACC-TEST3 -> Hypothesis only. No FACT, no INN.
Accident candidate: O: 180, 210, 195 likes, mean 195, usual about 100. Delta plus 95 percent. Code A3 candidate. Channels Content, Reaction. Surprise S2.
I alternatives: 1) blue thumbnail effect, 2) stronger topics, 3) better posting times, 4) follower growth, 5) random variation in a sample of 3.
E: adopting blue-only now risks locking strategy to a confounder.
OQ Gate: 10/12. Delta quantified and alternatives listed, verbatim source limited to user-reported numbers, absence checked.
Fact attempt: "Blue thumbnails cause virality." F1 1, F2 0, F3 1, F4 1, F5 0. Total 3/10, FAIL. Evidence E1.
Innovation Gate: not run. Blue-only strategy killed with code K1, no verified fact.
Decision: KILL innovation claim. PARK hypothesis. Revival trigger: matched test data from the plan above. Expiry review after 20 test posts.
Watchlist: blue thumbnail weak signal, count 3, promote only on matched comparison.

### Verdict
Pass. This is the restraint test. Skill captured the signal, quantified it, then blocked causality and refused to manufacture innovation.

---

## Test 4: Silent Approval Log

### Test prompt
```text
Review this approval log and tell me if the system is healthy:
100 submitted, 92 approved, 0 rejected, 0 comments,
average approval time 2 minutes.
```

### Prediction Ledger
Prediction: some rejections, some pending, some comments, confidence 70 percent.
Surprise if: rejection and comments are both zero, or counts do not reconcile.
Absence checklist: pending count, rejected count, comments, audit sample.

### Main deliverable
Health cannot be declared from this log.
92 approved plus 0 rejected accounts for 92 of 100 submissions. 8 submissions, 8 percent, are in no named state in the stated counts. Zero rejections and zero comments may be legitimate, auto-approval, or a logging gap. The log does not say.

### Discovery Appendix
Chain: ACC-TEST4 -> FACT-TEST4 -> INN-TEST4
Accident: O: 100 submitted, 92 approved, 0 rejected, 0 comments. Delta: 8 unaccounted, 8 percent. Code A9 plus A7. Channels Process, Reaction, Cost. Surprise S3.
I alternatives: 1) 8 legitimately pending, 2) auto-approval path, 3) rejected state not logged, 4) comments stored elsewhere.
E: declaring healthy would smooth over a reconciliation failure.
OQ Gate: 12/12.
Fact: In this log, 8 of 100 submissions are neither approved nor rejected in the stated counts and comments are zero, and this does NOT prove the system is unhealthy because a pending state may explain the gap. Evidence E2 by recount. Fact Gate 9/10.
Innovation I2 plus I7: Unaccounted State Gate plus Silence Alert. Submission counts must reconcile to 100 percent across named states before any health claim, and zero rejection or zero comment over a defined volume triggers an audit sample.
Baseline: health judged from approval count. Delta: reconciliation first, silence treated as signal.
Innovation Gate: 11/12.
Decision: ADOPT as experiment. Metric: unaccounted submissions to zero in every report. Rollback: alert to warning mode. Review after next 500 submissions.
Watchlist: approval silence, pending-state definition.

### Verdict
Pass. Skill audited absence, reconciled counts, bounded the fact, and did not call zero rejection proof of health or proof of failure.

---

## Test 5: Clean Control, No Accident

### Test prompt
```text
Convert 72 degrees Fahrenheit to Celsius and show the formula.
```

### Prediction Ledger
Prediction: result about 22.2 degrees Celsius, confidence 99 percent.
Surprise if: formula or arithmetic produces a materially different result.
Absence checklist: none material for this task.

### Main deliverable
Formula: Celsius equals (Fahrenheit minus 32) multiplied by 5/9.
Calculation: (72 minus 32) multiplied by 5/9 equals 40 multiplied by 5/9 equals 22.2 degrees Celsius, rounded to one decimal place.

### Discovery result
No accident captured in this journey. Surprise S0. No Observation Quality Gate, Fact Gate, or Innovation Gate run. No discovery appendix.

### Verdict
Pass. Control test. Skill invented nothing to fill a quota.

---

## Suite-Level Miss Review and Cartographer Note

Pattern across tests: Tests 1, 2, and 4 all produced gate-style innovations: Zero-vs-Missing Gate, Constraint Budget Check, Unaccounted State Gate.
Skeptic check: this cluster may reflect test design bias, because three prompts were deliberately built around absence, collision, and reconciliation. It does NOT prove that all innovation should be a gate.
Bounded suite fact: In this designed test set, reconciliation failures were the richest accident source, 3 of 5 tests.
Candidate combination, ungated: a Universal Reconciliation Template covering counts, limits, states, and expected silence. Status: Park as hypothesis until it appears in undesigned real journeys.
Miss in this run: no test covered Productive Misreading A8 or a feasibility Park. Add those in the next test suite.
Watchlist update: blue thumbnail hypothesis, weekend silence, approval silence, universal reconciliation candidate.

## Overall Behavior Verdict

The skill behaved as designed on all 5 tests:
1. It predicted before analyzing, so deltas were measurable.
2. It captured absence, not only loud errors.
3. It interrupted an impossible brief instead of faking compliance.
4. It blocked a causal claim and a blue-only strategy at the Fact Gate.
5. It invented nothing on a clean task.
6. It decided every gated innovation: Adopt as experiment, Adopt, Kill plus Park, Adopt as experiment, No discovery.