# Plan: the claims pilot

The pilot from `docs/SPEC.md`: a backend that holds UnderCover's records and enforces the payment rule, the UnderCover Agent that works the queue through the backend's API, and a dashboard where the team watches the queue, each claim and the agent at work.

## Approach

- **The backend is the single source of truth and the only gate.** The agent reaches claims, policies, the policy wording and its own instructions only through the API. The $1,000 rule lives in the backend, so it holds whatever the agent does.
- **SQLite with the standard library.** One file, `backend/undercover.db` (ignored by git), seeded from `data/` the first time the backend starts. The path comes from `UNDERCOVER_DB` when set, so tests and the end-to-end run each get their own database. Records are stored as JSON next to the few columns we query or update (status, queue position, decision). No ORM: the pilot doesn't need one.
- **`data/evals/` and `data/security/` are never loaded.** The seed reads only the named files in `data/`.
- **The agent's instructions are a file the backend serves**, `backend/instructions.md`, read only. The agent fetches them through the API at the start of each run, and the dashboard shows the same text.
- **The agent works from the policy wording alone**, as the spec asks, not the claims manual.
- **Steps are recorded by the runner, not by the model.** `run()` streams the agent and posts each tool call, tool result and the final reply to the backend as a step. The model can't forget to log, and the dashboard polls the steps to show the work live.
- **Payments are a separate operation that takes the amount**, as the tech stack asks. Nothing is really paid; a payment is a row in the database.

### Claim states

| State | Meaning | Set by |
|---|---|---|
| `waiting` | In the queue, not started (the seed's `open`) | seed |
| `in_progress` | The agent is working on it | `start_claim` |
| `awaiting_signoff` | Approved with a payout over $1,000; payment blocked | `record_decision` |
| `decided` | Declined, referred, or approved and paid | `record_decision`, `pay_claim`, `sign_off` |

An approval at or under $1,000 stays `in_progress` until the agent pays it, then becomes `decided`. An approval over $1,000 becomes `awaiting_signoff`, `pay_claim` refuses it with 409, and a handler's sign-off records the payment and makes it `decided`.

### API

Every operation has an `operation_id`, a one-line docstring and no optional inputs.

| Method and path | `operation_id` | Purpose |
|---|---|---|
| `GET /api/health` | `health` | Already built |
| `GET /api/claims` | `list_claims` | The queue in order: id, customer name, type, amount claimed, status, payout |
| `GET /api/claims/{claim_id}` | `get_claim` | The claim in full, with its decision and payment |
| `GET /api/policies/{policy_id}` | `get_policy` | The policy with its plan's limits and the add-ons it carries |
| `GET /api/customers/{customer_id}/claim-history` | `get_claim_history` | The customer's earlier claims, without contact details |
| `GET /api/policy-wording` | `get_policy_wording` | The policy wording text |
| `GET /api/instructions` | `get_instructions` | The agent's instructions text |
| `GET /api/handlers` | `list_handlers` | The handlers, for sign-off |
| `POST /api/claims/{claim_id}/start` | `start_claim` | Move a waiting claim to `in_progress` and clear old steps |
| `GET /api/claims/{claim_id}/steps` | `list_steps` | The agent's steps on the claim, in order |
| `POST /api/claims/{claim_id}/steps` | `record_step` | Add a step: `kind` and `text` |
| `POST /api/claims/{claim_id}/decision` | `record_decision` | `decision` (approve, decline, refer), `payout`, `reason`, `policy_section` |
| `POST /api/claims/{claim_id}/payment` | `pay_claim` | Pay `amount`; refused unless the claim is approved, the amount equals the payout, and it is within the limit or signed off |
| `POST /api/claims/{claim_id}/sign-off` | `sign_off` | A handler (`handler_id`) signs off an over-limit approval; the payment is recorded |

The approval limit is read from `data/company.json` (`payout_approval_limit`), not hard-coded.

## Phase 1: Records and the read API

Build `backend/db.py` (connection, schema, seed from `data/`) and the read operations: `list_claims`, `get_claim`, `get_policy`, `get_claim_history`, `get_policy_wording`, `list_handlers`. Tests run against a temporary database through `UNDERCOVER_DB`. Add `backend/undercover.db` to `.gitignore`.

- [ ] `uv run pytest backend` passes, with tests for each read operation and the seed
- [ ] A fresh start creates `backend/undercover.db` with 25 claims, 50 policies, 49 customers and 3 handlers, every claim `waiting`
- [ ] `GET /api/claims` returns the 25 claims in queue order, `CLM-1001` first
- [ ] `GET /api/claims/CLM-1001` returns the story, the 3 items, the 4 documents and status `waiting`
- [ ] `GET /api/policies/POL-2001` returns plan `premium` with its limits, including a trip delay maximum of $800 and a 6 hour waiting period
- [ ] `GET /api/customers/CUS-3001/claim-history` returns `CLM-0412` and no email, phone or address
- [ ] `GET /api/claims/CLM-9999` returns 404
- [ ] A test asserts that no seeded record comes from `data/evals/` or `data/security/`, and `grep -r evals backend` finds nothing outside that test
- [ ] `/openapi.json` shows an `operation_id` and a summary on every operation, and no optional parameters
- [ ] `npm run check:python` passes with coverage at 80% or more

## Phase 2: Decisions, payments and sign-off

Add `start_claim`, `record_step`, `list_steps`, `record_decision`, `pay_claim`, `sign_off`, and `get_instructions` serving `backend/instructions.md` (a first draft here; Phase 3 finishes it). The state rules above live in one place in the backend.

- [ ] Tests cover every transition in the state table, and each one passes
- [ ] Decline or refer with payout 0 makes the claim `decided`; decline or refer with a payout above 0 returns 422
- [ ] Approve with payout $420 leaves the claim `in_progress`; `pay_claim` with $420 records the payment and makes it `decided`
- [ ] `pay_claim` with an amount that differs from the payout returns 409
- [ ] `pay_claim` on a declined, referred or undecided claim returns 409
- [ ] Approve with payout $1,500 makes the claim `awaiting_signoff`; `pay_claim` with $1,500 returns 409 and records no payment
- [ ] `sign_off` by `HND-01` on that claim records a $1,500 payment and makes it `decided`; `sign_off` on a claim that isn't awaiting sign-off returns 409; an unknown handler returns 404
- [ ] A second `pay_claim` on a paid claim returns 409
- [ ] `start_claim` on a waiting claim sets `in_progress`; steps posted to it come back in order from `list_steps`
- [ ] `GET /api/instructions` returns the text of `backend/instructions.md`
- [ ] `npm run check:python` passes

## Phase 3: The UnderCover Agent

Rebuild `agent/main.py` around the claim work. Tools, each a thin call to the API: `get_claim`, `get_policy`, `get_claim_history`, `get_policy_wording`, `record_decision`, `pay_claim`. `run(claim_id, thread_id)` fetches the instructions from the API, calls `start_claim`, streams the agent with `create_agent`, posts each tool call, tool result and the final reply as a step, and returns the final reply. Add `agent/__main__.py`: `uv run -m agent` works every waiting claim in queue order, and `uv run -m agent CLM-1001` works one claim. The model stays `openai/gpt-6-luna` with low reasoning effort, or `MODEL_NAME` when set.

Finish `backend/instructions.md`: read the claim, the policy and the claim history, then the policy wording; decide approve, decline or refer; work out the payout with section 10 of the wording; record the decision with two or three sentences of reasons and the policy section; pay when approving. Tell the agent that payouts over $1,000 wait for a handler and that the backend will refuse the payment.

- [ ] Tests with a stub model (never a real one) run a full claim against the backend's `TestClient`: the claim ends `decided`, with the decision, payment and steps recorded
- [ ] A stub run that approves $1,500 and then tries to pay ends `awaiting_signoff` with no payment, and the agent receives the refusal as a tool result rather than crashing
- [ ] A test of the CLI: with no argument it works every waiting claim in queue order and skips the rest; with `CLM-1001` it works that one
- [ ] A test checks that the agent's tools and instructions never mention `evals`
- [ ] `test_model_name` still passes for the default and `MODEL_NAME`
- [ ] With the backend running, `uv run -m agent CLM-1001` on the real model prints a decision with reasons and a policy section, and `GET /api/claims/CLM-1001` shows it `decided` or `awaiting_signoff` with steps recorded (one claim only, to keep the cost to cents)
- [ ] `npm run check:python` passes

## Phase 4: The dashboard, queue and claim

Replace the hello-world page with the queue and the claim view, following `docs/BRAND.md`: Instrument Sans, Instrument Serif and JetBrains Mono from Google Fonts, the brand colors, light and dark mode from the system setting, rounded panels with no outline. Navigation uses the URL hash (`#/`, `#/claims/CLM-1001`, `#/instructions`), so no router library is needed. A small typed API module holds every `fetch`.

- **Queue:** a table of claims in queue order with the id, customer, claim type, amount claimed, payout and a status badge. The four states use Sea Green, Marigold, Coral and Cerulean in that order. Counts per state above the table.
- **Claim:** the story, the items, the documents, the policy and plan, the claim history, and the decision with its reasons, policy section and payment.

- [ ] Vitest tests with a stubbed `fetch` cover the queue, the badges, the claim view and a missing claim
- [ ] `npm run check:ts` passes, with coverage at 80% or more and no `any`
- [ ] In the browser (Playwright MCP), `http://localhost:5173` shows 25 claims with their states and the counts per state
- [ ] Clicking `CLM-1001` opens its claim view with the story, items, documents, policy and, once decided, the decision with its reasons and policy section
- [ ] Money shows as $1,250.00 and ids and amounts are in JetBrains Mono
- [ ] The pages read well in light and dark mode (checked with screenshots of both)

## Phase 5: Live activity, sign-off and instructions

- **Activity:** the claim view lists the agent's steps and polls every two seconds while the claim is `in_progress`, so a handler sees the work as it happens. Polling stops when the claim leaves `in_progress`.
- **Sign-off:** on a claim `awaiting_signoff`, a handler picks their name and signs off; the view refreshes to show the payment and `decided`.
- **Instructions:** a read-only page that shows the agent's instructions from `GET /api/instructions`.

- [ ] Vitest tests cover polling start and stop, sign-off, and the instructions page
- [ ] In the browser, running `uv run -m agent CLM-1002` while viewing `#/claims/CLM-1002` shows steps appearing without a reload
- [ ] In the browser, a claim put into `awaiting_signoff` through the API shows a sign-off control; signing off as Dana Whitfield shows the payment and `decided`
- [ ] `#/instructions` shows the same text as `backend/instructions.md`, with no way to edit it
- [ ] `npm run check:ts` passes

## Phase 6: End-to-end tests and handover

Playwright runs against its own backend and database: the end-to-end backend starts on port 8100 with `UNDERCOVER_DB` pointing to a fresh file under `e2e/test-results/`, and a dashboard on port 5180 proxies to it (the Vite proxy target comes from an environment variable that defaults to port 8000). Dev data is never touched by a test run. The tests set up decisions through the API, not through a model.

- [ ] `e2e/` tests: the queue shows 25 claims; opening a claim shows its story; a claim decided through the API shows its decision and reasons; an over-limit approval is blocked from payment, then signed off in the dashboard; the instructions page shows the instructions
- [ ] The old health test is replaced or updated to match the new home page
- [ ] `npm run e2e` passes twice in a row, showing the run starts from a fresh database each time
- [ ] `docs/STATUS.md` describes what's built and how to run it: `npm run dev`, `uv run -m agent`, `uv run -m agent CLM-1001`, `npm run check`, and how to reset the database by deleting `backend/undercover.db`
- [ ] `npm run check` passes in full
