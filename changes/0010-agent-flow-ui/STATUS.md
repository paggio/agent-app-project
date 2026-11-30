# 0010 — agent flow in the UI — status


## Contract freeze

- SHA: `3e749c6` (full in `change.yaml`); supersedes `76ac577`
- Frozen: 2026-11-27

## Pull requests

| Repo | Branch | PR | CI | Merged |
| --- | --- | --- | --- | --- |
| chatbot-backend | `feat/0010-agent-flow-ui` | [#12](https://github.com/paggio/chatbot-backend/pull/12) | ☑ | ☑ |
| frontend | `feat/0010-agent-flow-ui` | [#11](https://github.com/paggio/frontend/pull/11) | ☑ | ☑ |
| infra | `feat/0010-agent-flow-ui` | [#6](https://github.com/paggio/infra/pull/6) | ☑ | ☑ |
| chatbot-eval | `feat/0010-agent-flow-ui` | [#5](https://github.com/paggio/chatbot-eval/pull/5) | ☑ | ☑ |

Merge order: chatbot-backend (additive, backward compatible) → infra → frontend (needs the stream and capabilities). chatbot-eval any time (vendored contract only).

## Deploy verification

<!-- Maintained by ./scripts/iterate.sh — edits between the markers are overwritten.
     A green CI column means each repo is internally consistent; this line is the only
     thing that says they work together. -->

<!-- iterate:begin -->
- **verified-local** — 20261130T115256Z, 1 attempt(s)
- first dispatch: chatbot-backend chatbot-eval (`--only`)
- report: `changes/0010-agent-flow-ui/runs/20261130T115256Z/report.md`
<!-- iterate:end -->

### Merged — 2026-11-30, /realign

- Merged: chatbot-backend#12, infra#6, frontend#11, chatbot-eval#5, agent-app-project#53.
- `repos.lock`: analytics-dbt `3fd9eab`, chatbot-backend `2787347`, chatbot-eval `fbd4e4d`,
  frontend `23eb2c9`, infra `5d14b58`, metrics-gateway `9b85088`.
- Contract: agrees with what is served; the same six framework-declared 422s left unpromised.
  Every consumer's vendored copy matches.
- Promoted to `smoke/baseline.yaml`: session refusals, role and capabilities, the streamed
  turn and its stored steps, `answer` last on a calls turn and (`remote`) on a metrics turn,
  per-chat agents, the proxy (`local`) and edge (`remote`) hops. Not the eval-dataset step
  (reads a job's output, `docs/adr/0014`) or in-repo checks.
- Local baseline on a restarted stack: 129/0; e2e 106/106.
- The pin on dev: `/dev-push --lock` [46463261795](https://github.com/Paggio/agent-app-project/actions/runs/46463261795) verified, 106/0; `/dev-eval` [46465324737](https://github.com/Paggio/agent-app-project/actions/runs/46465324737) passed. Dev is up.

- Pre-merge: feat-branch `/dev-push` [46426438340](https://github.com/Paggio/agent-app-project/actions/runs/46426438340) verified 108/0 — superseded by the pin's run above.

## Blockers

- PR #51 (realign 0009) merged 2026-11-27; this branch is current with `main`.

## After merge

- [x] `./scripts/lock.sh` and commit `repos.lock`

## Corrected, 2026-11-27 — /ship-correct

- Wrong: e2e failed on 0009's `metrics.spec.ts` — the cold local gateway served no release (`no_release`), and the repair was routed to frontend.
- Criterion: unchanged and already failing; the cause was the harness. Fixed in harness PR #52 (merged): verify seeds a metrics release (ADR 0021). Re-verified 128/0, e2e 102/102.

## Amended, 2026-11-27 — /ship-iterate

- Added: the person picks the agents per chat (tick boxes on a new chat, `general` always on);
  locked at the first message and shown read-only in the conversation. Server-enforced:
  `Thread.agents`, routing bounded by it. Contract re-frozen at `3e749c6` (1.9.0, unmerged).
- Slices re-dispatched: chatbot-backend, frontend. Infra unchanged.
- Also asked: screenshots at the top of this repo's `README.md` — taken from the local stack
  (same commits as dev; dev's registration is closed to the harness) into `docs/screenshots/`.
  No step asserts it.

## Corrected, 2026-11-30 — /ship-correct

- Wrong: on a metrics turn `answer` started before the agent's gateway tool steps; and chatbot-eval still vendored `openapi.yaml` 1.8.0, so `check-docs` exited 1.
- Criterion: "`answer` last" was always in the brief and contract, but asserted only on turns with no tools — now asserted on a metrics turn and in every stored turn. chatbot-eval became a slice; its oracle is verify's vendored-contracts preflight, plus the eval job.
