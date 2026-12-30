# rstack

`rstack` is a set of portable Agent Skills and engineering principles for building software with AI coding agents—**without** losing control of your architecture, drowning in subtle bugs, or getting stuck in endless review loops.

It works in any programming language and with any agent that reads Agent Skills (`.agents/skills/` or `.claude/skills/`).

---

## Why rstack exists

AI coding agents usually fail in three predictable ways:

1. **You lose ownership of the codebase.** You prompt a feature, the agent writes 1,500 lines, tests look green, and two weeks later nobody—including you—actually understands the data structures, failure modes, or security boundaries.
2. **Prose rules rot and get ignored.** You keep adding rules to `AGENTS.md` or skills (*"don't swallow errors, don't leak goroutines, don't import layer B from layer A"*). As context grows, models forget them anyway.
3. **Code review turns into theater.** Either an agent reviews its own work and rubber-stamps it, or a strict reviewer argues about hypothetical bugs and stylistic refactors for 5+ rounds without proving anything is actually broken.

`rstack` fixes those three failure modes with four core ideas:

- **Own the design before writing code.** You think through the problem first (`/own-it`), state what would make your design wrong, and have an adversarial reviewer attack the plan (`/second-opinion`) while changing it is still cheap.
- **Let code enforce mechanics; keep skills for judgment.** Compilers, types, import-boundary checks, linters, race detectors, and tests are 100% deterministic and cost zero tokens. Prose rules are probabilistic. Every time an agent repeats a mistake, you turn it into a hard check (`/correct`), not another paragraph in a prompt.
- **Settle arguments with reality, not opinions.**
  - Risky runtime, OS, or performance assumption before speccing? Write a 30-line throwaway probe designed to *break* it (`/empirical-research`).
  - Think the implementation has a bug, race, or security flaw? Prove it with a runnable failing command or test (`/live-repro-review`). No repro, no blocker.
  - Think a skill edit helps—or a rule is dead weight? Measure A vs. B blindly on real past tasks (`/eval-skills`).
- **Separate bug hunting from structural cleanup.** `/live-repro-review` catches behavioral bugs objectively; `/code-judo` runs once at the end of the feature (hard-capped at 2 rounds) strictly for real structural simplifications.

---

## How it works in practice

### Step 0: Set up a repo once (`/setup`)

When you install `rstack` into a repository—whether it's Go, TypeScript, Rust, Java, Python, or anything else—you run `/setup`:

1. The agent inspects your language, build tool, and existing checks.
2. Instead of pasting noisy generic lint presets, it **researches primary sources for your specific language** to pick only high-precision mechanical checks (real bug classes, import/layer boundaries, race/leak/sanitizer checks—skipping style theater and noisy rules with high false positives).
3. It proposes one minimal Day-1 config behind a **single `check` command** (the same command runs locally and in CI), installs [PRINCIPLES.md](./PRINCIPLES.md), applies the config after your approval, and runs `check` once to prove it passes.
4. It **never** modifies or prunes your installed skills—all repo-specific config lives in the repo itself.

### Building a real feature, end to end

Say you want to build a new subsystem or feature:

1. **Think it through (`/own-it`)**
   An agent interviews you one question at a time. You state your hypothesis in your own words and walk through four things: *why this approach, what an attacker could do, what data structure and why, and where it fails*—ending with **"what would make this wrong"** and how to verify it. Output: a short work note (`work/<id>.md`).
2. **Test risky bets against reality (`/empirical-research`, *only if needed*)**
   If your design rests on an unproven assumption (for example, *"this OS API won't drop events at 50k/sec"* or *"this parser stays under 20 MB RAM"*), stop before writing a spec. Build the smallest throwaway probe aimed at *disproving* it, measure the result, delete the probe, and record the facts in `work/<id>.md`. If it fails, you pivot in 20 minutes instead of throwing away a full build.
3. **Write a lean spec & attack it (`/create-spec` → `/second-opinion`)**
   `/create-spec` turns your verified work note into a tight `SPEC.md` checked against live code. Then `/second-opinion` hands that spec to a fresh adversarial reviewer with no stake in liking it. If the reviewer flags an unverified assumption or proposes a rival mechanism, settle it with `/empirical-research` instead of debating in prose.
4. **Slice into verifiable tasks (`/create-tasks`)**
   Turns the approved spec into `TASKS.md`: small, dependency-ordered slices that each carry real tests, tagging tasks that touch concurrency, untrusted input, security boundaries, OS hooks, or persistence as `Risk: high`.
5. **Build with mechanical gates & split reviews (`/implement`)**
   The agent works through `TASKS.md` one task at a time:
   - **Every task** follows `craft` + `tdd` and must pass the repo's deterministic `check` command (lint, boundaries, tests, race/leak checks).
   - **`Risk: high` tasks** and the **full feature build** go through `/live-repro-review`: a fresh reviewer tries to break the code and can only block with a runnable failing command/test. The builder reruns that command to confirm, fixes the bug, and turns the repro into a permanent regression test. Max **2 agent fix rounds**—if round 3 still fails, it stops and calls you.
   - **Once the whole feature is built**, `/code-judo` runs one bounded structural review (**max 2 rounds**) strictly for major simplifications, duplication, or boundary leaks—never lint nitpicks or behavioral guesses.
6. **Verify & lock in what you learned (`/own-it done` → `/correct`)**
   `/own-it done` runs the spec's verification oracle, quizzes you on what was built so you genuinely understand it, and writes `shipped/<id>.md`.
   - Any durable architectural tradeoff gets added to **`design-principles`**.
   - Any mistake an agent repeated twice gets fixed permanently with **`/correct`** (architecture → types → lint → test) so it can't happen again.

```text
/setup (once per repo, any language → single deterministic `check` command + PRINCIPLES.md)

/own-it ──► [risky bet?] /empirical-research ──► /create-spec ──► /second-opinion
                                                                         │
                                           [unverified bet/fork?] ◄──────┘
                                             /empirical-research
                                                     │
                                                     ▼
                                               /create-tasks
                                                     │
                                                     ▼
                                                /implement
                                   • every task:   `check` gate + tdd
                                   • high-risk:    /live-repro-review (≤2 rounds → human)
                                   • full feature: /live-repro-review + /code-judo (≤2 rounds)
                                                     │
                                                     ▼
                                               /own-it done
                                   • durable tradeoffs → design-principles
                                   • repeat mistakes   → /correct
                                   • skill pruning     → /eval-skills
```

### How this evolves from Day 1 to oversight

You start hands-on while building the core of your application. As features ship:
- Your real tradeoffs accumulate in `design-principles`.
- Your deterministic `check` gate hardens organically via `/correct` (and gains fuzzing, benchmarks, or formal verification as subsystems unlock them).
- Project-local verification skills (`/create-verification-skill`, `/create-formal-verification-skill`) prove end-to-end behavior and critical invariants automatically.
- `/eval-skills` lets you run blinded A/B tests against real past repo tasks to verify skill edits—and delete prose rules once gates or newer models make them unnecessary.

At that point you reserve `/own-it` for major architectural pillars and move into an oversight role on routine work.

---

## Install

Copy [PRINCIPLES.md](./PRINCIPLES.md) and the skill folders from [`skills/`](./skills/) into your project's Agent Skills directory (`.agents/skills/`). If you also use Claude Code in the same repository, symlink `.claude/skills` to it so there is one source of truth:

```bash
mkdir -p .agents/skills .claude
ln -s ../.agents/skills .claude/skills
```

Or ask your agent directly:

```text
Inspect the skills in https://github.com/rontho14/rstack, copy PRINCIPLES.md and the
skill directories (preserving companion files) into .agents/skills/, and run /setup.
```

---

## Skill catalog (23 skills)

### Setup & principles
| Skill | What it does |
|---|---|
| [`setup`](./skills/setup/SKILL.md) | Researches language-specific low-FP mechanical checks and wires one local+CI `check` command + `PRINCIPLES.md` (leaves installed skills untouched) |
| [`design-principles`](./skills/design-principles/SKILL.md) | Universal engineering defaults plus your repository's recorded tradeoffs and hard invariants |
| [`PRINCIPLES.md`](./PRINCIPLES.md) | Foundational epistemic and engineering standard (truth/evidence labels, counter-evidence first, foundations first, prove then improve) |

### Planning & research
| Skill | What it does |
|---|---|
| [`own-it`](./skills/own-it/SKILL.md) | Pre-spec thinking interview (`work/<id>.md`) and post-build verification quiz (`shipped/<id>.md`) |
| [`empirical-research`](./skills/empirical-research/SKILL.md) | Tests a risky runtime/OS/perf bet with primary sources and a throwaway falsifying prototype |
| [`research`](./skills/research/SKILL.md) | Background primary-source literature/docs research saved as cited Markdown |
| [`to-theory`](./skills/to-theory/SKILL.md) | Reframes an unsettled technical/org problem into its known theoretical class and compares source-backed options |
| [`create-spec`](./skills/create-spec/SKILL.md) | Synthesizes a lean, code-verified `SPEC.md` from a work note or conversation |
| [`second-opinion`](./skills/second-opinion/SKILL.md) | Fresh adversarial review of a plan or spec before coding |
| [`create-tasks`](./skills/create-tasks/SKILL.md) | Packs an approved spec into dependency-ordered, risk-tagged `TASKS.md` |
| [`grill-me`](./skills/grill-me/SKILL.md) | Stress-tests a plan or decision through focused rounds of independent questions |

### Build & review
| Skill | What it does |
|---|---|
| [`implement`](./skills/implement/SKILL.md) | Delivers `TASKS.md` sequentially through deterministic `check` gates, `live-repro-review`, and bounded `code-judo` |
| [`craft`](./skills/craft/SKILL.md) | Design judgment across logic, security, readability, and performance (deferring mechanics to the `check` gate) |
| [`tdd`](./skills/tdd/SKILL.md) | Behavior-focused executable checks before and after production changes |
| [`live-repro-review`](./skills/live-repro-review/SKILL.md) | Adversarial behavioral/security/concurrency/perf review that blocks only on runnable failing repros |
| [`code-judo`](./skills/code-judo/SKILL.md) | Bounded structural simplification and boundary-health review |
| [`test-audit`](./skills/test-audit/SKILL.md) | Audits and prunes low-value, duplicative, or implementation-coupled tests |

### Verification, hardening & skill evolution
| Skill | What it does |
|---|---|
| [`correct`](./skills/correct/SKILL.md) | Turns twice-repeated agent mistakes into architecture, types, lint, or test checks |
| [`create-verification-skill`](./skills/create-verification-skill/SKILL.md) | Generates a project-local skill that drives and proves real app behavior |
| [`maintain-verification-skill`](./skills/maintain-verification-skill/SKILL.md) | Keeps a project-local verification skill and feature map honest as code changes |
| [`create-formal-verification-skill`](./skills/create-formal-verification-skill/SKILL.md) | Formally verifies critical concurrency, state-machine, or parser invariants |
| [`maintain-formal-verification-skill`](./skills/maintain-formal-verification-skill/SKILL.md) | Re-syncs formal verification models and proofs after code changes |
| [`statechart`](./skills/statechart/SKILL.md) | Checks TLA+ models or Lean 4 proofs and renders plain-English Mermaid charts and bug paths |
| [`eval-skills`](./skills/eval-skills/SKILL.md) | Runs blinded A/B evaluations and ablation cuts on skill edits using real repo cases |

---

## Writing skill descriptions

The `description` field is routing context sent to the model on every call. Write it as a concise instruction for when to load the skill, not as a summary of what the skill contains.

- Start with `MUST use`, `Use when`, or `Use only when`.
- Use one to three sentences with concrete triggers.
- Keep procedures and implementation details in the skill body.
- Use positive triggers rather than overlap rules.
- Pair `Use only when` with `disable-model-invocation: true` when the host supports that metadata.

Example:

```yaml
description: MUST use whenever producing user-facing prose, including explanations, plans, documentation, reviews, and summaries.
```

## Attribution

Adapted third-party skills retain their individual source links and MIT licenses:
- [`cursor/plugins`](https://github.com/cursor/plugins/tree/main/pstack) (`pstack` & `cursor-team-kit`, MIT) — `tdd`, `code-judo`, `correct`, `create-/maintain-verification-skill`, `create-/maintain-formal-verification-skill`, `statechart`
- [`mattpocock/skills`](https://github.com/mattpocock/skills) (MIT) — `grill-me`, `research`
- [`openclaw/openclaw`](https://github.com/openclaw/openclaw/tree/main/.agents/skills/test-audit) (MIT) — `test-audit`
