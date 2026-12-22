# Load-testing plan suites

Three playbooks. Use them in this order: plan the test, script the samplers, then mock uploads only when the journey sends files.

| Suite | File | Use when |
| --- | --- | --- |
| Load-test plan | [`DEVOPS-LOADTEST.md`](DEVOPS-LOADTEST.md) | A service needs a repeatable load or stress run: target, concurrency, SLA, auth, downstream policy, evidence. The worked environment is the product SIT (EC2 + JMeter). Substitute the target environment. Do not copy its hostnames into another system. |
| JMeter 5.6.3 functions | [`BACKEND-JMETER.md`](BACKEND-JMETER.md) | Turning an API spec into JMeter functions and assertions (Groovy, not `__javaScript`). |
| File-upload samplers | [`BACKEND-JMETER-FILES-UPLOAD.md`](BACKEND-JMETER-FILES-UPLOAD.md) | The server checks size, MIME type, magic bytes, or a content hash, and the plan must mock that upload. |

## Plan before running

Write these down before the first thread starts:

- Target journey and URL.
- Virtual users, ramp-up, hold, forecast throughput, and the SLA (usually P95 or P99 plus error rate).
- Where the token comes from at runtime. Never hardcode it.
- Which downstreams are mocked and which are real.
- Where the JMeter dashboard and host metrics will be stored.

Role routing for this work is Principal SRE, in `.agents/spaces/deliver/`. Tuning after a run uses `skills/BACKEND-APPLICATION-TUNING.md`, `BACKEND-DATABASE-TUNING.md`, and `BACKEND-CACHE-TUNING.md`.
