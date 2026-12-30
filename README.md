# rstack

A portable collection of Agent Skills, engineering principles, and a language-agnostic verification workflow.

`rstack` is built around two ideas:
1. **Own the fundamentals first** — use `/own-it` to think through hypotheses, tradeoffs, attacker models, data structures, and failure modes before letting agents write code, then gradually shift to oversight as the codebase and its gates mature.
2. **Enforce mechanics in code, not prose** — `/setup` researches primary-source, low-false-positive linting, architecture-boundary, and runtime/concurrency checks for *your repository's language*, wires them behind one deterministic `check` command, and `/correct` turns repeated agent mistakes into permanent mechanical checks.

## The workflow

### 1. Bootstrap a repository (once per repo, any language)

Install the skills you want plus [PRINCIPLES.md](./PRINCIPLES.md), then run **`/setup`**:
- Inspects the repository's language(s), build tools, and CI.
- Researches primary-source, high-precision mechanical checks for that language (correctness, frequency, <10% effective false positives—no vanity style theater):
  1. **Architecture & boundaries** (compiler visibility, import-boundary rules)
  2. **High-precision static analysis** (real bug classes and reachable vulnerabilities)
  3. **Runtime & test rigor** (race/sanitizer checks, leak detection, plus subsystem-triggered fuzzing, statistically sound benchmarking, and diff-scoped mutation testing)
- Proposes one minimal Day-1 config behind a **single `check` command** (local + CI), gets one approval, applies it, and runs it once to prove it passes.
- Leaves installed skill files untouched.

### 2. Deliver features (`own-it` spine)

```text
/own-it <feature>
   │  Think through hypothesis, tradeoffs, attacker model, data structure,
   │  failure modes, and "what would make this wrong" → work/<id>.md
   │
   ├─ Unverified OS/runtime/perf bet? ──► /empirical-research
   │                                      (primary sources + throwaway falsifying
   │                                       prototype → record in work/<id>.md;
   │                                       pivot before speccing if falsified)
   ▼
/create-spec <id>
   │  Synthesize lean SPEC.md verified against live code
   ▼
/second-opinion
   │  Fresh adversarial review of the plan before coding
   ├─ Unverified assumption or mechanism fork? ─► /empirical-research
   │                                              (settle with real numbers)
   ▼
/create-tasks <spec-dir>/<id>
   │  Pack verifiable slices into TASKS.md and tag high-risk tasks
   ▼
/implement <spec-dir>/<id>/TASKS.md
   │  • Every task:      deterministic gate (`check`) + tdd + verification
   │  • High-risk tasks: /live-repro-review (blocks only on runnable failing repros;
   │                     max 2 agent fix rounds → human on round 3)
   │  • Full spec build: /live-repro-review + bounded /code-judo (max 2 total rounds)
   ▼
/own-it done with spec <id>
   │  Run verification oracle, quiz yourself, write shipped/<id>.md
   │  • Promote durable tradeoffs → design-principles
   │  • Repeated agent mistake?   → /correct (architecture → types → lint → test)
   │  • Friction cases collected? → /eval-skills (blinded A/B evals & ablation cuts)
```

### 3. Mature into oversight

Once your core subsystems have shipped through `/own-it`:
- `shipped/<id>.md` tradeoffs populate **`design-principles`**.
- Repeated mistakes harden the repo's deterministic gate via **`/correct`**.
- Project-local **`/create-verification-skill`** and **`/create-formal-verification-skill`** checks guard critical paths and invariants.
- **`/eval-skills`** lets you empirically A/B test skill changes or prune prose rules once gates and newer models make them redundant.

---

## Install

Copy [PRINCIPLES.md](./PRINCIPLES.md) and the skill directories you want from [`skills/`](./skills/) into your project's Agent Skills folder (for example, `.agents/skills/`). If you also use Claude Code in the same repository, point `.claude/skills` to it with a relative symlink so there is one source of truth:

```bash
mkdir -p .agents/skills .claude
ln -s ../.agents/skills .claude/skills
```

Or ask your agent directly:

```text
Inspect the skills in https://github.com/rontho14/rstack, copy PRINCIPLES.md and the
selected skill directories (preserving companion files) into .agents/skills/, and run /setup.
```

---

## Skill catalog

### Setup & principles
| Skill | Purpose |
|---|---|
| [`setup`](./skills/setup/SKILL.md) | Research language-specific low-FP mechanical gates and bootstrap one local+CI `check` command + `PRINCIPLES.md` (without mutating installed skills) |
| [`design-principles`](./skills/design-principles/SKILL.md) | Durable engineering defaults and repository-specific tradeoffs/hard invariants |
| [`PRINCIPLES.md`](./PRINCIPLES.md) | Foundational epistemic and engineering standard (truth/evidence labels, counter-evidence first, foundations first, prove then improve) |

### Planning & research
| Skill | Purpose |
|---|---|
| [`own-it`](./skills/own-it/SKILL.md) | Feature thinking interview before speccing and verification quiz after shipping |
| [`empirical-research`](./skills/empirical-research/SKILL.md) | Test a risky runtime/OS/perf bet against principles, primary sources, and a throwaway falsifying prototype |
| [`research`](./skills/research/SKILL.md) | Background primary-source research saved as cited Markdown |
| [`to-theory`](./skills/to-theory/SKILL.md) | Reframe an unsettled technical or org problem into its known theoretical class and compare source-backed options |
| [`create-spec`](./skills/create-spec/SKILL.md) | Synthesize a lean, code-verified `SPEC.md` from a work note or conversation |
| [`second-opinion`](./skills/second-opinion/SKILL.md) | Fresh adversarial review of a plan or spec before implementation |
| [`create-tasks`](./skills/create-tasks/SKILL.md) | Turn an approved spec into dependency-ordered, risk-tagged `TASKS.md` |
| [`grill-me`](./skills/grill-me/SKILL.md) | Stress-test a plan or decision through focused rounds of independent questions |
| [`ask-me`](./skills/ask-me/SKILL.md) | Structured clarification interview for ambiguous requests |
| [`lazy-plan`](./skills/lazy-plan/SKILL.md) | Lightweight planning for small, well-understood tasks |
| [`council`](./skills/council/SKILL.md) | Gather multiple independent perspectives on a hard decision |

### Implementation & review
| Skill | Purpose |
|---|---|
| [`implement`](./skills/implement/SKILL.md) | Deliver tasks sequentially through deterministic gates, `live-repro-review`, and bounded `code-judo` |
| [`craft`](./skills/craft/SKILL.md) | Engineering discipline across logic, security, readability, and performance |
| [`tdd`](./skills/tdd/SKILL.md) | Behavior-focused executable checks before and after production changes |
| [`live-repro-review`](./skills/live-repro-review/SKILL.md) | Adversarial bug/security/concurrency/perf review that blocks only on runnable failing repros |
| [`code-judo`](./skills/code-judo/SKILL.md) | Strict structural simplification and maintainability review |
| [`test-audit`](./skills/test-audit/SKILL.md) | Audit and prune low-value, duplicative, or implementation-coupled tests |
| [`debug`](./skills/debug/SKILL.md) | Systematic root-cause debugging workflow |
| [`create-pr`](./skills/create-pr/SKILL.md) | Prepare and open clean pull requests |

### Verification, hardening & skill evolution
| Skill | Purpose |
|---|---|
| [`correct`](./skills/correct/SKILL.md) | Turn mistakes agents keep repeating into architecture, types, lint, or test checks (adapted from `pstack`) |
| [`create-verification-skill`](./skills/create-verification-skill/SKILL.md) | Generate a project-local skill that drives and proves real app behavior (adapted from `pstack`) |
| [`maintain-verification-skill`](./skills/maintain-verification-skill/SKILL.md) | Keep a project-local verification skill and feature map honest as code changes (adapted from `pstack`) |
| [`create-formal-verification-skill`](./skills/create-formal-verification-skill/SKILL.md) | Formally verify critical concurrency, state-machine, or parser invariants (adapted from `pstack`) |
| [`maintain-formal-verification-skill`](./skills/maintain-formal-verification-skill/SKILL.md) | Re-sync formal verification models and proofs after code changes (adapted from `pstack`) |
| [`statechart`](./skills/statechart/SKILL.md) | Check TLA+ models or Lean 4 proofs and render plain-English Mermaid charts and bug paths (adapted from `pstack`) |
| [`eval-skills`](./skills/eval-skills/SKILL.md) | Run blinded A/B evaluations and ablation cuts on skill edits using real repo cases |

### Knowledge, search & maintenance
| Skill | Purpose |
|---|---|
| [`okf-setup`](./skills/okf-setup/SKILL.md) | Establish or migrate a repository's OKF v0.2 documentation bundle |
| [`map-codebase`](./skills/map-codebase/SKILL.md) | Map repository sections in parallel for OKF synthesis |
| [`better-grep`](./skills/better-grep/SKILL.md) | Token-efficient repository search protocol |
| [`docs-sync`](./skills/docs-sync/SKILL.md) | Keep OKF documentation consistent after changes |
| [`create-adr`](./skills/create-adr/SKILL.md) | Record or supersede consequential architecture decisions |
| [`add-design-reference`](./skills/add-design-reference/SKILL.md) | Adopt actionable design references with scoped routers |
| [`unslop`](./skills/unslop/SKILL.md) | Tighten and clarify user-facing technical prose |
| [`fix-maven-vulnerabilities`](./skills/fix-maven-vulnerabilities/SKILL.md) | Remediate Maven dependency vulnerabilities cleanly |
| [`fix-node-vulnerabilities`](./skills/fix-node-vulnerabilities/SKILL.md) | Remediate Node package vulnerabilities cleanly |
| [`get-card (business-map)`](./skills/get-card%20%28business-map%29/SKILL.md) | Retrieve work-item context from Businessmap |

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
