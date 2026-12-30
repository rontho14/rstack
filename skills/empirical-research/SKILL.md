---
name: empirical-research
description: Use when testing a new idea, architectural fork, /own-it assumption, or /second-opinion finding against repository principles, primary sources, and a small falsifying prototype before writing specs or production code.
---

# Empirical Research

Test a risky technical bet against principles, primary sources, and reality before committing a specification or production code to it. This skill complements `research` (primary-source literature gathering): use `empirical-research` when reading documentation alone cannot settle how an OS, runtime, concurrency model, library, or hot path actually behaves.

## 1. Frame the bet

Before writing any code, state in 3–5 lines:

- **Hypothesis:** the exact claim or mechanism being tested.
- **Principle check:** check `PRINCIPLES.md`, `design-principles`, and recorded ADRs if present. If the idea already violates a hard invariant, stop and report that.
- **Falsification bar:** the concrete failure, ceiling, or measured threshold that would disprove the hypothesis. When invoked after `own-it`, take its *"what would make this wrong"* answer directly.

## 2. Check primary sources first

Verify the claim against primary sources—official docs, specs, papers, or first-party source code—never summaries or model memory. If a primary source already falsifies the claim or settles the question cleanly, stop here and cite it; do not build a redundant prototype.

## 3. Run a falsifying prototype

When primary sources leave an empirical gap (OS API quirks, throughput/drop rates, memory ceilings, concurrency schedules, library behavior):

1. Build the smallest possible throwaway probe in an isolated scratch directory (`/tmp/` or workspace scratch). Never modify production files or commit throwaway code.
2. Design the probe to **break** the hypothesis under realistic worst-case load, failure conditions, or hostile inputs—not to produce a happy-path demo.
3. Record the exact environment (OS, hardware, compiler/runtime/library versions), commands run, and raw outputs.
4. For performance or memory comparisons, collect repeated samples and use statistically sound comparison (such as interleaved ABBA runs and non-parametric significance testing like `benchstat` for Go, `hyperfine` for CLIs, or the language's equivalent) rather than single-shot timings.

## 4. Clean up and deliver the verdict

Delete the throwaway prototype once measurements are captured, unless the user asks to keep a minimal reproduction snippet.

Report concisely, separating `[KNOWN]` (observed, measured, or cited), `[BELIEVED]` (inference), and `[HYPOTHESIS]` (still untested):

- **Verdict:** **Confirmed**, **Falsified**, or **Conditional on `<exact constraint>`**.
- **Evidence:** primary-source citations plus exact probe commands, environment, and raw numbers.
- **What remains untested:** any gap between the probe environment and the real target (OS differences, synthetic load vs. production traffic, missing permissions).
- **Workflow handoff:** if working from an active `own-it` session, record the result under `non-repo facts discovered` in `<own-it-dir>/work/<id>.md`; if settling a `second-opinion` finding, tie the verdict directly to that finding before editing `SPEC.md`.
