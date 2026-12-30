---
name: live-repro-review
description: Use when running an adversarial behavioral, security, concurrency, or performance review of uncommitted changes or changes since a base ref where every blocking finding must be proven by a runnable failing reproduction.
argument-hint: "[base ref]"
---

# Live Repro Review

Run an adversarial correctness review of the changes in scope. Hunt for real behavioral defects—logic bugs, invariant breaks, security bypasses, concurrency races, resource leaks, and measurable performance/memory regressions—and **prove every blocking finding with a runnable failure**.

Do not report speculative concerns as blockers. If you cannot trigger a failure or cite an uncontested contract contradiction, it does not block.

## Review boundary

- Run in the current repository. Without an argument, review the uncommitted diff (staged, unstaged, untracked). With a base ref, review every change from that ref through the working tree.
- Inspect the changed code, its callers, trust boundaries, concurrency edges, and tests.
- You may write temporary scratch tests or run commands in an isolated scratch location (or revert any temporary file immediately after running) to prove a bug. **Leave the working tree clean of your scratch files before returning.**
- Never edit production code.
- Focus on behavioral defects, not style or refactoring taste (`code-judo` owns structural maintainability).

## Hunting checklist

Look for failures that the existing tests missed:

1. **Boundary & malformed inputs:** empty, nil/null, zero, max/overflow, duplicate, out-of-order, partial, or untrusted payloads reaching real entry points.
2. **State & invariant breaks:** half-applied mutations, broken error/rollback paths, stale caches, retry/idempotency bugs, or illegal state transitions.
3. **Concurrency & resource leaks:** data races, deadlocks, goroutine/thread/handle leaks, cancelled contexts, or unclosed resources under failure.
4. **Security & trust boundaries:** injection, path traversal, auth/permission bypass, secret/PII leakage in logs or errors, weakened guards.
5. **Performance & memory regressions:** unbounded allocations, quadratic blowups on realistic input sizes, or blocking calls on hot paths.

## Proof bar

For each hypothesis:

1. Write the smallest runnable reproduction—a focused test, race/sanitizer command, fuzz seed, or CLI/HTTP invocation—against the real entry point.
2. Execute it and capture the exact command and failing output.
3. Verify the failure is caused by the change in scope (not an unrelated broken environment) and reaches the code through a valid caller/input.
4. Clean up any temporary scratch file you created, **or** include the self-contained minimal repro test/command verbatim in the report so the caller can rerun it verbatim and promote it into a permanent regression test.

If a hypothesis turns out to be impossible (guarded by a caller, prevented by types, or cannot be triggered), drop it. Do not pad the report with unverified "what-ifs."

## Output

The first line must be exactly one of:

```text
[PASS]
```

```text
[FAIL]
```

- For `[PASS]`: list in 2–5 bullets the attack surfaces and failure modes you tested and found clean.
- For `[FAIL]`: list each proven blocker under `## Proven findings`. Every finding must include:
  1. **Location:** file path and symbol/line.
  2. **Failure & impact:** one sentence stating what breaks and why it matters.
  3. **Repro command:** exact command (and minimal scratch test snippet, if needed) the caller can rerun verbatim.
  4. **Observed output:** the relevant failing excerpt proving the bug.

Optionally add `## Unverified notes` (explicitly non-blocking) **only** if a missing environment prerequisite prevented running a high-risk check, naming the exact blocker.
