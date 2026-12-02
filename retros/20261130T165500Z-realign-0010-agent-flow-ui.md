---
lane: realign
change: 0010-agent-flow-ui
run: none
date: 2026-11-30
verdict: coherent-with-warnings
findings: 2 proposed, 5 recorded, 3 rejected
pr: https://github.com/paggio/agent-app-project/pull/57
---

## State audit

- **Control repo** — on `chore/realign-0010-agent-flow-ui` at `d32c05a`; only the user's uncommitted `.gitignore` `tmp/`. `contracts/` untouched since `3e749c6` (0010 amendment); nothing to freeze in a realign.
- **Submodules** — all six on `main`, each matching `repos.lock` on the realign branch (backend `2787347`, eval `fbd4e4d`, frontend `23eb2c9`, infra `5d14b58`; dbt, gateway unchanged).
- **Contract against what is served** — re-harvested in this lane per testimony; no artifact (realign writes none, R1). Last recorded harvest (`runs/20261130T115256Z/attempt-1/harvest.log`): only the six declared-never-observed 422s.
- **Assertions** — local baseline 129/0 is testimony only. Remote 106/0, 0 from a change suite: every promoted step ran on dev (`run/smoke-remote.json`), including the three metrics answer-order steps.
- **The cloud** — `/dev-push --lock` 46463261795 `verified`, deploy set = this branch's gitlinks for all six, trigger `ae8f3b0`; `d32c05a` after it moves no gitlink. `/dev-eval` 46465324737 passed per STATUS.md; the bundle does not read `runs/dev-eval-*`. Dev up.
- **Pull requests** — product #12, #6, #11, #5 and control #53 merged (STATUS.md, lock SHAs on `main`); realign #56 open.
- **Gates** — check-docs 0 (one known warning), manifest valid, test-hooks all block.

## Findings

### F1 — the baseline runs on an unseeded stack, so realign tagged the user's own correction `remote`
- **Evidence:** `smoke/baseline.yaml` (#56) lines 1670–1672: "the three metrics answer-order steps are now [remote] — they need a published metrics release, which the baseline's cold local stack lacks (verify seeds one; `make smoke` does not)". Gateway health endpoint on the lane's stack: `{"projects":{}}`. `docs/adr/0021` promises "Every suite … may assume a served release locally" and rejects a criterion "that never runs locally". After `./scripts/seed-local.sh`, the baseline with those three steps untagged ran 132/0 locally (the lane: 129/0). Seed took 15–24 s. `frontend/tests/e2e/metrics.spec.ts` skips with no release, so the lane's local e2e 106/106 may include that skip.
- **Judgement:** clears the bar. The fix is a mechanism and costs seconds.
- **Disposition:** proposed — `make up` (so `make restart` too) runs `make seed`. `make seed` logs to the ignored `runs/seed/` instead of the repo root. `realign.md` § 5 and ADR 0021's consequences say so. Would have caught: `make restart && make smoke` would have run the three steps locally, and the `remote` tags would have had no reason. Drop those tags on #56 before merging.

### F2 — the "are these instructions current?" gate sends a human to switch and re-type; second occurrence
- **Evidence:** `realign.md:37` "stop and tell the user to `git switch main …` and run `/realign` again". This lane switched and re-invoked `/realign` itself and lost nothing. First occurrence: `retros/20261126T172916Z-realign-0009-governed-metrics-spoke.md` R1.
- **Judgement:** second occurrence. Safe, because re-invoking is what reloads the file (0007 realign F1).
- **Disposition:** proposed — the lane switches, pulls `--ff-only` and re-invokes `/realign` itself. "Do not switch and carry on" stays.

## Recorded, not proposed

- **R1 — `/realign` writes no run artifact; local 129/0 and the harvest are testimony again.** Sixth occurrence (0008 realign R3 onward). Still needs a shape decision. One file, not a line.
- **R2 — the promoted `a-metrics-question-runs-its-tools-before-the-answer` passes on any one of five attempts, now in the baseline.** Second occurrence (0010 ship-correct R2). Changing it changes a criterion, so it is the user's decision, not a harness diff.
- **R3 — the step that pins the user's objection (route and answer step names) stayed in the change suite.** The lane judged it an in-repo check. Defensible. Noted because the baseline now holds "answer last" only through the 5-attempt step.
- **R4 — the bundle reads no `runs/dev-eval-*`.** Second occurrence (0008 realign R5). The eval verdict here is STATUS.md's word.
- **R5 — the promotion splitter dropped section rationale comments.** The rationale moved into the promotion header. Cosmetic, first occurrence.

## Rejected

- **Two lanes in one session; the lane merging every PR.** The user's explicit instruction.
- **A skipped `dev-eval` run at the same timestamp as `/dev-push`.** The `issue_comment` trigger with an `if`. Noise, not a defect.
- **The six 422s, `[vendored-contracts]`, the stack left up, `.gitignore` `tmp/`.** Known and decided.

## Not verified

- Local 129/0, e2e 106/106 (and whether `metrics.spec.ts` skipped), and the harvest on the merged stack. The lane ran them and kept no artifact.
- `make up` end to end with the new seed. `make seed` ran green against the running stack. A full `make restart` was not run, to keep the lane's stack as it was.
