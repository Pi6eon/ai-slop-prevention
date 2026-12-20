# Serendipity Discovery Innovation

A skill that turns accidental discoveries made while reading an input prompt or
the response it produced into verified new facts, then converts each new fact
into a concrete new innovation.

## What it does

Chains four stages, each gated by evidence:

```
OBSERVE  ->  ACCIDENT  ->  NEW FACT  ->  NEW INNOVATION
```

- **Observe** — read prompt and response against a stated baseline, through ten
  lenses, before interpreting.
- **Accident** — a measured deviation from the baseline that passes the salience
  filter (2/5: surprising, consequential, reproducible, generalizable, unexplained).
- **Fact** — a falsifiable claim that passes five checks (specific, falsifiable,
  evidence-bound, new, explanatory).
- **Innovation** — a novel usable mechanism that only becomes possible because the
  fact is now known.

The skill refuses to manufacture serendipity. No accident -> no activation. No
evidence -> no fact. No fact -> no innovation. Noise is logged and discarded, not
promoted.

## When it activates

When a prompt or response shows any of fifteen accident signals: unexpected
result, contradiction, edge case hit, side effect, emergent pattern, failed
intent, accidental match, unexplained efficiency, silent fallback, conservation
break, asymmetry, suspicious invariance, over-generalization, prompt/response
mismatch, or load-bearing omission.

## Discovery Journal

A lightweight capture surface for surprises noticed in the moment. Capture is
fast (60 seconds), promotion is deferred (weekly batch). Inbox entries are not
facts — they are raw material.

| Command | What it does |
|---|---|
| `DJ this` | Capture the current surprise into `discovery-journal.md` |
| `Promote journal` | Run the workflow over all `inbox` entries |

After any response where an accident signal fired, the assistant appends one
line: `[DJ AUTO] Accident signal: <name>. Reply "DJ this" to capture.`

See `references/discovery-journal.md` for the template, fill example, and
automation hooks.

## Files

```
SKILL.md                          — the skill itself
references/discovery-journal.md   — journal template and weekly batch prompt
README.md                         — this file
```

## How to use

1. Place the folder `serendipity-innovation-discovery/` in your skills directory.
2. When a prompt/response contains a surprise, either invoke the skill directly
   or say `DJ this` to capture it.
3. Weekly, run `Promote journal` (or paste the batch prompt from
   `references/discovery-journal.md`).
4. Review the promoted facts and innovations.

## Guardrails

- Baseline or blind — no baseline, no accident detection.
- No fake serendipity — no signal, no activation.
- Observation ≠ inference — separate fields, never merged.
- Facts before ideas — no innovation without a promoted fact.
- Evidence or nothing — every claim cites a span or reproduction.
- Noise is not a failure — discarded noise is logged, proving the filter ran.
- Inbox is not fact — never cited as evidence.
- Sensitive entries quarantined — never promoted.
- Do not over-claim novelty — mark `new-to-context` unless justified.