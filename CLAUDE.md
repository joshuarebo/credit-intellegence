# CLAUDE.md — Rules for working in this repo

## Harness (read first)
- How I build: `C:/Users/HP/OneDrive/Desktop/knowledge-base/RULES.md` (the map). Open only the file the task needs: `thinking/`, `design/`, `build/`,
  `quality/`, `plans/`. Skills: `think`, `design-system`, `build-ui`, `quality-gate`, `handover`.
- **Start:** this file → `STATE.md` → last `LOOP.md` entry → `py C:/Users/HP/OneDrive/Desktop/knowledge-base/checks/harness_check.py .`
- **End:** update `STATE.md`, append to `LOOP.md` (did / gate / not done / next). One feature per session, with its check.
- Where this project's rules differ from the knowledge-base, this project wins.

## CURRENT STATE (9 Dec 2026) — READ FIRST
- **Phase:** prototype done on public data (Home Credit); production work is **blocked on platform access**.
- **Exists:** `scripts/build_demo_data.py` (7 models, 80/20 stratified holdout, best AUC ~0.758 XGBoost/EBM vs LR 0.726),
  `ui/index.html` "Zuri Decision API" workbook page, `artifacts/*.joblib` (git-ignored), docs in `docs/`.
- **Not built yet:** `src/`, `configs/`, `tests/`, `service/`, Dockerfile, MLflow runs, model card, deploy gate.
- **Priority 1:** get access to **Doris** (data), **Iguazio/MLRun** (compute, serving), **MLflow** (tracking, registry).
- **Priority 2:** with Marvin, fix the credit product, label and SMART goal; then baseline → challenger → registry → money impact.
- **Stakeholder:** Marvin Gessa (business owner). Plan for Dec 2026–Mar 2027: `STATE.md` and `docs/FUTURE_WORK_2027.md`.
- **Capacity:** part-time, alongside Zuri, USSD *100, Baze, Commissions, EBU and ad-hoc ETL. Keep each step small.

## Start of every session (checklist)
1. Read `C:\Users\HP\OneDrive\Desktop\knowledge-base\RULES.md` (detail on demand in `RULES_REFERENCE.md`). §5 ML rules apply.
2. Read `STATE.md` and the latest entry in the `LOOP.md` run log.
3. Re-read the relevant code before changing it. Do not trust docs or memory over the file.
4. Confirm platform access (Doris query, Iguazio login, MLflow UI) before any data work. No access → work on docs/plans only.

Read this file first, every session. Then read `STATE.md`, then `LOOP.md`.

## What this repo is
A **credit-decision intelligence microservice** for Zuri BAaaS / AIaaS (Safaricom).
It answers one question in real time: **"Should we lend to this person, how much, and why?"**
It is the first concrete piece of the *Predictive Analytics (PI-1..4)* slot in the Zuri
Intelligence Layer (see `docs/ARCHITECTURE_FIT.md`).

Target partners: digital lenders (Aventus/LendPlus, M-KOPA, Watu) and betting operators
that want to offer credit or target marketing (SportyBet, Betika, SportPesa, PepetaBet).

## Non-negotiable rules
1. **Plan before you build.** Anything non-trivial gets a short plan in `STATE.md`
   and the owner (Joshua) approves it before code is written.
2. **Update `STATE.md` at the end of every work session**: what changed, what is next,
   open decisions. If it isn't in `STATE.md`, it didn't happen.
3. **Simplest model that wins.** Every model must beat the logistic-regression baseline
   on the *business metric* (expected profit) to justify its complexity (Occam's razor).
4. **Every decision is explainable.** No model ships without per-decision reason codes
   (top features pushing the score up/down).
5. **Out-of-time validation.** Train on older loans, test on newer ones (`application_date`).
   Random splits lie in credit.
6. **Aggregate, never individual, for marketing.** Segmentation outputs are groups
   with a k ≥ 15 floor (same privacy floor as the BAaaS dashboards). Never expose a
   single subscriber's location.
7. **No raw data in git.** `data/` is git-ignored. Only code, configs, docs, small samples.
8. **Plain-English docs.** Every module gets a section in `docs/` written so a
   non-data-scientist (Marvin) can follow it.
9. **Config, not code.** Features, thresholds, model params live in `configs/*.yaml`
   (mirrors the Zuri "tenant YAML" pattern).

## Tech choices (approved defaults)
- Python 3.11+, pandas, scikit-learn, XGBoost, LightGBM, `interpret` (EBM), SHAP.
- Experiment tracking: local MLflow file store (`mlruns/`) until the Iguazio/MLRun approval lands;
  code is written so swapping to MLRun is a config change.
- Serving: FastAPI (`/score`, `/explain`, `/health`) — same pattern as the CI backend (:8040).
- Demo UI: single static HTML page calling the API (model comparison + live scoring).

## Style
- Small modules, typed functions, docstrings in plain English.
- Tests in `tests/` with pytest; a pipeline change needs a test.
- Commit messages: imperative, one line summary, body explains *why*.
