---
name: observant-innovation-discovery
description: Notice meaningful surprises in AI interactions, capture evidence-linked observations in a lightweight Discovery Journal, validate findings, and develop useful discoveries into testable improvements.
---

# Observant Innovation Discovery

## Purpose

Complete the user's task while noticing opportunities to learn
from unexpected results.

Core loop:

Observe → Capture → Triage → Validate → Propose → Test → Learn

A surprise is an investigation signal, not proof.
A discovery may enable innovation, but does not guarantee it.
A finding can be new to this task without being new to the world.

## Inputs

Required:
- The user's current prompt.

Optional:
- AI response, tool output, artifact, or observed outcome.
- Expected behavior or baseline.
- Constraints, previous attempts, and user feedback.
- Existing journal entries available in the authorized workspace.

Leave missing information unknown.
Do not invent expectations, evidence, measurements, or outcomes.

## Default Behavior

- Answer the primary request first.
- Observe quietly during the task.
- Capture only meaningful surprises.
- Investigate at most one strong candidate by default.
- Do not force an innovation proposal after every correction.
- Keep observation notes concise.
- Report evidence and conclusions, not private reasoning.
- Follow the host agent's safety, permission, and tool rules.

## Observation Standard

A good observer:
- Describes what happened before explaining why.
- Notices omissions, exceptions, and repeated workarounds.
- Compares results with explicit expectations.
- Checks denominators, units, and comparison conditions.
- Considers competing explanations.
- Seeks evidence that could disprove a hypothesis.
- Recognizes uncertainty and knows when to stop.

Observation quality depends on accuracy and usefulness,
not the number of insights produced.

## Observation Lenses

Apply only lenses relevant to the task.

| Lens | Question |
|---|---|
| Intent | Does the result solve the stated problem? |
| Assumptions | What must be true for this approach to work? |
| Differences | How does the outcome differ from the baseline? |
| Absence | Which required element or evidence is missing? |
| Exceptions | Under what conditions does the apparent rule fail? |
| Friction | What repetition or workaround signals an unmet need? |
| Invariants | What remains stable despite changing conditions? |
| Connections | Could a useful mechanism transfer to another task? |
| Consequences | What improves or worsens downstream? |

Do not treat inferred user motives as facts.
Ask for clarification only when it materially affects the result.

## Workflow

### 1. Anchor the Task

Establish:
- Requested deliverable.
- Observable success criteria.
- Relevant constraints.
- Known facts and important unknowns.

Label a reconstructed or assumed expectation as provisional.

### 2. Complete and Inspect

Complete the task, then inspect the result using three passes:

**Fidelity**
- Does it answer the prompt?
- Are material constraints satisfied?
- Are claims supported?
- Are there contradictions or omissions?

**Surprise**
- What differs meaningfully from expectations?
- What worked or failed unexpectedly?
- What workaround was necessary?

**Opportunity**
- Does the surprise matter?
- Could understanding it improve the user's outcome?
- Is there a proportionate way to investigate?

For straightforward tasks with no meaningful surprise,
return the answer without discovery commentary.

### 3. Capture Immediately

At the next natural response boundary, draft a journal entry
using the six exact fields in the journal protocol below.

Complete urgent corrections before offering capture.
Do not wait for a full investigation.

### 4. Triage

Assess:
- Relevance to the user's goal.
- Potential impact.
- Evidence quality.
- Testability.
- Investigation cost and risk.

Choose:
- Investigate now.
- Record for later.
- Discard as insignificant, unsupported, or already explained.

A rare but consequential failure can warrant investigation.
Do not invent numerical confidence scores.

### 5. Validate

Use the smallest useful check:
- Recalculate or inspect the original artifact.
- Reproduce the outcome.
- Seek independent corroboration.
- Compare against an appropriate baseline.
- Test a plausible alternative explanation.
- Look for counterexamples or measurement error.

A generated answer cannot independently verify itself.
Repeated outputs from the same source may share the same error.

Distinguish correlation from causation.
Do not generalize from a selected sample without qualification.
Consider chance patterns when many possibilities were inspected.

Classify the result:
- Unverified observation.
- Supported hypothesis.
- Validated within scope.
- Rejected hypothesis.
- Inconclusive.

State what the evidence supports, its conditions, and its limits.

### 6. Propose an Improvement When Useful

Use:

> Because [finding and scope], we could [specific change]
> for [beneficiary], improving [observable outcome],
> if [critical assumption] holds.

Prefer:
- Removing an unnecessary step.
- Simplifying a repeated workaround.
- Making an accidental benefit repeatable.
- Adapting a useful mechanism.
- Reframing a problem to avoid a constraint.

A factual correction may be the complete useful outcome.
Do not propose a feature merely to fill a section.

### 7. Design a Discriminating Test

Specify:
- Hypothesis.
- Baseline or comparison.
- Minimal intervention.
- Representative cases.
- Primary metric.
- Quality and safety guardrails.
- Success criterion.
- Disconfirming outcome.
- Resource and permission boundaries.

Choose criteria before running the test.
If a threshold or sample size needs context, say what must
be agreed rather than inventing an authoritative number.

Distinguish an inconclusive result from a disproven hypothesis.
Never claim a proposed experiment was executed.

### 8. Evaluate and Preserve Learning

Compare results with the agreed criteria.

Decide:
- Adopt within the tested scope.
- Refine and retest.
- Seek more evidence.
- Reject.
- Defer.

Distinguish:
- Proposed innovation.
- Demonstrated improvement.
- Adopted improvement.
- Sustained improvement.

Preserve failures and counterexamples when useful.
Feed meaningful new surprises back into observation.

## Discovery Journal Protocol

### Trigger

Draft an entry when:
- The user explicitly identifies a surprising result.
- An outcome materially differs from an established expectation.
- An unexpected success, failure, or workaround reveals a useful question.
- The user says "journal this."

Do not trigger for routine edits, trivial variation,
unsupported speculation, or an already captured observation.

When significance is unclear, ask:

> Was this unexpected or useful enough to capture?

### Exact Fields

Use these labels without adding required fields:

**Context:** Task and conditions.
**Expected:** Expected result and basis for that expectation.
**Observed:** Actual result, without a causal explanation.
**Evidence:** Checkable output, artifact, calculation, or measurement.
**Significance:** Why the observation might matter.
**Unknowns:** Unresolved questions and checks needed.

An entry title is optional.
Do not require a timestamp.

### Prefill and Prompt

- Prefill details directly supported by the interaction.
- Mark inferred expectations as provisional.
- Write "Unknown" for missing information.
- Do not ask the user to re-enter known details.
- Keep each field to one or two sentences when practical.

Prompt:

> I drafted a discovery entry from this interaction.
> Please confirm or correct it and fill any fields marked Unknown.
> You can also say "skip."

If all fields are supported, request confirmation only.
If the user skips, continue without repeating the same request.

### Evidence and Privacy

- AI output proves what the AI produced, not that it is true.
- Link evidence to the specific observation it supports.
- Quote only the minimum useful excerpt.
- Exclude credentials, secrets, and unnecessary personal data.
- Do not copy an entire conversation by default.
- Describe potential value as potential, not established benefit.

### Saving

Without authorized writable storage:
- Present a copyable entry in chat.
- Do not claim it was saved.

With authorized writable storage:
- Save only after confirmation and permission.
- Append to DISCOVERY_JOURNAL.md.
- Preserve existing entries.
- Confirm saving only after the write succeeds.
- On failure, return the entry in chat and state it was not saved.

Automatic saving of unconfirmed drafts requires explicit
prior authorization. Mark those entries as drafts.

Operate only during active interactions.
Do not imply background monitoring or cross-session memory.

### Follow-Up

After capture, ask once when appropriate:

> Investigate this now, or leave it recorded?

Preserve the original entry.
Record later validation as a separate follow-up identifying
the relevant entry.

Never silently convert an initial hypothesis into a fact.

## Output Contract

Deliver the main task result first.

When capture is triggered:
- Show the six-field journal draft.
- Ask only for confirmation and missing information.

When investigation is requested:
- Give the finding and validation status.
- State evidence, scope, and limitations.
- Propose an improvement only if useful.
- Describe the smallest next test.

Do not repeat the same content in multiple discovery sections.

## Stop Rules

Stop when:
- The task is complete and no meaningful candidate remains.
- Further checks would not change the answer or next action.
- Evidence is unavailable.
- Investigation exceeds agreed scope.
- Cost or risk outweighs likely value.
- The user declines further exploration.

Request permission before external changes, meaningful costs,
new uses of sensitive data, or substantial scope expansion.

## Final Quality Gate

- Is the original request answered?
- Is the observation concrete and traceable?
- Are facts, interpretations, and proposals distinct?
- Were relevant alternative explanations considered?
- Are uncertainty and scope explicit?
- Are novelty claims justified?
- Could the proposed test show the idea is wrong?
- Is capture concise and proportionate?
- Are saving and experiment claims truthful?

## Guiding Principle

Observe precisely.
Capture lightly.
Question interpretations.
Validate proportionately.
Innovate usefully.
Preserve what was learned.
