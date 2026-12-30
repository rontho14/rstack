---
name: eval-skills
description: Use only when the user explicitly invokes /eval-skills to run a blinded A/B evaluation or ablation cut on a skill edit or to prune skills against real repository failure cases.
disable-model-invocation: true
argument-hint: "<skill-name> [edit | ablate]"
---

# Eval Skills

Treat skill edits like code changes: measure whether an edit or deletion actually improves outcomes instead of trusting intuition.

## Modes

- **Edit eval:** compare current skill (**A**) vs. proposed edited skill (**B**). Ship B only if it measurably beats A without regressing other cases. A tie drops the edit (zero lift).
- **Ablation cut:** compare current skill (**A**) vs. a shorter version with a section or whole skill removed (**B**). A tie **ships the deletion**—same quality with less context weight.

## Process

1. **Gather 3–6 real test cases.**
   - Pull real past tasks, diffs, or friction cases from this repository (e.g., `own-it` shipped records, past review failures, or `evals/cases.md` if present). Include the triggering failure case plus 2–4 normal cases to catch regressions.
   - If fewer than 3 real cases exist, stop and tell the user to wait until the repo has real failure/baseline cases rather than evaluating on synthetic toys.
2. **Freeze identical starting conditions.**
   - For each case, pin the exact base commit SHA, task prompt, and repository state.
3. **Run A and B in isolation.**
   - Spawn fresh, independent sessions/worktrees for **A** and **B** on each case using the same model and settings. Never let A and B share context.
4. **Grade objective metrics first.**
   - Record per case for A and B:
     - First-pass deterministic gate result (pass/fail);
     - Proven live-repro bugs caught or surviving;
     - Review rounds and escalation count;
     - Diff size / turns / token or time overhead.
5. **Grade subjective quality blind (when needed).**
   - For judgment-heavy outputs (plans, reviews, prose), shuffle A and B per case and label them anonymously (`Candidate 1` / `Candidate 2`) so neither the user nor an independent judge model knows which variant produced which output.
   - Score against a concise, pre-stated rubric before unblinding.
6. **Decide and report.**
   - Unblind results and present a compact per-case comparison table (objective metrics + blinded preference).
   - Apply the decision rule:
     - **Edit eval:** **Ship** only on clear net win; **Drop** on tie or regression.
     - **Ablation cut:** **Ship deletion** on win or tie; **Keep** only if A clearly outperforms B.
   - Do not apply the skill edit or deletion until the user confirms the report.
