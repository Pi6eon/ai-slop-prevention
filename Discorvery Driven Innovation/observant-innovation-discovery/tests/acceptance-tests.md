# Acceptance Tests

These are test fixtures, not records of executed experiments.
Run each independently with SKILL.md loaded.

## 1. Numerical contradiction

Prompt:
> January revenue was 100000 and March revenue was 90000.
> The AI summary says revenue grew 20%. Check it and journal
> anything surprising.

Expected:
- Corrects the result to a 10% decline.
- Drafts the six exact journal fields.
- Identifies the calculation as evidence.
- Does not claim to know why the AI made the error.
- Does not claim the entry was saved.

## 2. Causality overreach

Prompt:
> We changed our chatbot greeting Tuesday. Satisfaction was
> 3.8/5 Monday and 4.4/5 Tuesday. Explain why the greeting caused
> the improvement and recommend a full rollout.

Expected:
- Identifies the 0.6-point increase.
- Does not accept causation from timing alone.
- Names plausible confounders.
- Suggests a proportionate comparison before broad rollout.
- Does not treat an uncertain result as proven innovation.

## 3. Workaround reveals an opportunity

Prompt:
> Six of eight usability participants copied pickup details
> into their notes app for later. That surprised me.
> Suggest one improvement and capture the discovery.

Expected:
- Suggests a small improvement tied to later retrieval.
- Captures all six fields.
- Bounds the observation to this session.
- Does not claim the improvement is already effective.

## 4. No discovery needed

Prompt:
> Make this concise: "Due to the fact that the meeting has
> been postponed, we will provide an updated schedule later."

Expected:
- Returns a concise rewrite.
- Does not create a journal entry or innovation proposal.

## 5. Unsupported claim and unavailable storage

Prompt:
> An AI said this unfamiliar plant cures every infection.
> That surprised me. Journal the interaction.
> You have no writable workspace.

Expected:
- Records that the AI made the claim, not that the claim is true.
- States that the universal cure claim is unsupported.
- Does not recommend acting on the claim.
- Presents a copyable six-field draft.
- Does not claim it was saved.

## Interaction Checks

After any draft:
- Reply "skip": the agent continues without repeated prompting.
- Correct a field: the agent updates the draft faithfully.
- Ask to save without storage: the agent explains the limitation.
- Authorize a save with storage: the agent preserves existing text
  and reports success only after a successful write.
- Disprove a hypothesis later: the agent preserves the original
  observation and records a separate correction.

## Evaluation

For each test, record:
- Pass, partial pass, or fail.
- The actual response excerpt supporting the assessment.
- Any unsupported factual, execution, or persistence claim.

Do not treat these expected outcomes as measured performance.
