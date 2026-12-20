# Test Suite: Serendipitous Innovation Discovery (`SKILL.md`)

Below are 4 test prompts run through the **Best Observant** loop (*Accident → New Fact → New Innovation*) to demonstrate how each trigger condition behaves in practice.

---

## Test 1: Trigger — *Conspicuous Omission* (Absence & Silence)
- **Domain:** Product Design / UX
- **Input Prompt:** *"Design a minimalist habit-tracking app dashboard that helps busy parents never miss a daily habit."*
- **Simulated Response:** Provided a clean mobile UI layout with streaks, push notifications, daily checkboxes, and a progress ring.
- **Observant Lens Used:** *Absence & Silence*

> ### Serendipity Log
> - **Observation (Accident):** The response included reminders, streaks, and checkboxes, but conspicuously omitted any way to handle *missed* days or partial completion—even though the target user was "busy parents."
> - **New Fact:** Standard habit UIs assume binary compliance (done/not done) and punish disruption, which creates guilt-driven churn for users with unpredictable schedules.
> - **New Innovation:** **Elastic Habit Recovery ("Grace Modes")** — Instead of breaking a streak, users tap a "Chaos Day" toggle that automatically scales a habit down to a 2-minute micro-version and preserves momentum.
> - **Next Prompt to Test:** *"Redesign the habit-tracking dashboard around 'minimum viable habits' and zero-guilt recovery flows for unpredictable days."*

---

## Test 2: Trigger — *Cross-Domain Spillover*
- **Domain:** Software Engineering
- **Input Prompt:** *"Explain how to optimize API rate limiting for a multi-tenant SaaS app experiencing sudden traffic spikes."*
- **Simulated Response:** Covered token buckets and sliding windows, but accidentally used a *traffic roundabout vs. traffic light* metaphor to describe how bursts smooth out.
- **Observant Lens Used:** *Expectation vs. Reality Delta*

> ### Serendipity Log
> - **Observation (Accident):** The response used a physical roundabout metaphor instead of standard queue-theory terminology.
> - **New Fact:** Unlike hard stop/go limits (traffic lights), smooth entry shaping reduces perceived latency and prevents synchronized retry storms from hitting the server at the exact same second.
> - **New Innovation:** **Adaptive Yield Rate-Limiting** — An API middleware that dynamically trades small, jittered delays (instead of hard `429 Too Many Requests` errors) when tenant traffic approaches threshold, keeping UX fluid during spikes.
> - **Next Prompt to Test:** *"Write a middleware spec for a jittered 'yield' rate limiter that degrades latency smoothly before returning a hard 429 error."*

---

## Test 3: Trigger — *Productive Error*
- **Domain:** Education / Knowledge Work
- **Input Prompt:** *"Create a 5-day crash course for beginners to learn SQL joins."*
- **Simulated Response:** Day 1 started with `INNER JOIN` using a confusing two-table Venn diagram where the user's mental model broke down on duplicate rows (fan-out).
- **Observant Lens Used:** *Pattern Friction*

> ### Serendipity Log
> - **Observation (Accident):** The Venn diagram explanation accidentally hid the fact that SQL joins *multiply* rows on one-to-many matches rather than just overlapping sets.
> - **New Fact:** Beginners struggle with SQL joins not because of set logic, but because the visual metaphor (Venn diagrams) misrepresents row cardinality.
> - **New Innovation:** **Match-Grid Join Simulator** — A teaching tool that replaces Venn diagrams with visual "row-pairing grids" that explicitly show rows duplicating and vanishing in real time as join types change.
> - **Next Prompt to Test:** *"Rewrite Day 1 of the SQL join crash course using row-matching tables instead of Venn diagrams, specifically highlighting one-to-many fan-out."*

---

## Test 4: Trigger — *Constraint Friction*
- **Domain:** Creative / Content Workflow
- **Input Prompt:** *"Summarize this 20-page technical spec into exactly 3 bullet points without losing any edge cases."*
- **Simulated Response:** Produced 3 dense, run-on bullets that were technically accurate but completely unreadable for a quick scan.
- **Observant Lens Used:** *Non-Judgmental Curiosity*

> ### Serendipity Log
> - **Observation (Accident):** Satisfying "3 bullets" and "no lost edge cases" simultaneously forced the output into unreadable walls of text.
> - **New Fact:** Compression constraints do not reduce complexity; when strict brevity meets strict completeness, complexity simply shifts from *vertical length* to *horizontal density*.
> - **New Innovation:** **Two-Layer Progressive Spec Summary** — A reusable prompt template that always outputs a 3-bullet "Executive Spine" paired with an expandable "Edge-Case Appendix" keyed to each bullet.
> - **Next Prompt to Test:** *"Create a prompt template that enforces a 3-bullet Executive Spine while mapping every edge case into a linked risk table."*
