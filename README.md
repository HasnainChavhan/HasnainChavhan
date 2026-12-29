# Mo Hasnen Chavhan

I build Python APIs, data pipelines and machine learning systems. My recent work includes planning bike transfers from live station data and tracing mismatches in card settlements.

[Portfolio](https://hasnainchavhan.github.io/) · [LinkedIn](https://www.linkedin.com/in/mo-hasnen-chavhan-406234246/) · [Email](mailto:chavhanhasnain30@gmail.com) · [LeetCode](https://leetcode.com/u/Hasnain29)

## Selected engineering work

### [StockRelay](https://github.com/HasnainChavhan/stockrelay) · Bike-share operations

How far would a team need to move bikes to rebalance a network? I built a FastAPI planning desk with real Oslo station reports and 138,416 historical trips. A model proposes a distance limit, then a minimum-cost flow solver checks it.

[Open StockRelay](https://stockrelay-oslo.onrender.com/) · [Inspect the allocation algorithm](https://github.com/HasnainChavhan/stockrelay/blob/main/relay/solver.py) · [Run the tests](https://github.com/HasnainChavhan/stockrelay/actions)

### [LedgerBridge](https://github.com/HasnainChavhan/ledgerbridge) · Payment reconciliation

A fictional processor payout is $52.88 higher than expected. Five exceptions explain the difference. Open **PAY-005** to see why the engine counts both settlement rows in the total but refuses to match either one automatically.

The API keeps currencies separate and records dispute updates in a transaction. The tests cover conflicting writes, incomplete audit histories and 200 randomized batches.

[Inspect the batch](https://ledgerbridge-byz1.onrender.com/) · [Reconciliation code](https://github.com/HasnainChavhan/ledgerbridge/blob/main/ledgerbridge/reconcile.py) · [Test results](https://github.com/HasnainChavhan/ledgerbridge/actions/runs/50587451262)

| Project | What to try | Implementation |
| --- | --- | --- |
| [AegisML](https://github.com/HasnainChavhan/aegisml) | [Run a churn prediction](https://aegisml-churn.onrender.com/) and compare it with held-out metrics on synthetic data. | XGBoost, MLflow, FastAPI |
| [PulseETL](https://github.com/HasnainChavhan/pulse-etl) | [Process an event batch](https://pulse-etl-workspace.onrender.com/) and inspect rejected and duplicate records. | Python, data validation, SQL |
| [Catalyst IDE](https://github.com/HasnainChavhan/catalyst-ide) | [Analyze a TypeScript file](https://catalyst-ide.onrender.com/), export the workspace and restore it locally. | React, Babel, Vite |
| [CodeLens BI](https://github.com/HasnainChavhan/codelens-bi) | [Filter sample orders](https://codelens-bi.onrender.com/) and compare revenue and customer segments. | SQL, pandas, Dash |

More live applications include [Kira Document Evidence](https://kira-document-evidence.onrender.com/), [Kira Speech Studio](https://kira-multilingual-tts.onrender.com/) and [LeadForge](https://hasnainchavhan.github.io/apps/leadforge/).

[All projects](https://hasnainchavhan.github.io/#projects) · [Deployment and testing notes](https://github.com/HasnainChavhan/HasnainChavhan.github.io/blob/main/docs/DEPLOYMENT_STATUS.md) · [Python algorithms](https://github.com/HasnainChavhan/algolab)

Free web services may take a moment to start. Use fictional examples in the public demos.

## Open-source contribution

### [Ditto · Bounty issue template](https://github.com/ditto-assistant/ditto-subnet/pull/3998)

I proposed a GitHub issue template to help contributors check the scope of a task and how a reviewer would verify it. The maintainers adapted the template in [PR #3998](https://github.com/ditto-assistant/ditto-subnet/pull/3998) and credited me as a co-author. The merged version makes the claim status explicit and separates acceptance criteria from payment terms.

[Original proposal](https://github.com/ditto-assistant/ditto-subnet/pull/2060) · [Maintainer feedback](https://github.com/ditto-assistant/ditto-subnet/pull/2060#issuecomment-8110070808) · [Merged commit](https://github.com/ditto-assistant/ditto-subnet/commit/fe24ca661a3cc991aff8520488048595b2838ab4) · [Read the template](https://github.com/ditto-assistant/ditto-subnet/blob/fe24ca661a3cc991aff8520488048595b2838ab4/.github/ISSUE_TEMPLATE/bounty.md)

## Background

B.Tech in Artificial Intelligence & Data Science · CSMSS, Chh. Shahu College of Engineering · 2026 cohort · India

I’m interested in backend, data and machine learning engineering roles. [Get in touch](mailto:chavhanhasnain30@gmail.com).
