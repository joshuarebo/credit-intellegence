# STATE.md — current state of the project

_Last updated: 2026-12-09 by Claude (contract refresh; earlier sections from 2026-11-13/14 kept below)_

## Position (9 Dec 2026)
Prototype on public data is finished and was shown to Marvin (Nov). No work on Safaricom data has started.
**Blocked on platform access** (Doris, Iguazio/MLRun, MLflow). Once access works, the job is to build
credit models whose value is stated in KES. Work is part-time next to Zuri, USSD *100, Baze, Commissions,
EBU and ad-hoc ETL tickets, so every step below is sized to fit in a few hours.

## What exists (verified 9 Dec 2026 against the files)
| Item | What it is | Status |
|---|---|---|
| `scripts/build_demo_data.py` | 15 features from Home Credit (incl. repayment history from instalments); trains LR, tree, forest, XGBoost (monotonic), EBM, linear SVM, MLP; asserts exported LR/EBM/XGB match the libraries | Works on public data. Stratified 80/20 holdout, **not** out-of-time (dates are synthetic) |
| Holdout AUC (from `ui/demo_data.js`, built 2026-11-13) | LR 0.726 · tree 0.715 · forest 0.742 · **XGB 0.758** · **EBM 0.758** · SVM 0.727 · MLP 0.735 | Public data only; numbers must be re-earned on Safaricom data |
| `ui/index.html` + `ui/demo_data.js` | "Zuri Decision API" learning workbook: model lab, live scorer with reason codes, segments, DiD calculator | Demo only |
| `artifacts/*.joblib` | 7 trained prototype models | Git-ignored; prototype, not for production |
| `docs/` | Algorithms guide, dataset decision, architecture fit, meeting brief, stakeholder context | Current to 14 Nov |
| `../_data_raw/` | Home Credit `application_train` + two instalment parquet files | Public data, git-ignored |
| `../docs/` | Zuri BaaS/Betika/SportyBet workshop and OpenShift audit docs, dashboard data architecture, Zuri Enterprise RBAC/product docs | Context for platform and deployment (Doris :9030 on Iguazio, AD-1..AD-4) |
| Not built | `src/`, `configs/`, `tests/`, `service/`, Dockerfile, MLflow runs, model card, deploy gate, `VISION.md` | Planned below |

## Blocked
- **Doris** read access (the feature store). Route known: request via manager (Eneth Kubai), per 2026-11-14. Status: unknown, assume not granted.
- **Iguazio / MLRun** project + Jupyter workspace. Same route. Who approves on the platform side: **unknown**.
- **MLflow** tracking server + model registry. Unknown whether a shared MLflow exists on Iguazio or we use MLRun's own tracking. **Ask.**

## Access-request checklist
| # | Ask for | From (if known) | What it is for |
|---|---|---|---|
| 1 | Doris **read-only** account on the featurestore schemas that hold the credit/M-PESA features | Manager (Eneth Kubai) → Doris/data platform owner (**unknown**) | Profile data, build the training table |
| 2 | List of existing credit-relevant feature tables + their owner | Feature-engineering team | Avoid rebuilding features; request new ones through them |
| 3 | Where the **loan outcome (label)** lives: loan book with disbursal date, due date, repaid date | Marvin / credit product owner (**unknown**) | The default label (e.g. 30 days past due) |
| 4 | Iguazio project + Jupyter/MLRun workspace with enough CPU/RAM for ~millions of rows | Manager → Iguazio platform admin (**unknown**) | Run training next to the data (no customer data on the laptop) |
| 5 | MLflow tracking URI + registry permission (or confirmation that MLRun tracking is the standard) | Iguazio platform admin / MLOps (**unknown**) | Log every run, register champion + challenger |
| 6 | Git repo in the org's Git for this project | Manager | Code lives in org Git (RULES §11) |
| 7 | Data-use approval: purpose = credit risk modelling, consent basis, PII handling | Data owner / privacy (DPA 2019) (**unknown**) | Legal basis before any customer data is used |

## Decisions (9 Dec 2026)
- 2026-12-09: **Access first, nothing else built on Safaricom data until access works.** Reason: owner priority; avoids rework against guessed schemas.
- 2026-12-09: **Value is stated in KES**, not AUC alone: default rate at the same approval rate, approval rate at the same default rate, loss avoided. Reason: Marvin and partners decide on money.
- 2026-12-09: **Marvin's logistic regression stays the v1 champion**; our first job is to reproduce and check it, then challenge it. Reason: legal defensibility (see `docs/STAKEHOLDER_CONTEXT.md`).
- 2026-12-09: Leaner plan than the Nov build plan: no FastAPI service or Dockerfile until a model passes the gate on real data.

## Plan Dec 2026 – Mar 2027 (in priority order)
1. **Access** (Dec): send the checklist above; first proof = one bounded read-only Doris query from Iguazio and one test MLflow run.
2. **Confirm with Marvin** (Dec): credit product, label (30 or 60 DPD), observation and outcome windows, SMART goal,
   KES margin and loss per loan. Write it in `VISION.md`. Draft SMART goal: *"On out-of-time loans from the latest quarter,
   the model cuts default rate by ≥ X pp at the current approval rate, worth ≥ KES Y per month, registered in MLflow by 31 Mar 2027."*
3. **Profile the data** (Jan): row counts, default rate by month, missingness, label leakage candidates, PII columns. Read-only, bounded queries.
4. **Baseline** (Jan): reproduce Marvin's LR / WoE scorecard on the same data; sign checks and calibration.
5. **Challenger** (Feb): XGBoost or LightGBM (monotonic) + EBM, **out-of-time** split, leakage audit, SHAP reason codes.
6. **Gate + registry** (Feb–Mar): deploy gate in code (fails → no artefact); champion and challenger registered in MLflow with a model card.
7. **Money impact** (Mar): KES table at Marvin's cutoff; decide with Marvin whether to put the challenger into shadow mode.

## Recommended first quick win
**Reproduce and audit Marvin's logistic regression** as soon as Doris access works: same features, same label,
then report sign flips, calibration, and the KES effect of moving the cutoff. It needs no new model, uses a
model he trusts, and gives the first money number. If access is still blocked, the fallback quick win is a
one-page `VISION.md` with the label, SMART goal and KES assumptions agreed with Marvin.

## Goal
Prototype credit-decision service (PD + decision + reason codes) on public data, shown to Marvin
as the first piece of the Zuri Intelligence Layer (PI-1). Zuri MVP is due 25 Nov; payments start 1 Dec;
this runs in parallel and does not block it.

## Done
- [x] Read Zuri architecture (`DASHBOARD_DATA_ARCHITECTURE.md`, `BAAS_PHASE5_..._SPORTYBET.md`).
      Intelligence-layer slot = "Predictive Analytics PI-1..4, planned Q4 2026". See `docs/ARCHITECTURE_FIT.md`.
- [x] Repo rules: `CLAUDE.md`, `LOOP.md`, `AGENTS.md`.
- [x] Dataset shortlist + recommendation (Home Credit). See `docs/DATASET_DECISION.md`.
- [x] Downloaded Home Credit `application_train` (307,511 × 123, default 8.07%) locally (git-ignored).
- [x] Algorithm guide with formulas, symbols, analogies, verdicts: `docs/ALGORITHMS_EXPLAINED.md`.
- [x] Meeting script: `docs/MEETING_BRIEF.md`.
- [x] Interactive stakeholder page `ui/index.html` (+ generated `ui/demo_data.js`): architecture fit,
      algorithm explainer with formulas, model lab (7 models ranked by profit, adjustable loan economics,
      ROC, calibration, fairness), live applicant scorer (LR / EBM / XGBoost running in-browser with
      reason codes), K-means segments, difference-in-differences calculator for sponsorship lift.
- [x] `scripts/build_demo_data.py`: 15 features (incl. repayment history from 13M past instalments),
      trains LR, tree, forest, XGBoost (monotonic), EBM, linear SVM, MLP on 80% and tests on 20%;
      exports LR/EBM/XGB so the page scores live; asserts the exported scorers match the libraries.

## Waiting on Joshua (green light)
- [ ] **Approve dataset** (Home Credit) or pick an alternative.
- [ ] **Approve build plan** below.
- [ ] Share the Zuri HTML prototype → used to style the demo page.

## Proposed build plan (not started; Nov 2026 — superseded in priority by "Plan Dec 2026 – Mar 2027" above, kept as the module layout)
1. `src/data/`: download + validate + out-of-time split (or holdout if dates are synthetic).
2. `src/features/`: ~25 features mapped to Safaricom-equivalents (`configs/features.yaml`),
   plus aggregates from `installments_payments` (late-payment counts, paid-ratio).
3. `src/models/`: logistic scorecard (WoE), EBM, XGBoost (monotonic), LightGBM, random forest.
   Shared train/evaluate interface. Logged to local MLflow.
4. `src/evaluate/`: AUC, Gini, KS, PR-AUC, Brier, calibration plot, confusion matrix at the
   **profit-optimal cutoff**, expected-profit curve, fairness by gender/age band.
5. `src/explain/`: SHAP reason codes (XGB/LGBM), native EBM reasons, top-3 per decision.
6. `service/`: FastAPI `/score`, `/explain`, `/models`, `/health`; Dockerfile.
7. `ui/`: one-page comparison dashboard + "score an applicant" form.
8. `docs/MODEL_CARD.md` + "how features were chosen" in plain English.
9. Phase 2: K-means/GMM segmentation demo on aggregated synthetic ward data.

## Decisions log
- 2026-11-13: Linear regression excluded for PD (unbounded output). Logistic = baseline.
- 2026-11-13: Model selection metric = expected profit at cutoff p* = M/(M+L); AUC/KS for ranking.
- 2026-11-13: Local MLflow until MLRun/Iguazio access is approved.
- 2026-11-14: Marvin has already built a logistic-regression model (legal defensibility: every feature
  has a visible weight). Our stance: his LR is the v1 production model; EBM/XGBoost run as challengers
  on Doris data. Weekly sync proposed: Thursdays 15:00, starting once access is granted.
- 2026-11-14: Next step = request Doris + Iguazio access via manager (Eneth Kubai). Features come from
  the existing feature-engineering team; new features requested through them.
- 2026-11-14: Product name is the **Decision API** (Marvin; echoes Jev, jevai.net). Jev and LLMs assessed: not for the decision
  itself; possible later for features (sequence embeddings) and explanations. See `docs/STAKEHOLDER_CONTEXT.md`.
- 2026-11-14: Prototype LR shows a sign flip on LOAN_AMOUNT (negative weight) and AVG_DAYS_LATE, caused
  by correlated features. Check Marvin's model for the same before it goes to a regulator.

## Open questions
- (9 Dec) Who grants Doris, Iguazio and MLflow access on the platform side? Is a shared MLflow server available, or MLRun tracking only?
- (9 Dec) Which credit product first (e.g. a partner lender's loan, Fuliza-like, device financing)? Which data and label table?
- (9 Dec) Where is Marvin's LR model, its features and its validation results? Can we get a copy to reproduce?
- (9 Dec) Is the Thursday 15:00 weekly sync running?
- Target definition with business: 30 or 60 days past due?
- Real margin M and loss L per loan for the pilot partner.
- First pilot partner: Aventus (LendPlus) or M-KOPA?
- ~~Is `application_date` real?~~ **Answered 2026-11-13: synthetic.** Default rate is flat (7.9–8.4%)
  and quarter sizes are near-identical (~25.5K each) across 2018–2020. We use a stratified holdout and
  say so; true out-of-time testing waits for Safaricom data.
