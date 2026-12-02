# Changelog

## Unreleased

- Keyboard slips run as the command they meant: `todayy`, `overduw`, `12 donr`, `pushh 12 Monday` print `(read as: adj …)` and never reach the model. Only the command word is fixed, only its last letter, only to a neighbouring key; real words one key away (`dome`, `pushy`) are left alone (`router.fix_slips`)
- Todoist's own passing failures (502, 503, 504) are retried after a short wait, with the same request id; past three tries it says so
- Eleven new lessons from the private original: a typo shouldn't cost a model call, remove the step the user always types next, a list to read and a queue to work sort differently, every backend gets the same answer format, a name nobody resolved fails quietly, one install with thin launchers, a second identity shares the memory, boilerplate goes once, a spending cap is a smoke alarm, back up what the helpers remember, many cooks need breadcrumbs
- docs/upwork.md: two accounts on one desk, and the queue that serves the next draft
- The test fakes can answer Todoist with a passing 503 (`fake.hiccup`); 45 tests
- Todoist's "too many requests" (429) is retried after the wait Todoist names (Retry-After or `error_extra.retry_after`, up to 60 seconds, 3 tries), with the same `X-Request-Id` so a landed write isn't applied twice; past that it says so plainly
- A lesson on fresh donuts: why the newest item comes first, where the phrase comes from, and the rule (sort by freshness alone; the verdict is a label, never a place in line)
- Eight new lessons from the private original: a list shows only what you can still act on, the platform's form decides the shape, guard the outbound text, ask the service how fast, don't fetch twice what one call can carry, a silent wait looks like a hang, too many authors make rules that contradict, back up before you fix data
- The test fakes can throttle Todoist writes (`fake.throttle`) and record each write's request id; 42 tests
- An out-of-credit model account now says so plainly ("out of credit … add credit, then try again") instead of "Anthropic error 400", and is never presented as a rate limit; the deterministic packet still prints
- Five new lessons from the private original: a refusal shaped like an answer, out of credit ninety-nine times, the schema said text but the model sent a number, put what to act on where the scroll stops, and the clock goes last
- The test fakes can answer model calls with an error (`fake.model_error`); 41 tests

## 0.1.0 (2026-10-24)

First release: a clean rewrite of the Blackbox engine, with no personal data.

- Todoist tasks with short permanent numbers and a local, append-only change history (`ledger`)
- A deterministic plain-English router, with short forms (`push 12 Monday`, `done12`, `12 13 done`), misfire help, a compound-input refusal, and a replay test of recorded phrasings
- Minutes from plain sentences, with supersede, strike and resolve
- Morning, night and weekly briefs: packet, one model call, stored; the packet is printed when no model is set up
- "What am I forgetting" with snoozes that keep their reason
- Model suggestions offered, never run, and announced when they lapse
- Per-job model routes and effort, refusal fallback, and a cost ledger
- `adj who is` reads an oversoul people folder
- `adj init` guided setup; `adj status`
- Encrypted backup with a restore test every run; release check with a private denylist
- 40 tests that run the real CLI against in-process fakes
