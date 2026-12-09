# Future work: Dec 2026 – Mar 2027

_Written 2026-12-09. Owner: Joshua. Business stakeholder: Marvin Gessa. Live status is in `STATE.md`._

Work is part-time, next to Zuri, USSD *100, Baze, Commissions, EBU and ad-hoc ETL. So the plan is small steps,
each with a clear "done".

## The sequence

| When | Goal | Done when |
|---|---|---|
| **Month 1 (Dec)** | Platform access + agree the problem | One bounded read-only Doris query runs from Iguazio; one test run shows in MLflow; credit product, label (30/60 DPD), SMART goal and KES margin/loss agreed with Marvin and written in `VISION.md` |
| **Month 2 (Jan)** | Data + baseline | Data profile written (rows, default rate by month, missingness, PII columns, leakage suspects); Marvin's logistic regression reproduced, sign-checked and calibrated on an **out-of-time** test month |
| **Month 3 (Feb–Mar)** | Challenger, gate, registry, money | XGBoost/LightGBM (monotonic) and EBM trained on older loans, tested on newer ones; leakage audit passed; deploy gate in code; champion + challenger registered in MLflow with a model card; KES impact table shown to Marvin |

If access slips, months move right. Nothing on Safaricom data starts before access and data-use approval.

## How value is quantified (in KES)
All numbers come from code on the out-of-time test set, never from a model's text.

- **Default rate at the same approval rate:** approve the same share of applicants; how many fewer default?
- **Approval rate at the same default rate:** keep risk flat; how many more good customers get a loan?
- **Loss avoided per month** = defaults avoided × average loss per default (L).
- **Margin gained per month** = extra good loans approved × average margin per loan (M).
- **Cutoff from money:** approve if PD < M / (M + L). Example from the Nov prototype: M ≈ KES 500, L ≈ KES 4,000 gives a cutoff near 11%.
- Report each figure next to the champion (Marvin's LR) so the difference is the value of the change.

M, L, volumes and the current approval rate must come from Marvin or the product owner. Until then they are placeholders.

## Production on the platform
Only after a model passes the gate on real data.

1. **Batch first:** a scheduled MLRun job on Iguazio scores eligible customers daily and writes scores + top-3 reasons
   to our own Doris table (idempotent MERGE). Lowest risk, no latency target.
2. **Real time later, if a partner needs it:** the Decision API (`POST /v1/decision`, `/health`) served either as an
   **MLRun serving function** on Iguazio or a FastAPI container on **OpenShift**, next to Doris (see `ARCHITECTURE_FIT.md`, AD-1/AD-3).
   Features are pre-computed in Doris; target under 100 ms end to end.
3. **Shadow mode** before any customer decision: the challenger scores next to the champion, decisions still come from the champion.
4. **Every release:** model from the MLflow registry by version, previous version kept for rollback, drift checks (PSI) monthly,
   kill switch, named approver who is not the author. Credit decides about a person, so this is **high risk tier** (RULES §8).

## Open questions for Marvin
- Which credit product and partner first?
- Which table holds loan outcomes, and which label: 30 or 60 days past due?
- Real M and L per loan, monthly volume, current approval rate.
- Can we get his LR model, its features and its validation results?
- Who approves the data use and the release?
