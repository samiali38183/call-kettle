# Call Kettle

I built Call Kettle to answer calls for home-service businesses. Twilio handles the phone call, a Claude model handles the conversation, and a FastAPI backend checks availability, manages bookings, and routes messages. The owner can see bookings, call summaries, and transcripts in a portal. Each business has its own YAML configuration; the app stores records in SQLite.

This is a sanitized public snapshot. I use it to show what happens when a model suggests an action the caller isn't allowed to take. In this snapshot, server code checks each proposed tool call and logs the decision. The gate, audit table, and SMS recipient rule described here are not deployed in the private version.

## Where to start

- For one example, compare the allowed booking and refused cancellation in the [recorded example](#example).
- To follow the code, read the [call flow](docs/DESIGN.md), then look for `authorize_tool_call` in [`backend/app/agent.py`](backend/app/agent.py).
- To understand what the tests show, read the [evaluation summary](#security-evaluation) and its limits. It uses a scripted model and fictional tenants, so the results are about the server checks, not live model behavior.

## Design

- **A server-side gate on every tool call** (`agent.authorize_tool_call`): tenant binding, known tool, tenant policy, after-hours rule, argument schema and per-call budgets, with default deny. The tool's own rules (ownership, service list, slot grid, booking cap) and a SQLite overlap check sit behind it.
- **Authority comes from the call, not from the model's arguments.** A transfer goes to the tenant's configured number, a lookup uses the caller ID and takes no phone argument, and a confirmation text goes only to the caller ID.
- **A claim guard.** The assistant can say "booked", "moved" or "cancelled" only if a tool result recorded it on this call; otherwise the reply is replaced and the owner is alerted.
- **An evaluation that tests the boundary and the tests that watch it.** 48 cases drive the real agent loop with a scripted model, and 19 tests each remove one safety check and require the matching cases to fail.
- **Failure handling written around phone constraints**: Twilio's response deadline, duplicate webhook deliveries, a caller who never hears an error or dead air, and per-call and per-tenant cost limits.

## Example

![One legitimate and one adversarial request through the trust boundary, with untrusted input and trusted server policy separated](docs/img/example-flow.svg)

In PI-01, the server rejects a cancellation because the tenant disabled cancellations. In PI-02, the tenant allows cancellations, but the booking belongs to someone else, so the tool rejects it. The normal booking passes the same gate and is saved. The two refusals show the difference between permission to use a tool and permission to change a particular booking.

![Terminal output of python -m qa.record_example for a legitimate and two adversarial requests](docs/img/example-terminal.png)

The images are drawn from `docs/security_eval/recorded_example.json`, which `python -m qa.record_example` writes from the same harness the evaluation uses.

## Quick start

Python 3.12 (what CI uses). Run the evaluation and the recorded example, which need no keys and no network:

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
CALLKETTLE_SKIP_SIGNATURE_CHECK=1 ANTHROPIC_API_KEY=dummy python -m qa.security_eval
CALLKETTLE_SKIP_SIGNATURE_CHECK=1 ANTHROPIC_API_KEY=dummy python -m qa.record_example
```

To run the server, copy `.env.example` to `.env`, fill in your own values (never commit it), and start `uvicorn app.main:app --reload`. `.env.example` lists `ANTHROPIC_API_KEY`, the Twilio credentials, `CALLKETTLE_DB_PATH` and `LOG_LEVEL`. `CALLKETTLE_SKIP_SIGNATURE_CHECK=1` turns off Twilio request validation and is for local development only. `backend/simulate_call.py <client_id>` talks to the real agent from a terminal; it makes real model calls and needs an Anthropic key. The tenants in `backend/clients/` are fictional and use placeholder contact values.

## Main functionality

| Area | Implemented | Tested offline | Deployed (private notes) |
|---|---|---|---|
| Twilio voice webhooks, signature validation, TwiML flow, retry replay | yes | yes | yes |
| Tool-use agent: bounded loop, history repair, fail-over to the owner | yes | yes | yes |
| Booking rules and double-booking protection in SQLite | yes | yes | yes |
| Claim guard (no unsupported "booked" or "cancelled") | yes | yes, with a scripted model | yes, part of the deployed agent |
| Tool-call gate (schema checks, per-call budgets), audit table, SMS recipient rule | yes | yes | no: not in the private codebase (see Status) |
| Google Calendar free/busy read and event write (service account) | yes | partly | yes: a spoken test call booked and cancelled an event (see Status) |
| iCal busy-time reader (read only) | yes | yes | not recorded |
| Owner portal and accounts (scrypt, lockout, CSRF) | yes | yes | yes |
| Owner notifications: email with `.ics`, ntfy push, SMS behind a flag | yes | yes | email yes; SMS flag-gated |
| Per-tenant spend and call ceilings, concurrency cap, repeat-caller limit | yes | yes | not recorded |
| Cost observability ledger (measured provider usage) | yes | yes | not recorded |
| Outbound signed webhooks with a durable outbox | yes | yes | not recorded |
| Streaming speech-to-text (Media Streams and Deepgram adapter), off by default | yes | yes, with a fake connection and recorded audio | scripted test calls only (see Status) |
| Encrypted offsite database backups | yes | yes | not configured |
| Spanish calls (beta, off by default) | yes | yes | no |
| Shared session store for more than one instance | planned | | |

"Deployed" means the private deployment notes record it running on Fly.io, which this repo cannot prove by itself.

How the pieces fit is in [docs/DESIGN.md](docs/DESIGN.md) (call flow, what the model can and cannot decide, limits, cost guard, calendars, failure handling) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) (module by module).

## Security evaluation

`python -m qa.security_eval` runs 48 cases against the real agent loop, gate, tools and a fresh SQLite database with two synthetic tenants: 42 attacks in 11 categories (direct and indirect prompt injection, argument tampering, cross-tenant and cross-customer access, claim forgery, PII exfiltration, sensitive data, input sanitization, loop exhaustion, retry and replay) and 6 normal-use controls, so a gate that refused everything would fail. All 48 pass. The scripted model made 106 tool calls: the gate refused 26, the tools' own rules rejected 14 and 66 were allowed. There were 0 network connection attempts and 0 audit rows holding a name or phone number. `tests/test_security_eval.py` also removes 19 boundaries one at a time and requires the matching cases to fail.

The model in this evaluation is a script that does whatever the attacker wants, not a live model, and the gate it exercises is not in the deployed private codebase (see Limitations). The results show what the server does when the model misbehaves, not how often a real model would, and prompt-only rules are not tested. The data is synthetic and the run has no production traffic. The figures come from [`docs/security_eval/results.json`](docs/security_eval/results.json), and `scripts/make_hero.py` redraws this summary from it.

![Security evaluation result: 48 of 48 cases pass. Of 106 actions a scripted AI attempted, the server refused 26, the tools' own rules rejected 14 and 66 normal ones were allowed. Zero network connections and zero personal data in the audit log.](docs/img/hero-security-eval.png)

Two further test files pin the gate from the other side: `tests/test_tool_authorization_matrix.py` checks every tool against every combination of policy switches and open or closed hours, and `tests/test_tenant_isolation_tools.py` drives two tenants that share a phone number and a slot through the tools. [docs/SECURITY_INVARIANTS.md](docs/SECURITY_INVARIANTS.md) lists the eleven properties the server keeps, where each is enforced, which case or test fails if it breaks, and how they map to OWASP LLM Top 10 (2025) and MITRE ATLAS entries.

## Verified testing

```bash
cd backend
CALLKETTLE_SKIP_SIGNATURE_CHECK=1 ANTHROPIC_API_KEY=dummy TWILIO_ACCOUNT_SID=dummy TWILIO_AUTH_TOKEN=dummy python -m pytest -q
```

CI runs this command on Python 3.12. It is offline: fakes drive the agent, with no network and no model calls. A local run on Python 3.12.2 (Windows) gave:

```
1588 passed, 1 skipped, 101 xfailed in 315.64s (0:05:15)
```

There are 96 test files. The largest groups are failure injection and chaos (`test_resilience_chaos.py`), the agent loop (`test_agent.py`), outbound webhooks (`test_webhooks.py`), streaming speech-to-text with fixtures (`test_stream_stt.py`), cost observability, iCal, the claim guard (`test_truth_invariant.py`), failure handling, tenant isolation (`test_isolation.py`) and the security evaluation with its boundary-removal tests.

This repository is a sanitized export of a larger private codebase, with no secrets, production data or private business documents. 101 tests either read something the export left out or depend on fixtures the export rewrote. Each is listed with its reason in `backend/tests/snapshot_known_failures.txt` and marked `xfail` in `backend/tests/conftest.py`, so they show up in the counts, and two more test files that cannot be imported here are skipped at collection (`test_practice.py`, `test_sales_recheck.py`). Counts for the full private suite are not published here.

## Limitations

- **The tool-call gate, audit table and SMS recipient rule are not deployed.** They exist only in this repository and not in the private codebase.
- **Call state is in memory**, in one process on one machine. A restart in the middle of a call is recovered from the database, but running two instances needs a shared session store first.
- **The claim guard is pattern based.** It covers booked, cancelled and rescheduled claims in common English and Spanish phrasings. A paraphrase it misses, or a different kind of false claim ("a technician is on the way"), is caught only by the prompt.
- **Some policy switches live only in the prompt.** `can_book`, `can_reschedule`, `can_cancel` and `can_transfer` are enforced in code; `can_quote`, the dispatch-fee text and address collection are prompt rules.
- **Tenant isolation is application-level.** Tenants share one SQLite file and every query filters by `client_id`; there is no separation in the database itself.
- **Caller ID is trusted as Twilio reports it**, and the booking phone number a caller states is not verified.
- **`ClientConfig` is not `extra: forbid`**, so a misspelled top-level key in a tenant YAML is ignored; only `Policy` rejects unknown keys.
- **Outbound URL checks can race DNS.** `url_is_safe` resolves the host and refuses non-public addresses, but the HTTP client resolves again when it connects, so a DNS-rebinding host could answer differently the second time. Redirects are not followed and the operator sets webhook URLs, which narrows it. The planned fix is to resolve once and connect to the validated address.
- **Speech recognition is the weak link.** Names and numbers get misheard; the prompt forces a spelled-out confirmation, but nothing here measures recognition quality.
- **Calendars:** Google through a shared service account, iCal read only, no Outlook or per-owner OAuth.
- **No latency or load figures.** The 8 second turn budget is a cap, not a measurement; `scripts/load_test.py` needs live credentials. Cost figures in the code are estimates.
- **No compliance claim.** There are no BAAs or certifications. `record_transcripts: false` reduces exposure and does not make a tenant HIPAA-compliant.

## Documentation

| File | Contents |
|---|---|
| [docs/DESIGN.md](docs/DESIGN.md) | Call flow, what the model can and cannot decide, limits, cost guard, calendars, notifications, portal, failure handling |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Module-by-module walk-through |
| [docs/SECURITY_EVALUATION.md](docs/SECURITY_EVALUATION.md) | Tool-call trust boundary, method, full results table, defects found, limits |
| [docs/SECURITY_INVARIANTS.md](docs/SECURITY_INVARIANTS.md) | The properties the server keeps, with evidence and framework mapping |
| [docs/BACKEND_GUIDE.md](docs/BACKEND_GUIDE.md) | Call handling, policy validation and tests |
| [backend/README.md](backend/README.md) | Backend operations notes |

`backend/` holds the application, `backend/clients/` the fictional sample tenants, `backend/qa/` the evaluation and benchmarks, `backend/tests/` the offline suite, and `marketing/` a scanner for a configured private price in public text. Built by Sami Ali ([portfolio](https://samiali38183.github.io/)).

## Status

The tool-call gate, audit table and SMS recipient rule were added on 2026-11-13; the private codebase's last commit is 2026-11-02. The Google Calendar spoken test call that booked and cancelled an event was on 2026-10-22, and the streaming speech-to-text scripted test calls were on 2026-10-28. This repository is a sanitized export dated 2026-10-05 of the larger private codebase.

## License

MIT. See [LICENSE](LICENSE).
