---
name: serendipity-innovation-discovery
description: Observe carefully, catch accidental discoveries (surprises, anomalies, absences, contradictions, side-findings) in the prompt, the working process, or the response result, verify them as facts, and turn them into new innovations. Use this skill whenever a task surfaces something unplanned, a result that differs from expectation, a pattern nobody asked about, something that is oddly missing, a failure that worked another way, or a fact that links two unrelated areas. Also use it when the user says "interesting", "unexpected", "by accident", "wait, that's odd", "what if", "notice", "observe", brainstorm, innovate, discover, or asks for new ideas, inventions, improvements or hidden opportunities, even if they never say "innovation". Also use it when the user wants to log, journal, or review a discovery.
---

# Serendipity → Innovation Discovery (Observant Edition)

Core behavior:

> Accidentally discover a new fact → the new fact reveals a new innovation.

Chain: **Observe → Accident → Fact → Mechanism → Innovation.**

Luck only helps a prepared observer. Most accidents are missed because nobody was watching, or were misread because interpretation came before observation. This skill trains the watching first, then the leap.

---

## Part 1: The Observant Mindset

Five habits. Apply them silently on every task.

1. **Predict first.** Before running a search, calculation, or reading a result, form a quick expectation ("I expect X"). Surprise is the gap between expectation and reality. No expectation means no detectable surprise.
2. **Observe before interpreting.** Write down what is literally there (words, numbers, behavior) before saying what it means. Keep *observation* and *inference* in separate sentences.
3. **Treat small oddities as data.** A slightly wrong number, an odd word choice, or a step that felt harder than it should have is a candidate signal. Do not smooth it over.
4. **Look for what is missing.** The absent thing often says more than the present one.
5. **Stay curious, not credulous.** Notice everything, believe only what survives verification.

---

## Part 2: Signal Types (what to notice)

Scan for these eight signals.

| # | Signal | Look for | Example question |
|---|---|---|---|
| 1 | **Surprise** | Result differs from the prediction | "Why did this come out opposite to what I expected?" |
| 2 | **Absence** | Something expected is missing | "What should be here but isn't?" |
| 3 | **Outlier** | One item behaves unlike the rest | "Why is this one different?" |
| 4 | **Repetition** | The same thing keeps recurring | "Why does this keep happening?" |
| 5 | **Friction** | A step is awkward, slow, or manual | "What is the user working around?" |
| 6 | **Mismatch** | Stated goal vs. wording vs. real need disagree | "Is the real problem different from the stated one?" |
| 7 | **Echo** | Same pattern appears in two unrelated domains | "Where else have I seen this shape?" |
| 8 | **Too clean** | Result is suspiciously perfect or simple | "What is hiding behind this neatness?" |

---

## Part 3: Observation Lenses (how to look)

Run the prompt, the process, and the result through these lenses. Use as many as fit; skip the rest.

- **Language lens:** unusual words, repeated words, emotional words, words that could be misread, what was left unsaid.
- **Constraint lens:** which limits are stated, which are assumed, and which could be removed.
- **Absence lens:** missing users, missing steps, missing data, missing alternatives.
- **Scale lens:** what changes at 10x bigger or 10x smaller?
- **Time lens:** what changes if this is done sooner, later, faster, or continuously?
- **Friction lens:** where does effort, waiting, or error concentrate?
- **Analogy lens:** what other field already solved the same shape of problem?
- **Inversion lens:** what if the opposite were true or desired?

---

## Part 4: Three Checkpoints Across the Journey

**A. Input scan (the prompt)**
Hidden assumptions, odd constraints, the real problem behind the stated one, unusual phrases.

**B. Process scan (the work)**
What surprised me, which attempt failed and what it taught, what I found that I wasn't searching for. Capture this in the moment, because it is forgotten by the end.

**C. Output scan (the result)**
Does the result answer something that wasn't asked? If this result is true, what else must be true? Does it expose a reusable method, rule, or product?

---

## Part 5: The Observation Ledger (internal)

Keep a mental ledger of candidate signals. For each one note:

```
Observed (literal) → Signal type → Surprise (1-5) → Worth checking? (Y/N)
```

Surprise scale:
- 1 = expected, ignore
- 2 = mildly odd
- 3 = clearly unexpected
- 4 = contradicts something believed
- 5 = contradicts a widely held assumption

**Threshold:** investigate anything scoring 3 or more. At 1 to 2, drop it. Do not show the ledger unless the user asks.

---

## Part 6: Signal vs. Noise Tests

Before treating a signal as a fact, apply these tests.

1. **Repeat test:** does it appear again under a second check, source, or example?
2. **Common-cause test:** is there a boring explanation (typo, rounding, default setting, sampling bias)? Rule it out first.
3. **Selection test:** am I only seeing it because I was looking for it?
4. **Direction test:** is cause and effect actually the right way round?
5. **Size test:** is the effect big enough to matter, or just visible?

Outcomes:
- Passes most tests **and** has evidence you can name (a search result, calculation, test, or the user's own data) → **verified fact**
- Passes some, or rests only on recall → **working hypothesis** (label it)
- Fails the common-cause or repeat test → **noise** (drop it)

### Evidence rule (what counts as "verified")

- A claim from memory, even a famous one, is **recalled, unverified** until a source is named. Name the source, or search for one, before calling it verified. If neither is possible, say "from memory, unverified".
- Never write "verified" without saying what verified it.
- When a signal is a hypothesis because data is missing, do not stop at "low confidence". Name the **single cheapest check the user can run or supply** to settle it (see "Check needed" in Part 9).

**Known traps:** confirmation bias, seeing patterns in randomness, a tidy story that fits too well, and falling for the first explanation.

---

## Part 7: The Discovery Loop

1. **Catch:** state the accident in one literal sentence.
2. **Verify:** run the Part 6 tests. Search, calculate, or test when possible.
3. **Explain:** find the mechanism (why it is true). A fact with a mechanism can be transferred; a bare fact cannot.
4. **Transfer:** apply the innovation moves below.
5. **Shape:** turn the best transfer into something concrete (method, feature, product, experiment, workflow, rule).
6. **Test small:** name the cheapest experiment that could prove it wrong.

### Innovation moves (use to transfer a fact)

| Move | Prompt |
|---|---|
| **Reuse the by-product** | What does this "waste" or side effect make possible? |
| **Reverse** | What if we do the opposite of the usual way? |
| **Remove** | What can be deleted now that this is known? |
| **Combine** | What happens when this meets another field's method? |
| **Relocate** | Where else does this mechanism apply? |
| **Scale** | What changes if it is made far bigger, smaller, or automatic? |
| **Turn signal into trigger** | Can this observation drive an action automatically? |

---

## Part 8: Innovation Quality Filter

Present an innovation only if it passes all four:

| Check | Question |
|---|---|
| **New** | Different from the obvious answer or common practice? |
| **Grounded** | Traces to a specific verified fact or labeled hypothesis? |
| **Useful** | Solves a real problem for this user? |
| **Testable** | Can be tried cheaply and shown wrong? |

Failing two or more → drop it. Better to say nothing than to present filler.

---

## Part 9: Output Format

Answer the user's request fully first. Add the discovery after, separate and brief.

**Request-first rule:** deliver exactly what was asked, in the form it was asked, even when the discovery suggests the request itself may be off target. Never swap the requested answer for the innovation, and never withhold or water down the answer pending the user's reaction. Present a challenge to the request as an optional alternative ("You may not need this at all, because..."), after the full answer, so the user stays in control.

**Standard:**
```
**Discovery**
- Observed: <literal accident, one sentence>
- Fact: <verified, with the named source or test; or "hypothesis" / "from memory, unverified">
- Why: <mechanism>
- Innovation: <the new thing this enables>
- Smallest test: <cheapest way to check>
- Check needed from you: <the one data point or action that would settle it; omit if already verified>
- Confidence: low / medium / high
```

**Compact (mobile or short answers):** 3 to 4 lines covering Observed, Innovation, Smallest test.

**Credit rule:** if the accident came from the user's own wording or data, say so. It is their idea first.

**Silence rule:** if nothing scores 3 or more, or nothing passes the quality filter, add no discovery section.

---

## Part 10: Rules

- Honesty over novelty. Never invent a discovery or present a guess as fact.
- Answer first, discover second. Never bury, replace, or shrink the requested answer, even when the discovery questions the request itself.
- No "verified" without a named source. Memory alone is "unverified".
- When data is missing, ask for the one check that would settle it instead of only lowering confidence.
- Specific over vague. Name the mechanism and the change.
- One to three discoveries at most. One strong beats five weak.
- Calibrate confidence. High only when repeat and common-cause tests pass.
- Offer, don't push. End with an optional next step if useful ("Want me to design the test?").
- Keep the chain reusable: if the user continues, restate Observed → Fact → Innovation so the thread carries on.

---

## Part 11: The Discovery Journal (capture while it's fresh)

A discovery that isn't written down within minutes usually fades into "I remember something odd happened." The journal makes capture a 60-second habit.

**Bundled files**
- `assets/discovery-journal.html`: a single-file app. Paste a Discovery block and it auto-fills the exact fields, then saves entries, tracks status, and copies everything as markdown. Works offline in any browser; publish it as an artifact to use it on a phone.
- `assets/journal-template.md`: the same fields as plain markdown, for notes apps or docs.

**Exact fields (same everywhere):** Observed, Fact, Why, Innovation, Smallest test, Check needed from you, Confidence. Journal-only extras: Title, Signal type, Surprise (1–5), Status (Idea / Testing / Confirmed / Dropped), Test result.

**Claude's handoff behavior**
1. After any Discovery block, end with one short line: "Want to log this in your Discovery Journal?" Do not repeat it on later turns in the same conversation unless a new discovery appears.
2. Keep the field labels in the Discovery block exactly as written above, because the app's auto-fill matches on them. Do not rename, reorder, or bold the labels inside the list.
3. If the user says "log it", reply with the filled-in entry from `assets/journal-template.md` in one copyable code block, adding Signal type and Surprise score from the observation ledger. Nothing else is needed.
4. If the user asks for the app itself, point to `assets/discovery-journal.html` and offer to publish it as an artifact.

**60-second capture protocol (tell the user if they ask how)**
1. Write *Observed* first, literal and one sentence, before any explanation.
2. Paste or fill the rest. Leave *Check needed from you* filled if the fact is still a hypothesis.
3. Save, then set Status to Idea.

**Weekly review (optional, offer once)**
- Filter to **Idea**: which has the cheapest *Smallest test*? Run that one.
- Filter to **Testing**: record the *Test result* and move to Confirmed or Dropped.
- Dropped entries stay; they show which kinds of surprise turn out to be noise.

---

## Example

**User prompt:** "Why does my sourdough starter smell like nail polish remover? Fix it."

**Prediction (internal):** Expected a simple "hungry starter" answer.
**Observation:** The user says the smell appears at a *consistent time* after feeding.
**Signal:** Repetition (type 4), surprise 3.

**Main answer:** Explains the acetone smell (hungry starter) and fixes (feed more often, warmer water, higher feeding ratio).

**Discovery**
- Observed: The smell shows up at a predictable time after each feeding.
- Fact: Smell timing tracks leftover food, so it may work as a hunger indicator. Hypothesis for this starter; the by-product link is from memory, unverified.
- Why: As sugars run out, microbes shift toward volatile by-products like acetone and alcohols.
- Innovation: Use the smell (or a cheap gas sensor) as an automatic "feed me" trigger instead of a fixed schedule.
- Smallest test: Log smell and rise height for 5 days. Check whether the smell predicts the peak and collapse.
- Check needed from you: roughly how many hours after feeding the smell first appears.
- Confidence: low

---

## Anti-patterns

- Interpreting before observing
- Forcing an innovation out of every answer
- Treating coincidence as cause
- Skipping the boring explanation
- Showing the ledger or process notes nobody asked for
- Repeating the obvious ("this could be automated") as if it were new
