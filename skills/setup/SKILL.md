---
name: setup
description: Use only when the user explicitly invokes /setup to bootstrap a repository's language-specific deterministic quality gate, principles baseline, and workflow commands for rstack.
disable-model-invocation: true
---

# Setup

Configure the host repository's deterministic quality gate and workflow baseline for any programming language. **Do not modify or prune installed skill files**—skills stay clean and portable; repository-specific configuration belongs in the repository itself.

## Process

1. **Inspect the repository.**
   - Identify the language(s), build system, test runner, existing linters, CI workflows, `AGENTS.md`, and `PRINCIPLES.md`.
   - If the repository has no code or build manifest yet, note that and prepare a Day-1 gate spec rather than installing empty tooling prematurely.

2. **Research effective mechanical gates for this language.**
   - Use `research` against **primary sources** (official compiler/toolchain docs, empirical bug studies, official linter design criteria) for the repository's specific language(s)—never copy generic noisy presets from memory.
   - Filter every candidate check against three strict criteria: **correctness** (real bug classes, not style), **frequency** (worth running on every task), and **precision** (<10% effective false positives). Reject vanity/style linters and noisy default rules.
   - Cover three layers:
     1. **Architecture & boundaries:** compiler/module visibility and import-boundary rules (for example, `internal/` + `depguard` in Go, ArchUnit/module rules in Java, dependency boundary rules in TypeScript, workspace crates in Rust, import-linter in Python).
     2. **High-precision static analysis:** real bug-class checks (unhandled errors, nullability/exhaustiveness, resource leaks, reachable vulnerability checks).
     3. **Runtime, concurrency, and test rigor:** race/sanitizer checks, leak detection, deterministic concurrency testing, fuzzing for parsers/untrusted inputs, statistically sound benchmarking (`benchstat`, `hyperfine`, Criterion, JMH, or equivalent), and diff-scoped mutation testing.

3. **Propose one lean Day-1 setup and get approval.**
   - Present one concise proposal covering:
     - **Single deterministic gate command** (for example, `just check`, `make check`, or the repository's native runner) that runs identically locally and in CI—starting minimal on a clean baseline (Layers 1–2 + core tests/race/leak checks).
     - **Subsystem-triggered upgrades** (fuzzing on the first parser, benchmarks on the first hot path, diff-scoped mutation testing on core branching, `/create-verification-skill` and `/create-formal-verification-skill` once runnable surfaces or critical invariants exist) so nothing is over-built on Day 1.
     - **Principles & `AGENTS.md` wiring:** install `PRINCIPLES.md` if absent, record the single `check` command and coverage measurement method (or approved alternative for `tdd`) in `AGENTS.md`, and note where repo-specific tradeoffs live (`design-principles`).
   - Ask a clarifying question **only** if something genuinely blocks (such as conflicting build tools or a missing toolchain). Do not run a multi-round interview.

4. **Apply and prove.**
   - After one approval, write the gate configuration, single `check` entrypoint, CI wiring (if the repository uses CI), `PRINCIPLES.md` (if absent), and `AGENTS.md` gate reference.
   - **Run the `check` command once** to prove it passes cleanly against the current codebase. Fix configuration errors before finishing; never weaken a check to silence a real failure.
   - Leave all installed skill files untouched.

5. **Wrap up.**
   - Report the exact `check` command, configured tools (with primary-source rationale), deferred subsystem triggers, and verification output.
   - Ask whether the user wants to delete this one-time `setup` skill.

## Reruns

Inspect the current gate configuration and `AGENTS.md` as authoritative. Propose and apply only targeted updates for new languages, new subsystems reaching a trigger, or stale commands. Never add speculative rules—new checks for recurring mistakes belong to `/correct`.
