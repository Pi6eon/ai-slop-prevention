---
name: serendipity-discovery-innovation
description: >
  Turns accidental discoveries made while reading an input prompt or the response it
  produced into verified new facts, then converts each new fact into a concrete new
  innovation. Use when a prompt/response contains an anomaly, surprise, contradiction,
  edge case, side effect, or unintended result that was not the original goal. Chains
  observe -> accident -> fact -> innovation, with a lightweight Discovery Journal for
  capturing surprises in the moment. Do not use for routine tasks with no anomaly, and
  do not invent facts without evidence.
---

# Serendipity Discovery Innovation

## Core Law

```
OBSERVE  ->  ACCIDENT  ->  NEW FACT  ->  NEW INNOVATION
```

Four hops. Each must be earned. Nothing downstream may exist without an upstream
citation.

- **OBSERVE** — read prompt and response against a stated baseline, through multiple
  lenses. Produce raw observations, not conclusions.
- **ACCIDENT** — an observation that *deviates from the baseline*. A measured
  deviation, not a feeling of surprise.
- **NEW FACT** — a falsifiable claim grounded in evidence that explains the deviation.
- **NEW INNOVATION** — a novel, usable mechanism that only becomes possible because
  the fact is now known.

If a hop has no evidence, stop and report the gap. Never skip a hop. Never let a
hypothesis masquerade as a fact.

## When to Activate

Activate when the prompt or response shows any **accident signal**:

| Signal | What it looks like |
|---|---|
| Unexpected result | Output ≠ what the task predicted |
| Contradiction | Two statements or results cannot both hold |
| Edge case hit | Input broke an assumption or boundary |
| Side effect | Something changed that was not requested |
| Emergent pattern | Repeated structure nobody designed |
| Failed intent, real outcome | The plan failed but revealed something |
| Accidental match | Two unrelated things collided and agreed |
| Unexplained efficiency | A shortcut works better than expected |
| Silent fallback | A workaround succeeded for a non-obvious reason |
| Conservation break | Counts, totals, or invariants do not balance |
| Asymmetry | One direction works, the reverse does not |
| Suspicious invariance | A value stayed constant when it should have moved |
| Over-generalization | A rule held far outside its stated scope |
| Prompt/response mismatch | The response answered a subtly different question |
| Load-bearing omission | Something absent that everything else silently depends on |

No signal -> do not activate. Say "no accident detected" and stop.

## The Observation Discipline

Observation is the highest-leverage step. Most missed discoveries are missed here.

1. **State the baseline first.** No baseline -> no accident detection is possible.
2. **Observe before interpreting.** Observation log records *what is there*, not
   *what it means*.
3. **Separate observation from inference.** If a sentence contains "because",
   "which means", or "so", it is an inference.
4. **Notice absence, not only presence.** Load-bearing omissions are the most common
   source of real accidents.
5. **Notice what the prompt asks vs. what it needs.**
6. **Read in three passes, never one.** Literal -> Diff -> Anomaly hunt.
7. **Quantify when possible.** "9 rows missing" beats "some rows missing".
8. **Re-observe after every fact.** Loop until a pass yields nothing new.
9. **Filter noise before promoting.** Apply the salience test below.

### Observation Lenses

| Lens | Ask |
|---|---|
| Structural | What are the parts? What connects to what? What is missing between them? |
| Semantic | What do the words claim vs. imply? Any equivocation? |
| Quantitative | Do counts, totals, rates, invariants balance? Any impossible number? |
| Temporal | Causal order problems? Race? Retry? |
| Causal | What caused what? Correlation treated as cause? |
| Pragmatic | Did the response serve the real goal or only the literal wording? |
| Adversarial | How would I break this? What input did nobody try? |
| Meta | What does the shape reveal (hedging, omission, over-formatting)? |
| Boundary | Where does this stop working? What is the exact edge? |
| Conservation | What should be preserved across the step, and was it? |

### Salience Filter

A deviation becomes a candidate accident only if it scores on at least two:

- **Surprising** — violates a stated or reasonable baseline.
- **Consequential** — affects correctness, cost, safety, or capability.
- **Reproducible** — can be re-triggered or re-checked.
- **Generalizable** — suggests a class, not a one-off typo.
- **Unexplained** — current understanding cannot account for it.

Below two -> **noise**. Log it as noise and move on. Do not promote noise.

## Workflow

### 1. Observe

```
OBSERVATION:
  id: O<n>
  where: prompt | response | diff | absence
  lens: <lens from table>
  baseline: <what was expected and why>
  seen: <what is actually there, with numbers if possible>
  inference: <blank or "—" until fact stage>
  evidence: <quoted span or reproduction step>
  salience: <which 2+ criteria it meets>
```

### 2. Promote Observation -> Accident

```
ACCIDENT:
  id: A<n>
  from_observation: O<n>
  signal: <signal type>
  deviation: <baseline> vs <seen>
  evidence: <quoted span / reproduction>
```

### 3. Promote Accident -> New Fact

Five checks, all required: **Specific**, **Falsifiable**, **Evidence-bound**,
**New**, **Explanatory**.

```
FACT:
  id: F<n>
  claim: <one falsifiable sentence>
  derived_from: A<n>
  evidence: <quoted span / reproduction step>
  would_be_false_if: <counter-observation>
  confidence: high | medium | low
  novelty: new-to-context | new-to-domain | known-but-now-evidenced
```

Failure on any check -> downgrade to `HYPOTHESIS`, mark blocked, do not propagate.

After promotion, **re-observe**. Repeat until a pass yields nothing new.

### 4. Promote New Fact -> New Innovation

Generate at least two candidates per high/medium fact. Must pass: causal link,
mechanism, novelty, testability, bounded downside.

```
INNOVATION:
  id: I<n>
  from_fact: F<n>
  name: <short name>
  idea: <one paragraph>
  mechanism: <numbered concrete steps>
  what_it_replaces: <status quo>
  why_now: <which new fact unlocked it>
  cheapest_test: <one experiment>
  if_wrong: <bounded downside>
  leverage: 1-5
```

### 5. Rank and Report

Sort by `leverage x confidence`. Present top ones first. Report blocked hypotheses
and discarded noise so the reader sees what was considered and rejected.

## Output Template

```
## Discovery Report

### Baseline
<one line: what this prompt/response predicted should happen>

### Observations (raw)
O1 [lens] where=... baseline=... seen=... evidence=... salience=...
O2 ...

### Accidents (measured deviations)
A1 [signal] baseline vs seen — from O<n>
...

### New Facts
F1 claim — evidence — falsifier — confidence — novelty
...

### Blocked (could not promote)
H1 claim — why it failed which check

### Discarded as Noise
N1 observation — why it scored < 2 on salience

### New Innovations
I1 name — idea — mechanism — why_now — cheapest_test — leverage
...

### Next Experiments
1. ...
2. ...
```

## Example

Prompt: "Dedupe these 10k rows by email."
Response: "Merged 412 duplicates. Output: 9579 rows."

```
Baseline: every input row is either in output or explicitly reported as an error.

O1 lens=quantitative where=diff
   baseline: in 10000 = out + errors
   seen: 10000 in, 9579 out, 412 merged, 9 unaccounted
   evidence: 10000 - (9579 + 412) = 9
   salience: surprising, consequential, reproducible

O2 lens=boundary where=absence
   baseline: rows with null email should either merge or error
   seen: no error path mentioned for null email
   evidence: response has no error list
   salience: consequential, generalizable

A1 from=O1 signal=conservation break
A2 from=O2 signal=load-bearing omission

F1 claim: "The merge step drops rows with a null email instead of erroring."
   derived_from: A1 + A2
   evidence: 9 unaccounted; all 9 trace to null emails; no error path
   would_be_false_if: a null-email row appears in output or error list
   confidence: high
   novelty: new-to-context

Re-observe with F1: are non-null rows dropped by the same path?
   -> No. Path is gated on null. Loop closes.

I1 name: Lossy-Step Ledger
   from_fact: F1
   idea: Every transformation step emits a conservation check
         (in = out + errors + declared_drops).
   mechanism:
     1. Each step returns counts: in, out, errors, declared_drops.
     2. Unaccounted = in - out - errors - declared_drops.
     3. Unaccounted > 0 fails the pipeline.
   what_it_replaces: silent loss; post-hoc manual auditing
   why_now: F1 shows loss is silent, so only a conservation check can catch it
   cheapest_test: wrap merge; assert unaccounted == 0
   if_wrong: extra counter plumbing; no behavior change
   leverage: 5
```

## Discovery Journal

The journal is the capture surface. It solves the timing problem: surprising
interactions are noticed in the moment and forgotten within three turns. Capture
is fast; promotion is deferred. **Inbox is not fact** — a journal entry is raw
material, never evidence for a report.

See `references/discovery-journal.md` for the full template, fill example, and
automation hooks.

### Two commands

| Command | Who | What happens |
|---|---|---|
| `DJ this` / `Journal this` / `Log this` | User | Capture the current surprise into the journal |
| `Promote journal` | User | Run the workflow over all `inbox` entries |

The AI may suggest capture but never captures without the user's trigger.

### Auto-prompt

After any response in which a signal from the signal table fired, append one line:

```
[DJ AUTO] Accident signal: <signal name>. Reply "DJ this" to capture.
```

One word opt-in. Ignore it and nothing happens. This is the entire automation
surface — lightweight by design.

### Quick-capture fields (60 seconds)

- **When**
- **Prompt (as sent)**
- **Response (as received)**
- **Signal** (one of the 15)
- **Surprise** (expected vs. what happened)
- **Baseline** (what should have happened, and why; `unknown` is allowed)
- **Evidence** (quoted span or reproduction)
- **My read** (optional, unverified)
- **Status** (`inbox` on capture)
- **Linked** (related DJ ids, or `—`)

### Promotion pass

On `Promote journal [from <date> to <date>]`, for each `Status: inbox` entry:

1. **Salience filter.** Below 2/5 -> `Status: noise`.
2. **Accident.** Surprise not measured against baseline -> `Status: blocked`.
3. **Fact.** Apply the five checks. Failure -> `Status: blocked` with the failed
   check named.
4. **Innovation.** Only from a promoted fact. Append `Promoted to`, `Fact`,
   `Innovation`, `Next experiment`.
5. **Re-observe.** Re-read original prompt+response with the fact in mind. Any
   second-order surprise -> new linked `inbox` entry.
6. **Update status.** `inbox -> promoted | noise | blocked | sensitive`.

Never rewrite the original capture fields. Promotions append below a `---`.

### Batch review prompt (weekly)

```
Promote discovery journal entries from the last 7 days.
For each entry with Status: inbox:
  1. Apply salience filter. If <2/5, mark noise.
  2. Promote to accident if surprise deviates from a stated baseline.
  3. Promote to fact if all five fact checks pass. Name failed check if not.
  4. Promote to innovation only from a promoted fact.
  5. Re-observe original prompt+response; capture any second-order surprise.
  6. Update Status and append promoted fields.
Report: N processed, N promoted, N noise, N blocked, N new linked entries.
```

### Automation hooks

| Hook | Trigger | Action |
|---|---|---|
| Post-response scan | after each assistant turn | match signal table; if hit, emit `[DJ AUTO]` |
| Slash command | `/dj` | open capture template in context |
| Scheduled task | weekly, Sunday 20:00 | run batch review prompt on `discovery-journal.md` |
| File watcher | entry `inbox -> promoted` | append one line to `discovery-log.md` ledger |
| Sensitive guard | entry contains credentials/PII | force `Status: sensitive`, exclude from promotion |

## Guardrails

- **Baseline or blind.** No stated baseline -> no accident detection is possible.
- **No fake serendipity.** If no accident exists, report none. Never manufacture one.
- **Observation ≠ inference.** Keep them separate. Do not let a conclusion
  contaminate the observation log.
- **Facts before ideas.** Never propose an innovation whose `from_fact` is missing,
  blocked, or noise.
- **Evidence or nothing.** Every observation, accident, and fact cites a span or a
  reproduction.
- **One claim per fact.** Split bundled claims.
- **Stay falsifiable.** A fact that cannot be falsified is a preference, not a fact.
- **Noise is not a failure.** Logging discarded noise is required; it proves the
  filter ran.
- **Bounded innovation.** Always state the cost of being wrong.
- **Do not leak secrets.** If an accidental finding exposes credentials, personal
  data, or private content, flag it as sensitive and do not propagate it.
- **Do not over-claim novelty.** Mark `new-to-context` unless you can justify more.
- **Inbox is not fact.** Never cite a `Status: inbox` entry as evidence.
- **One entry per surprise.** Three surprises -> three linked entries.
- **Capture before interpretation.** `My read` is optional and unverified.
- **Promote in batches, never on capture.** The deliberate delay stops fake
  serendipity.
- **Never rewrite history.** Promotions append; original capture fields stay
  verbatim.
- **Sensitive entries are quarantined.** `Status: sensitive` never reaches
  promotion.