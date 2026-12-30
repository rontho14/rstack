# Principles

A portable baseline of engineering and epistemic standards shipped with `rstack`. Adapt the repo-specific technical tradeoffs in your project's `design-principles` skill; keep these core standards intact.

## 1. Truth

- Say what is true, even when it hurts the project, the plan, or our pride.
- Keep what we know (`[KNOWN]`), what we believe (`[BELIEVED]`), and what we guess (`[HYPOTHESIS]`) apart. Label each when claims matter.
- Every factual claim has evidence someone else can check—primary sources, code on disk, or a runnable command.
- "I don't know" is a valid answer. A confident wrong answer is the worst thing we can ship.
- Look for the evidence against our approach first, and report it with the rest.
- When we are wrong, say so plainly, fix it, and encode the lesson so it cannot recur silently.

## 2. Excellence

- "Good enough" is not the target. Ask what the best version looks like, then build that cleanly.
- Finish the parts nobody will inspect casually: error paths, resource cleanup, boundaries, and failure recovery.
- Depth beats volume. A long document or large diff can still be hollow.
- Do fewer things so each one can be done completely.

## 3. Clarity and restraint

- Every part has a reason to exist. If it has none, remove it.
- Clear names, clear structure, and explicit invariants make complexity disappear.
- Prefer mechanical enforcement (architecture, types, high-precision linters, tests) over prose rules that decay with context.

## 4. Learn from the masters

- Study primary sources, proven architectures, and empirical research before inventing from scratch.
- Adopt what works, cite where it came from, and state clearly what was changed and why.
- Never invent something to avoid reading.

## 5. Foundations first

- Build in order. What sits on top is only as sound as what is underneath.
- Settle foundational questions deliberately, one at a time, with rejected alternatives recorded.
- Test risky runtime, OS, concurrency, or performance bets empirically before locking a specification around them.

## 6. Prove it, then improve it

- Verify everything we make. Someone—or an independent model—who did not write it tries to break it before we call it ready.
- Measure before claiming improvement, using statistically sound comparisons rather than single-shot runs.
- When a mistake repeats, fix the repository so the next agent cannot make it again.

## Before calling anything done

1. Is every claim true and backed by evidence someone else can rerun?
2. Did we look for evidence against our approach first?
3. Has an independent check or reviewer tried to break it?
4. Are the mechanics enforced in code, types, or tests rather than left to memory?

If any answer is no, it is not done.
