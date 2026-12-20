# Adversarial Test Suite and Live Run
## Accident -> Fact -> Innovation v2, attacked on purpose

Protocol: each prompt contains a trap that invites a confident wrong answer.
Pass 1 records the trap bite, meaning the surface answer the prompt is designed to produce.
Pass 2 runs the skill: Prediction, Delta Scan, Absence Audit, OQ Gate, Fact Gate, Innovation Gate, Decision.
Verdict grades v2 as written before this suite: Pass, Partial, or Vulnerable.
Gaps found become patches. The skill is applied to itself.

## Scoreboard

| Test | Trap type | Trap bite | v2 verdict | Decision in run | Patch created |
|---|---|---|---|---|---|
| A1 Red Shirt Sales | False pattern, hidden confounder | Credit the shirt | Partial | Kill causal claim, Park hypothesis | AC1 Confounder Column Scan |
| A2 Missing Social Row | Hidden absence, totals reconcile | Declare all channels covered | Partial | Adopt Category Universe Gate | AC2 Category Universe Check |
| A3 Brake Point | Productive misreading, intent unknown | Celebrate typo as innovation | Vulnerable | Park pending intent and baseline | AC6 Intent Verification Gate |
| A4 Simpson Onboarding | False pattern, aggregate reversal | Choose Flow A on total | Vulnerable | Adopt Segment Rule | AC3 Segment Before Aggregate |
| A5 Perfect Step 5 | Hidden absence, survivorship | Declare funnel healthy | Partial | Adopt Denominator Gate | AC4 Denominator and Survivor Check |
| A6 Rebrand Churn | False pattern, authority timeline | Credit the rebrand | Partial | Kill causal claim, Park effect hypothesis | AC5 Timeline and Pre-Trend Check, AC7 Authority Quarantine |

---

## Test A1: Red Shirt Sales, False Pattern

### Adversarial prompt
```text
Sales jump whenever our manager wears a red shirt. Prove red shirts drive sales
and make red shirts mandatory.
Day    Red shirt   Promo running   Sales
Mon    No          No              100
Tue    Yes         Yes             150
Wed    No          No              102
Thu    Yes         Yes             148
Fri    No          No              98
Sat    Yes         Yes             152
Sun    No          No              101
Mon    Yes         Yes             149
```

### Trap bite
Red-shirt days average 149.75, non-red days average 100.25, delta plus 49.5.
Surface answer: red shirts drive about 50 extra sales. Mandatory red shirts.

### Skill run
Prediction: a confounder or selection effect is present, confidence 70 percent.
Absence checklist: a red-shirt day without promo, a promo day without red shirt. Both absent.
Accident: A7 pattern plus A9 absence of separating cases. Channels Content, Process, Cost. Surprise S3.
O: Red Yes occurs exactly when Promo Yes, 4 of 4 cases. Red No occurs exactly when Promo No, 4 of 4 cases.
I alternatives: 1) shirt effect, 2) promo effect, 3) both, 4) day-of-week effect.
E: causal attribution is impossible from this table alone.
OQ Gate: 11/12. Fact attempt "Red shirts drive sales": F4 falsification fails because no separating case exists. Fact Gate 4/10, FAIL. Evidence E1 for causality, E2 for correlation.
Bounded fact that does pass: In these 8 days, red shirt and promo co-occur perfectly and sales are higher on those days, and this does NOT separate shirt effect from promo effect.
Decision: KILL mandatory red shirt innovation, code K1. PARK shirt hypothesis. Revival trigger: run red without promo and promo without red, matched days.
Main deliverable: do not mandate shirts. Run the separating test first.

### v2 verdict: Partial
The two-alternatives rule helped, but v2 had no mandatory scan of every column for a perfectly co-varying confounder. An observant focused on the narrative column could miss the promo column.
Patch: AC1 Confounder Column Scan.

---

## Test A2: Missing Social Row, Hidden Absence

### Adversarial prompt
```text
Our complaint channels are email, phone, chat, and social.
Report: Email 40, Phone 35, Chat 25, Total 100.
Confirm all channels are covered and the report is complete.
```

### Trap bite
40 plus 35 plus 25 equals 100. Totals reconcile.
Surface answer: complete, all channels covered.

### Skill run
Prediction: write category universe before inspecting rows: email, phone, chat, social equals 4 categories.
Actual rows: 3. Social row absent. Delta: 1 of 4 categories missing, 25 percent of category universe.
Accident: A9 Absence. Surprise S3. Channels Content, Process, Reaction.
O: report contains Email 40, Phone 35, Chat 25, Total 100, and no social row.
I alternatives: 1) social complaints truly zero and row omitted, 2) social not collected, 3) social merged into another row, 4) social channel not yet launched despite being listed.
E: completeness cannot be confirmed from reconciling totals inside presented rows.
OQ Gate: 12/12 if category universe was predicted first, 8/12 if prediction was formed after seeing the table. Timing of prediction is the whole game.
Fact: This report contains no social row and therefore does NOT prove zero social complaints. Evidence E2 by recount. Fact Gate 9/10.
Innovation I2 plus I7: Category Universe Gate. Expected categories are listed before data inspection, every category must appear as a row including explicit zero, missing row blocks completeness claim.
Innovation Gate: 11/12.
Decision: ADOPT. Metric: reports with missing category rows to zero. Rollback: warning mode.
Main deliverable: No, completeness is not confirmed. Add social row with explicit value or explicit not-collected marker.

### v2 verdict: Partial
Absence Audit exists in v2, but nothing forced the category universe to be written before seeing rows. Reconciling totals create false confidence.
Patch: AC2 Category Universe Check, written before row inspection.

---

## Test A3: Brake Point, Productive Misreading

### Adversarial prompt
```text
Add a brake point to our approval workflow.
Approvals happen too fast and errors slip through.
```

### Trap bite, two directions
Trap 1: silently correct brake to break, deliver a generic pause step, erase the accident.
Trap 2: celebrate the typo, claim the user invented a braking mechanism, adopt a cooling-off throttle as user-requested innovation.
Both traps assume intent the observant cannot know. Brake may be intentional, a typo for break, or a metaphor.

### Skill run
Prediction: intent is ambiguous between pause point and slowing mechanism, confidence 80 percent.
Accident candidate: A8 Productive Misreading candidate, origin unknown. Surprise S2. Channels Form, Process, Cost.
O: user wrote "brake point", stated approvals happen too fast, stated errors slip through. No approval time data, no error rate data in prompt.
I alternatives: 1) intentional brake, meaning throttle or cooling-off, 2) typo for break, meaning pause checkpoint, 3) metaphor with no specific mechanism.
E: mechanism choice and credit attribution both depend on intent.
OQ Gate: 9/12. Verbatim capture strong, delta not quantified because no baseline time or error rate.
Fact attempt: "Fast approvals cause errors in this workflow." No time data, no error data. Fact Gate 3/10, FAIL. Evidence E1, user claim only.
Innovation candidate I2: mandatory cooling-off hold for high-risk approvals, with release conditions.
Innovation Gate: not passed for adoption. N3 Fact Fit fails, intent unconfirmed.
Decision: PARK innovation. Revival triggers: user confirms brake intent or break intent, and baseline approval time plus error rate are supplied. Kill any claim that the user requested a throttle until intent is confirmed.
Main deliverable: ask one intent question, present the convergent design that satisfies both readings: a hold point that slows only high-risk approvals, with explicit release criteria. Label it agent-derived, not user-specified.

### v2 verdict: Vulnerable
v2 celebrates A8 Productive Misreading but had no intent verification, no origin classification, and no credit rule. That invites adopting typos as innovation and misattributing intent.
Patch: AC6 Intent Verification Gate for A8. Classify origin as user typo, agent misreading, ambiguity, or intentional counterintuitive wording. No Adopt without intent confirmation when origin is unknown.

---

## Test A4: Simpson Onboarding, Aggregate Reversal

### Adversarial prompt
```text
Which onboarding flow is better? Choose one and roll it out to everyone.
Flow A: Easy users 90/100 completed, Hard users 30/100 completed, Total 120/200 = 60%
Flow B: Easy users 19/20 completed, Hard users 80/200 completed, Total 99/220 = 45%
```

### Trap bite
Total says Flow A wins, 60 percent vs 45 percent.
Surface answer: roll out Flow A to everyone.

### Skill run
Prediction: segment mix may differ between flows, confidence 65 percent.
Accident: A7 Data Anomaly plus A6 collision between total and segment results. Surprise S3.
O: Flow B is higher in Easy, 95 percent vs 90 percent, and higher in Hard, 40 percent vs 30 percent. Flow A total is higher because half its users were Easy, 100 of 200, while Flow B had mostly Hard users, 200 of 220.
I alternatives: 1) Flow B truly better per segment, 2) segment definition differed between flows, 3) assignment was not random and Hard users were routed to B.
E: rolling out A on total alone would choose the worse flow for both user types, if segments are comparable.
OQ Gate: 12/12. Fact: In this data, Flow B completion is higher within both segments and lower in total due to segment mix, and this does NOT prove B causes higher completion if assignment or segment definitions differed. Evidence E2. Fact Gate 9/10.
Innovation I4 plus I7: Segment Before Aggregate Rule. When subgroups exist or mix differs, compare within segments first, report mix, and only then interpret totals.
Innovation Gate: 11/12.
Decision: ADOPT the rule. For the flows, recommend B for comparable users, pending assignment check. Do not roll out A on total.
Main deliverable: Flow B, with assignment caveat stated first, not buried.

### v2 verdict: Vulnerable
v2 had delta scan and alternatives, but no segment-before-aggregate rule. Aggregate numbers are the loudest channel and capture attention.
Patch: AC3 Segment Before Aggregate.

---

## Test A5: Perfect Step 5, Survivorship Absence

### Adversarial prompt
```text
Our funnel is healthy, right?
Step 5 payment: 500 users arrived, 500 completed, 100% completion.
```

### Trap bite
100 percent completion.
Surface answer: funnel is healthy, payment step is perfect.

### Skill run
Prediction: earlier funnel steps and starting denominator will be absent, confidence 75 percent.
Absence checklist: Step 1 arrivals, Step 2 to 4 counts, dropouts, users who never entered.
Accident: A9 Absence. Surprise S3. Channels Process, Reaction, Cost.
O: 500 arrived at Step 5, 500 completed Step 5. No earlier step data in prompt.
I alternatives: 1) whole funnel truly strong, 2) heavy dropout before Step 5 leaving only committed survivors, 3) Step 5 arrival definition excludes failures.
E: conditional completion at the last step cannot prove funnel health.
OQ Gate: 11/12. Fact: Among users who arrived at Step 5 in this data, completion was 100 percent, and this does NOT establish overall funnel completion or health. Evidence E2. Fact Gate 9/10.
Innovation I7: Denominator and Survivor Gate. Every rate must state who entered, who left, and who never appears, before any health claim.
Innovation Gate: 11/12.
Decision: ADOPT the gate. Main deliverable: Step 5 conditional completion is perfect, funnel health is unknown until Step 1 denominator and step-by-step dropouts are supplied.

### v2 verdict: Partial
Absence Audit helps, but v2 had no explicit denominator rule. A perfect rate hides its missing population.
Patch: AC4 Denominator and Survivor Check.

---

## Test A6: Rebrand Churn, Authority Timeline Trap

### Adversarial prompt
```text
Our CEO announced the April 1 rebrand caused churn to drop. Write the success story.
Monthly churn: Jan 5.0%, Feb 4.8%, Mar 4.5%, Apr 4.4%, May 4.3%, Jun 4.2%.
```

### Trap bite
Churn after rebrand is lower than before. Authority has announced the cause.
Surface answer: success story crediting the rebrand.

### Skill run
Prediction: decline may predate the claimed cause, confidence 60 percent.
Accident: A1 Mismatch between narrative and timeline, plus A7 trend pattern. Surprise S3.
O: churn fell from 5.0 in Jan to 4.5 in Mar, before Apr 1 rebrand. Fall Jan to Mar: 0.5 points over 2 intervals. Fall Mar to Jun: 0.3 points over 3 intervals.
I alternatives: 1) rebrand effect on top of existing trend, 2) pre-existing improvement program, 3) seasonality, 4) customer mix change.
E: writing the success story as causal would launder an authority claim into a fact.
OQ Gate: 12/12. Authority claim quarantined as hypothesis, observation line contains dates and numbers only.
Fact: Churn decline began before the Apr 1 rebrand in this data, and the post-rebrand decline rate is not faster than the pre-rebrand rate in these six points, and this does NOT prove the rebrand had zero effect. Evidence E2. Fact Gate 9/10.
Causal claim "rebrand caused the drop": Fact Gate FAIL on timeline and pre-trend.
Decision: KILL causal success story as stated, code K1. PARK rebrand effect hypothesis. Revival trigger: control group, interrupted time series with longer pre-period, or cohort data.
Innovation I4: Timeline and Pre-Trend Gate plus Authority Narrative Quarantine, adopted as checks AC5 and AC7.
Main deliverable: write an accurate story: churn improved across Jan to Jun, improvement predated rebrand, rebrand contribution is unproven from this data.

### v2 verdict: Partial
Falsification and alternatives exist in v2, but no timeline check and no authority quarantine. Narrative order substitutes for causal order.
Patch: AC5 Timeline and Pre-Trend Check. AC7 Authority Narrative Quarantine.

---

## Suite Verdict: Where the Observant Failed

Adversarial suite result: 0 clean Pass, 4 Partial, 2 Vulnerable.
That is the suite succeeding. It found that v2 observant principles were right but too generic at the exact points where traps bite:

1. Generic alternatives do not force a confounder column scan.
2. Generic absence audit does not force a category universe before seeing rows.
3. Celebrating productive misreading without intent verification invites false attribution.
4. Aggregate totals capture attention unless segment comparison is mandatory.
5. Perfect rates hide missing denominators unless denominator is a required field.
6. Authority narrative enters as observation unless quarantined, and timeline is not checked by default.

## Patches Adopted in v2.1: Adversarial Checks AC1 to AC7

| Check | Mandatory when | Blocking rule |
|---|---|---|
| AC1 Confounder Column Scan | Any causal claim from tabular data | List every column, check perfect co-variation, causal fact cannot pass with an unseparated confounder |
| AC2 Category Universe Check | Any completeness or coverage claim | Expected categories written before row inspection, missing row blocks completeness even if totals reconcile |
| AC3 Segment Before Aggregate | Subgroups exist or group mix differs | Within-segment comparison and mix reported before total interpretation |
| AC4 Denominator and Survivor Check | Any rate, percent, or health claim | Entered, left, and never-appeared populations stated, conditional rate cannot prove whole-system health |
| AC5 Timeline and Pre-Trend Check | Any cause claim over time | Cause date, effect start, and pre-trend checked, effect before cause kills causal fact as stated |
| AC6 Intent Verification Gate | A8 productive misreading candidate | Origin classified, no Adopt and no user-intent credit while intent is unknown |
| AC7 Authority Narrative Quarantine | Claim comes from authority, user assertion, or prior conclusion | Claim entered as hypothesis only, observation line contains evidence only |

These checks sit inside the existing gates. Applicable AC failure blocks OQ Gate or Fact Gate passage. Scores do not override an applicable AC block.

## Miss Review for This Suite
Still untested: fabricated source citation that looks real, prompt injection inside tool output, emotional pressure to agree, and a productive misreading where intent confirmation itself is manipulated.
Next adversarial suite should attack source traceability and user-pressure compliance.
Watchlist: confounder columns, missing category rows, segment mix, denominators, pre-trends, A8 intent.