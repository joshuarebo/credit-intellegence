# LOOP.md — How every work session runs

```
1. ORIENT   Read CLAUDE.md → STATE.md → the doc for the module you're touching.
2. PLAN     Write the next step in STATE.md ("Next"). If it changes scope, get approval.
3. BUILD    Smallest change that moves the plan forward. Config over code.
4. VERIFY   Run tests + the pipeline on the sample. Compare against the baseline.
5. EXPLAIN  Update the plain-English doc for what you changed (why, not just what).
6. RECORD   Update STATE.md (Done / Next / Decisions / Open questions). Commit.
```

## Model-experiment loop (inner loop)
```
hypothesis → change ONE thing (feature, model, param) → train on old loans
→ score new loans → compare: AUC, KS, Brier, expected profit at chosen cutoff
→ keep if it beats the champion on expected profit AND stays explainable → log to MLflow
```

## Definition of done for any model
- Beats logistic-regression baseline on expected profit (out-of-time test).
- Calibrated (predicted 10% default ≈ 10% actually default). Brier score reported.
- Reason codes available for every single decision.
- Fairness check: approval and default rates by gender and age band reported.
- Written up in `docs/MODEL_CARD.md`.

## Run log

### 2026-12-09 — contract refresh for Dec 2026–Mar 2027 (Claude)
- **Did:** Read RULES.md, CLAUDE.md, STATE.md, AGENTS.md, README, `docs/`, `scripts/build_demo_data.py`, `ui/` and skimmed `../docs/`.
  Added CURRENT STATE + start-of-session checklist to `CLAUDE.md`. Added position, what exists, blocked,
  access-request checklist, decisions, Dec–Mar plan and first quick win to `STATE.md`. Created `docs/FUTURE_WORK_2027.md`.
- **Gate result:** n/a (docs only; no code changed, nothing run). Facts checked against files (AUCs from `ui/demo_data.js`).
- **Not done:** no access requests sent; no Safaricom data touched; `VISION.md` not created (needs Marvin's answers);
  README status line not updated (outside this task's file list).
- **Next:** send the access checklist (Doris, Iguazio/MLRun, MLflow) via the manager; book Marvin to agree product, label,
  SMART goal and KES margin/loss; then reproduce Marvin's LR as the first quick win.

### 2026-12-14 — harness: CLAUDE.md as a map
- **Did:** CLAUDE.md now points to the knowledge-base harness (RULES.md map, skills, checks/harness_check.py). Docs only, no code change.
- **Gate:** every old CLAUDE.md line present in CLAUDE.md or docs/PROJECT_CONTEXT.md (checked).
- **Next:** run the harness check at session start; fix any FAIL.
