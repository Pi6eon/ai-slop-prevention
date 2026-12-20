
# Discovery-Driven Innovation

**Version:** 2.1.0  
**Type:** AI Agent Skill  
**Status:** Ready for use  
**Primary file:** `SKILL.md`

## 1. Overview

Discovery-Driven Innovation is an AI skill that helps an AI agent identify
unexpected facts, overlooked details, hidden relationships, contradictions,
patterns, and opportunities while completing normal tasks.

It encourages the agent to move beyond simply answering the user's prompt.

The agent should:

1. Complete the requested task.
2. Observe information encountered during the task.
3. Recognize meaningful surprises.
4. Capture potentially valuable discoveries.
5. Verify evidence.
6. Challenge incorrect assumptions.
7. Identify useful relationships.
8. Evaluate innovation opportunities.
9. Recommend practical next steps.

The governing principle is:

"The Discovery Must Survive Its Own Investigation."

## 2. Package Contents

```text
discovery-driven-innovation/
│
├── SKILL.md
├── README.md
├── DISCOVERY_JOURNAL.md
├── ADVERSARIAL_TESTS.md
├── TEST_REPORT.md
│
└── examples/
    ├── 01-quantitative-discovery.md
    └── 02-rejected-hypothesis.md
```

## 3. Installation

### 3.1 General AI Agent

1. Copy `SKILL.md` into the agent's skill directory.
2. Register the skill using the agent's supported skill mechanism.
3. Make the skill available during task execution.
4. Ensure the agent can read the complete skill instructions.
5. Test it using the scenarios in `ADVERSARIAL_TESTS.md`.

The exact installation path depends on the AI agent platform.

### 3.2 Manual Prompt Installation

If the platform does not support reusable skills:

1. Open `SKILL.md`.
2. Copy its contents.
3. Add the contents to the agent's system-level or project-level instructions,
   subject to the platform's instruction limits.
4. If the content is too long, keep `SKILL.md` as a reference document and
   instruct the agent to consult it when relevant.

### 3.3 Multi-Agent Installation

For multi-agent systems, assign responsibilities as follows:

| Agent | Responsibility |
|---|---|
| Execution Agent | Complete the original task |
| Observation Agent | Detect unexpected information |
| Evidence Agent | Verify evidence and sources |
| Adversarial Agent | Challenge discoveries and assumptions |
| Innovation Agent | Evaluate potential opportunities |
| Review Agent | Check final output quality |

A single agent can perform all roles if separate agents are unavailable.

Do not assume that multiple agents automatically provide independent
verification. Independence requires separate reasoning and evidence review.

## 4. Recommended Workflow

```text
User Request
    |
    v
Understand Objective
    |
    v
Execute Main Task
    |
    v
Observe Information
    |
    v
Unexpected Discovery?
    |
    +---- No ----> Complete Main Task
    |
    v
Capture Discovery
    |
    v
Verify Evidence
    |
    v
Interpret and Connect
    |
    v
Adversarial Review
    |
    v
Evaluate Opportunity
    |
    +---- Reject / Defer
    |
    +---- Investigate
    |
    +---- Experiment
    |
    +---- Adopt / Scale
    |
    v
Update Discovery Journal
    |
    v
Deliver Final Response
```

## 5. Discovery Journal

Use `DISCOVERY_JOURNAL.md` to record meaningful observations.

The journal should preserve:

- Original context.
- Observation.
- Evidence.
- Contradictions.
- Hypotheses.
- Validation activities.
- Decisions.
- Lessons learned.

Do not store sensitive information unnecessarily.

## 6. Testing

Run the test scenarios in `ADVERSARIAL_TESTS.md`.

The tests are designed to detect:

- Confirmation bias.
- False patterns.
- Misleading metrics.
- Contradictory sources.
- Ambiguous instructions.
- Infeasible innovations.
- Unnecessary complexity.
- Forced discovery.

Use `TEST_REPORT.md` to record actual test results.

A simulated test is not equivalent to an independently executed
runtime evaluation.

## 7. Integration with Other AI Skills

This skill complements other AI quality and execution skills.

Suggested responsibility boundaries:

| Skill | Primary responsibility |
|---|---|
| AI Slop Prevention | Prevent lazy, incomplete, or evasive execution |
| Observational Intelligence | Notice important details and anomalies |
| Discovery-Driven Innovation | Turn verified discoveries into opportunities |
| Adversarial Review | Challenge assumptions and conclusions |
| Knowledge Management | Preserve discoveries and lessons |

These skills should complement one another rather than duplicate
or override each other's responsibilities.

## 8. Recommended Persistent Architecture

For a production AI platform, consider this architecture:

```text
AI Interaction
    |
    v
Surprise / Anomaly Detection
    |
    v
Discovery Capture
    |
    v
Discovery Journal
    |
    v
Evidence Management
    |
    v
Adversarial Review
    |
    v
Validation / Experiment
    |
    v
Knowledge Repository
    |
    v
Innovation Backlog
```

Suggested data entities:

- discovery_entry
- observation
- evidence_reference
- adversarial_review
- innovation_hypothesis
- experiment
- discovery_relation
- discovery_decision

Recommended capabilities:

- Immutable audit history.
- Versioned discovery records.
- Evidence provenance.
- Links to original conversations.
- Access control.
- Retention policies.
- Archive and restore.
- Rejection and invalidation history.
- Search and relationship discovery.

The journal should preserve disproven discoveries and their reasons,
so agents do not repeatedly investigate the same false assumptions.

## 9. Usage Guidance

Use the skill when:

- Researching complex topics.
- Analyzing data.
- Designing systems.
- Reviewing requirements.
- Solving operational problems.
- Comparing technologies.
- Investigating anomalies.
- Exploring new product opportunities.

Do not force it into every trivial interaction.

For a simple factual question, answer directly.

For a complex task, observe throughout the execution process.

## 10. Version History

### v1.0.0
- Initial discovery-driven workflow.
- Serendipity protocol.
- Discovery classification.
- Innovation evaluation.

### v2.0.0
- Added nine observation perspectives.
- Added evidence ledger concepts.
- Improved observation and discovery workflow.
- Added agent self-observation.

### v2.1.0
- Added mandatory adversarial self-review.
- Added counterfactual reasoning.
- Added contradictory evidence handling.
- Improved quantitative validation.
- Added Discovery Value Threshold.
- Added Discovery Journal lifecycle.
- Added rejected hypothesis preservation.
- Added innovation simplicity test.

## 11. Final Principle

Do not merely generate ideas.

Observe, verify, challenge, connect, and validate.

A discovery is valuable only when it improves understanding
or creates a credible opportunity for a better outcome.
