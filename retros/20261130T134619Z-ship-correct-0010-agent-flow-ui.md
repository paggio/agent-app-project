---
lane: ship-correct
change: 0010-agent-flow-ui
run: changes/0010-agent-flow-ui/runs/20261130T115256Z
date: 2026-11-30
verdict: coherent-with-warnings
findings: 2 proposed, 6 recorded, 4 rejected
pr: https://github.com/paggio/agent-app-project/pull/55
---

## State audit

- **Control repo** — `feat/0010-agent-flow-ui` @ `c43966d` = origin. Dirty: `.gitignore` (`tmp/`, personal), four gitlinks uncommitted (correct; committed tree back at `repos.lock` since `1b06c55`). `contracts/` alone in `3e749c6` = `freeze_sha`; second home at `STATUS.md:6` (predates #52's template fix).
- **Submodules** — four slices on `feat/0010-agent-flow-ui` at their PR heads; analytics-dbt, metrics-gateway on `main` at the lock. Right for this lane.
- **Contract** — harvested in this run (`attempt-1/harvest.log`): no drift, the six framework 422s.
- **Assertions** — local 139/0 (27 change suite), job 1/1, e2e pass; remote 108/0 (26). The objection's criterion rests on one step whose oracle depends on the model choosing to call tools (`retry: 5`).
- **Cloud** — `dev-push-46426438340/run/verify-remote.json` `verified`; deploy set = PR heads fetched now (#12 `518caf5`, #11 `cda4735`, #6 `e41593c`, #5 `641438d`). Control ref `1b06c55`; HEAD differs by STATUS.md only.
- **Pull requests** — `gh`: all five OPEN, MERGEABLE, checks green; matches `prs.json`.
- **Gates** — check-docs 0 (2 warnings), manifest 0, test-hooks 0 on the change branch; `make check` 0 on this branch.
- **Stack** — local stack up. Dev up per the lane — not verified (ADR 0018).

## Findings

### F1 — a preflight slice fault was reported `fault: environment` with no owner, from a previous stack's container log
- **Evidence:** `runs/20261130T114630Z/verify.json` — `failed_stage` "preflight: chatbot-eval's vendored contracts/ differs …; the provider rejected the stack's credentials (backend.container.log)", `fault: environment`, `owners_failing: []`. `verify.sh` `finish()` greps `*.container.log` from `stack.sh dump` whenever `FAULT=slice`; at preflight that dump is the stack left by an earlier run. In `iterate.sh`, `environment` is `blocked`: no repair.
- **Change:** `STACK_STARTED`, set just before `stack.sh up`; the classifier runs only when it is 1.
- **Would have caught:** the run would have recorded `fault: slice`, `owners_failing: [chatbot-eval]`. Probed with a stubbed mirror: before → `environment []`; after → `slice ['x']`; a failure after `stack.sh up` still classifies `environment`.
- **Disposition:** proposed.

### F2 — a non-slice consumer is never published to and never checked; third occurrence
- **Evidence:** 0010 ship R6, 0010 ship-iterate R2, now objection part (2). `fanout.sh` vendors slices only; `verify.sh` preflight checks slices only; `check-docs [vendored-contracts]` self-skips in CI (`ci.yml`) and no lane runs `make check`. ADR 0008 claims "a frozen contract reaches every consumer".
- **Change:** `iterate.sh`, before any dispatch (and under `--dry-run`): `vendor-contracts.sh --check` over the non-slice repos; drift → exit 2, "make it a slice".
- **Would have caught:** 0010's first `/ship` run on 2026-11-27, before dispatch. Probed in a mirror with 0010's 11-27 slices and chatbot-eval at its lock (1.8.0 vs 1.9.0): before → exit 0; after → exit 2 naming `chatbot-eval/contracts/openapi.yaml`; with chatbot-eval at `641438d` → exit 0. Real tree, `0010 --dry-run` → 0.
- **Disposition:** proposed.

## Recorded, not proposed

- **R1 — "`answer` last" was asserted only on turns with no tools; second occurrence (0010 ship-iterate R1), and it became this correction.** No mechanism can say "a step where the promise can fail"; a phase-1 sentence is the only fix on offer.
- **R2 — the new ordering step passes on any one of five attempts, so an intermittent order regression is masked by retry.** First occurrence; the backend fix is meant to be deterministic.
- **R3 — no make target runs a change suite against the running stack; the lane hand-built a `smoke.py` call.** First occurrence (0010 ship-correct R5 was `make verify` vs `--verify-only`).
- **R4 — gitlinks committed on the change branch (`4e3e21b`); `dev-push.sh`'s local `deploy-set.py` (#48) refused before commenting.** The gate worked; cost one revert commit.
- **R5 — the ≥1-owned-step rule made a re-vendor-only slice invent a Phoenix step and a job, and the job exposed the seed skip (#54).** F2 makes such slices routine; the rule's cost recurs per contract change.
- **R6 — no step asserts a step's started name equals its completed name (`search_semantic` → `query_metrics`).** Folded into the backend slice; product criterion for a later change.

## Rejected

- **Expired AWS token needing `make login`, and a container holding the old one.** Human step, ADR 0016/0017.
- **`gh pr merge` API timeout.** Transient.
- **`.gitignore` `tmp/` uncommitted, fifth occurrence.** Personal, harmless.
- **The six never-observed 422s, the stack left up.** Known, accepted.

## Not verified

- Dev's live state — no AWS read.
- F1 and F2 against a real loop run — probed with mirrors only; a real run would need Docker, dispatch and a stale consumer.
