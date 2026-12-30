---
name: design-principles
description: Use when making architectural tradeoffs, evaluating a new feature or dependency, resolving conflicting design choices, or updating the repository's durable technical invariants.
---

# Design Principles

Durable technical judgment for this repository: tradeoffs, defaults, and hard invariants that linters and compilers cannot decide. Mechanical rules belong in code, types, linters, and tests—never duplicate them here.

Keep this file short. Every rule here must resolve a real recurring decision.

## Universal engineering defaults

Apply these unless the repository's recorded decisions below override them:

1. **Mechanical enforcement over prose.** When a mistake happens twice, push enforcement as high as possible: package boundaries → types → low-false-positive lint/static analysis → automated tests → prose only as a last resort.
2. **Low false-positive bar for automated checks.** Static checks must justify themselves on correctness, frequency, and precision (target <10% effective false positives). Delete or tune noisy checks instead of training contributors to ignore warnings.
3. **Primary sources and live probes over speculation.** Check official docs, source code, or a minimal falsifying prototype before locking a design around an unverified runtime, OS, concurrency, or performance assumption.
4. **Live repros over hypothetical bug claims.** Behavioral, security, concurrency, and performance objections block work only when backed by a runnable failure or verified primary-source contradiction.
5. **Fail closed on verification.** Skipped checks, silent fallbacks, or unexecuted verification scripts are not passes.
6. **Measure before tuning.** Never add caches, pools, or hand-optimized complexity without repeated, statistically sound before/after measurements on a real workload.
7. **Subtract before adding.** Deleting a branch, layer, or dead abstraction beats wrapping it.

## Repository-specific tradeoffs and hard invariants

<!-- Populate and evolve this section from real decisions recorded in shipped `own-it` notes, ADRs, and specs. Delete placeholders once real invariants exist. -->

| Invariant / Tradeoff | Default choice | What we reject | Source |
|---|---|---|---|
| *Example: Layer isolation* | *Core logic stays free of OS/network imports* | *Direct platform calls inside core packages* | *ADR / shipped spec* |

## Updating this skill

- Add an entry only after a real decision settles a tradeoff that future agents will face again.
- Record **what wins**, **what is rejected**, and the **source** (ADR, `own-it` shipped record, or benchmark).
- Remove any entry once the repository enforces it mechanically in code, types, or CI.
