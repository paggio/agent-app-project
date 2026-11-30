# 0010 — chatbot-eval slice

> **Added 2026-11-30 by /ship-correct.** Your vendored `contracts/openapi.yaml` is 1.8.0; the
> frozen contract is 1.9.0. The dispatch publishes the frozen `contracts/` into this repo —
> commit it. Nothing else is required.

## What to build

1. Commit the re-vendored `contracts/` (1.9.0). The additions are `Message.steps`,
   `AgentStep`, `StepEvent`, the stream endpoint, `GET /v1/capabilities`, `User.role`,
   `CreateThreadRequest.agents` and `Thread.agents` — all additive. The eval keeps reading
   `POST /v1/threads/{id}/messages` as before; it does not need to read `steps`.
2. Your `make contract` (or equivalent) must pass against the new copy; fix only what it
   names.
3. Note the contract version wherever your docs name it.

Do not add features. Do not change questions, metrics or thresholds.

## Contract entries this depends on

- `contracts/openapi.yaml` 1.9.0 — vendored copy only.

The contracts are FROZEN. If this slice appears to require a contract change, STOP and
report it rather than working around it.

## Verification

- [ ] `contracts/` byte-identical to the control repo's (the loop's preflight checks it).
- [ ] The repo's own gates pass.

## Smoke — what this slice is actually judged on

Job `eval-run-meets-its-thresholds` (exit 0) and step `the-eval-published-its-dataset`.
The assertions belong to the control repo: fix the cause, never the assertion.

## Notes

- `EVAL_IMAGE_TAG` is bumped to `local-0.2.1` in the control repo.
