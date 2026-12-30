---
name: implement
description: Use only when the user invokes /implement to deliver a task, a feature, or a TASKS.md through deterministic gates, live-repro review, and bounded code-judo review.
disable-model-invocation: true
argument-hint: "[task description or path to TASKS.md]"
---

# Implement

Implement the requested work yourself, one task at a time. Every task must clear the repository's deterministic quality gate; high-risk tasks and the full feature build undergo adversarial `live-repro-review`, and the completed feature undergoes one bounded `code-judo` structural review before finishing.

## Start

1. When the working tree has staged, unstaged, or untracked changes, stop and ask the user to commit or stash them. Never stash, reset, or discard them yourself.
2. Record `HEAD` as the feature base.
3. Read the work: an existing `TASKS.md`, or the task described in conversation. Without `TASKS.md`, treat the request as one task and do not create a ledger.
4. Read `PRINCIPLES.md` and `design-principles` (when present), plus `code-judo` and the authoring gate in `test-audit` before writing code. Write code and tests that clear the deterministic gate and reviews on the first pass.

## Write the code

- Follow `craft` and `tdd`.
- Never reference the specification, task numbers, or planning text in code, tests, identifiers, file names, or commit messages. Describe the behavior itself.

## Per task

Take tasks in dependency order, one at a time. Never implement tasks in parallel.

1. Implement the task, including any debt carried into it.
2. Produce the `tdd` completion evidence: failing-before, passing-after, relevant adjacent validation, and the coverage bar or the alternative recorded by `setup`.
3. Run the deterministic pre-review gate from `TASKS.md` (or without `TASKS.md`, the repository's single `check` / lint / test / build command). Fix every failure before continuing.
4. Prove the task's `Success Criteria` with the repository's verification skill, or its formal verification skill when the task touches the code that skill covers.
5. When the task is marked `Risk: high` (or, without `TASKS.md`, touches concurrency/state machines, untrusted input parsing, security boundaries, OS hooks, hot-path budgets, or persistence/recovery), run the [Live repro review loop](#live-repro-review-loop) with `Run /live-repro-review.`.
6. When the task passes, set its `Status` to `COMPLETED` and its `Review Rejections` to the number of `[FAIL]` rounds in `TASKS.md`.
7. Commit the task's code and ledger update together, using `commit` when it is installed.

## Live repro review loop

Behavioral, security, concurrency, and performance gate. Blocks **only** on proven runnable failures.

1. Spawn a fresh subagent whose entire prompt is the review prompt (`Run /live-repro-review.` or `Run /live-repro-review <feature base>.`). Never resume an earlier reviewer. Add nothing: no specification, task, diff summary, explanation, expectation, or earlier findings.
2. If the reviewer returns `[PASS]`, exit the loop.
3. If the reviewer returns `[FAIL]`, independently **rerun every repro command** under `## Proven findings`:
   - If a command does not reproduce a failure on the current code, record the exact rerun output and treat it as non-blocking.
   - For every confirmed failure, fix the root cause, promote the repro into a permanent regression test, and rerun the deterministic gate.
4. Start a fresh review round after fixing confirmed failures.
5. **Hard cap: 2 agent-only fix rounds.** If round 3 still produces a confirmed failing repro, set the task's `Status` to `BLOCKED`, stop the run, and escalate to the user with the failing repro and output. Do not skip to later tasks.

## Bounded structural review loop (`code-judo`)

Maintainability and simplification gate run once at the full feature boundary.

1. Spawn a fresh subagent whose entire prompt is `Run /code-judo <feature base>.`. Never resume an earlier reviewer. Add nothing else.
2. Take the review as returned. Do not argue with the reviewer or ask it to reconsider.
3. Triage every finding:
   - Accept concrete structural simplifications and boundary fixes by default.
   - Reject a finding when it contradicts a recorded decision (specification, ADR, `design-principles`, explicit user decision, or established repository pattern) with a one-line reason naming that decision.
   - Reject a finding when applying it would break a `craft` parameter (logic, security, readability, performance), naming the concrete input and path.
   - Ignore `Debt` unless it is worth fixing now; otherwise report it at finish.
4. Pass when the review is `[APPROVE]` or contains only findings rejected with a recorded reason.
5. Fix accepted findings, rerun the full deterministic gate, and run at most one follow-up round.
6. **Hard cap: 2 total rounds.** If round 2 still returns unrejected blockers, stop and escalate to the user with the remaining findings instead of looping further.

## Finish

1. After the last task, run the repository's full deterministic gate (build, lint, full test/race/leak suite). Fix failures inside the feature.
2. Run the [Live repro review loop](#live-repro-review-loop) with `Run /live-repro-review <feature base>.` across the full feature diff. Commit confirmed bug fixes and regression tests separately from task commits.
3. Run the [Bounded structural review loop](#bounded-structural-review-loop-code-judo) with `Run /code-judo <feature base>.`. Commit structural fixes separately after rerunning the full deterministic gate.
4. Report completed and blocked tasks, commits created, confirmed live-repro bugs caught and turned into tests, rejected structural findings with reasons, remaining debt, and final verification results.
