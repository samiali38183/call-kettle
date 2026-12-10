# Backend implementation and tests

This guide covers the call loop, tenant policy checks and tests in the public snapshot.

## 1. The product's tool-use loop

`backend/app/agent.py` runs one conversation per call.

1. A `CallSession` holds the history. `build_system_prompt` puts in the config facts and whether the line is open right now.
2. Each utterance is cleaned and sent to Claude Haiku with a typed tool list from `tools_for(config)`. A disabled tool isn't offered.
3. While the response stops with `tool_use`, the loop runs the tool through `_dispatch_tool`, adds a `tool_result` and calls the model again. `cost_guard.MAX_TOOL_ITERATIONS_PER_TURN` caps the iterations per turn, and `MAX_REPLY_TOKENS` caps reply length.
4. Before any text is spoken, guards run. `unsupported_claims` and `_guard_claims` stop the agent from saying it booked, cancelled or rescheduled unless the matching tool succeeded. `_fix_dates` corrects spoken dates.

The model proposes and the code decides. Anything with consequences is enforced in code, and I treat rules that only live in the prompt as weaker.

## 2. Schema validation

`backend/app/config.py` defines the config schema with Pydantic. Hours, timezone, the AI disclosure in the opening line, webhook URLs and demo-only options are checked when the YAML loads, so a bad value fails at load and not in the middle of a call. The `Policy` model (`can_book`, `can_reschedule`, `can_cancel`, `can_transfer` and the wording switches) is `extra: forbid`, so a misspelled policy key is an error. The top-level `ClientConfig` is not `extra: forbid`, so an unknown top-level key is ignored. That is a known gap.

`can_book`, `can_reschedule`, `can_cancel` and `can_transfer` gate their tools both when the tools are offered and when they are called. The wording switches (`can_quote`, dispatch fee text, address collection) are prompt rules only.

`tools.py` checks tool inputs again (`clean_text`, slot parsing, ownership checks on existing bookings by call or caller ID), so a bad model argument can't reach storage.

## 3. Tests as the gate

Run `cd backend && python -m pytest -q`. The suite covers failure modes as well as the happy path:

- `test_agent.py`, `test_failures.py`: loop behavior, model errors, fallback to the owner's phone
- `test_isolation.py`: one tenant's config can't read or book into another's data
- `test_frontdesk_concurrency.py`, `test_hardening.py`, `test_history_integrity.py`: races, malformed input, stored history consistency
- `test_config.py`: the schema rejects bad YAML
- `*_regressions.py`: each file pins a bug that was found and fixed

CI (`.github/workflows/ci.yml`) runs the same command on Python 3.12. Bug fixes should include a regression test that fails before the fix.

This snapshot isn't a perfect copy of the private suite. `backend/tests/snapshot_known_failures.txt` lists the tests that fail here because the export dropped files they read or rewrote their fixtures, and `conftest.py` marks them `xfail` so they stay visible in the pytest summary. Before I added that, CI on this repository was red because two test files couldn't be collected at all. A test gate is only as good as the process that keeps it green.

## 4. Checking public text

`marketing/pricing_audit.py` scans public text for a configured private price and for template tokens or structured-data keys that would render one. The price comes from an environment variable and is never stored in the repository. It checks public pages, and `backend/tests/test_pricing_audit.py` covers it with made-up prices. The private tool that checked copy against a table of product facts, and the sales documents it read, are not in this snapshot.

## 5. What to read

| Path | What's in it |
|---|---|
| `backend/app/agent.py` | The tool-use loop, session handling, claim guards, cost accounting |
| `backend/app/tools.py` | Server-side booking rules, ownership checks, escalation |
| `backend/app/config.py` | Pydantic tenant config with load-time validation and policy flags (only `Policy` is `extra: forbid`) |
| `backend/tests/` | Failure-mode tests, isolation tests, regression pins |
| `marketing/pricing_audit.py` | Scanner for a configured private price in public text |
