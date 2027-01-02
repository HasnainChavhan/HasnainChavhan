# Mo Hasnen Chavhan

I build Python APIs, data pipelines and machine learning systems. My recent work includes planning bike transfers from live station data and tracing mismatches in card settlements.

[Portfolio](https://hasnainchavhan.github.io/) · [LinkedIn](https://www.linkedin.com/in/mo-hasnen-chavhan-406234246/) · [Email](mailto:chavhanhasnain30@gmail.com) · [LeetCode](https://leetcode.com/u/Hasnain29)

## [Open MHC Tools](https://hasnainchavhan.github.io/tools/)

Search 19 apps without signing up. Save favorites and reports in your browser, or install the directory on a supported device.

[Find parking in Singapore](https://hasnainchavhan.github.io/tools/parksmart-pro/) · [Explore public GitHub repositories](https://hasnainchavhan.github.io/tools/codeatlas/) · [Search your documents](https://hasnainchavhan.github.io/tools/nexusrag/)

The parking finder shows when HDB last reported each location. CodeAtlas reads public GitHub trees or inventories local files offline. Document search ranks passages on your device and preserves line numbers in the export.

## Selected engineering work

### [StockRelay](https://github.com/HasnainChavhan/stockrelay) · Bike-share operations

How far would a team need to move bikes to rebalance a network? I built a FastAPI planning desk with real Oslo station reports and 138,416 historical trips. A model proposes a distance limit, then a minimum-cost flow solver checks it.

[Check station capacity](https://hasnainchavhan.github.io/tools/stockrelay/) · [Plan transfers](https://stockrelay-oslo.onrender.com/) · [Inspect the allocation algorithm](https://github.com/HasnainChavhan/stockrelay/blob/main/relay/solver.py) · [Run the tests](https://github.com/HasnainChavhan/stockrelay/actions)

### [LedgerBridge](https://github.com/HasnainChavhan/ledgerbridge) · Payment reconciliation

[Compare your ledger and payout CSVs](https://hasnainchavhan.github.io/tools/ledgerbridge/) in the browser. Duplicate references go to manual review even when their totals agree. Files stay on your device.

In the separate API sandbox, a fictional processor payout is $52.88 higher than expected. Five exceptions explain the difference. Open **PAY-005** to see why the engine counts both settlement rows in the total but refuses to match either one automatically.

The API keeps currencies separate and records dispute updates in a transaction. The tests cover conflicting writes, incomplete audit histories and 200 randomized batches.

[Inspect the batch](https://ledgerbridge-byz1.onrender.com/) · [Reconciliation code](https://github.com/HasnainChavhan/ledgerbridge/blob/main/ledgerbridge/reconcile.py) · [Test results](https://github.com/HasnainChavhan/ledgerbridge/actions/runs/50587451262)

| Project | What to try | Implementation |
| --- | --- | --- |
| [AegisML](https://github.com/HasnainChavhan/aegisml) | [Compare alert thresholds](https://hasnainchavhan.github.io/tools/aegisml/) on real UCI churn data or your own predictions. | Random forest benchmark · [Separate XGBoost API](https://aegisml-churn.onrender.com/) |
| [PulseETL](https://github.com/HasnainChavhan/pulse-etl) | [Prepare an event batch](https://hasnainchavhan.github.io/tools/pulse-etl/) and inspect duplicates before running the Python pipeline. | Python, data validation, SQL |
| [Catalyst IDE](https://github.com/HasnainChavhan/catalyst-ide) | [Import a public repository](https://catalyst-ide.onrender.com/), edit related files and review a proposed change before applying it. | React 18, Monaco, Babel · [Browser tests](https://github.com/HasnainChavhan/catalyst-ide/actions/runs/53273201762) |
| [CodeLens BI](https://github.com/HasnainChavhan/codelens-bi) | [Explore historical retail sales](https://hasnainchavhan.github.io/tools/codelens-bi/) or upload daily totals and drill into individual months. | Browser analytics · [Separate Dash example](https://codelens-bi.onrender.com/) |

More live applications include [Kira Document Evidence](https://hasnainchavhan.github.io/tools/kira-document-evidence/), [Kira Speech Studio](https://hasnainchavhan.github.io/tools/kira-speech-studio/) and [LeadForge](https://hasnainchavhan.github.io/tools/leadforge/).

[All projects](https://hasnainchavhan.github.io/#projects) · [Deployment and testing notes](https://github.com/HasnainChavhan/HasnainChavhan.github.io/blob/main/docs/DEPLOYMENT_STATUS.md) · [Python algorithms](https://github.com/HasnainChavhan/algolab)

Free web services may take a moment to start. Use nonsensitive inputs with hosted services. [See the public browser test run](https://github.com/HasnainChavhan/HasnainChavhan.github.io/actions/runs/53273549170).

## Open-source contribution

### [Ditto · Bounty issue template](https://github.com/ditto-assistant/ditto-subnet/pull/3998)

I proposed a GitHub issue template to help contributors check the scope of a task and how a reviewer would verify it. The maintainers adapted the template in [PR #3998](https://github.com/ditto-assistant/ditto-subnet/pull/3998) and credited me as a co-author. The merged version makes the claim status explicit and separates acceptance criteria from payment terms.

[Original proposal](https://github.com/ditto-assistant/ditto-subnet/pull/2060) · [Maintainer feedback](https://github.com/ditto-assistant/ditto-subnet/pull/2060#issuecomment-8110070808) · [Merged commit](https://github.com/ditto-assistant/ditto-subnet/commit/fe24ca661a3cc991aff8520488048595b2838ab4) · [Read the template](https://github.com/ditto-assistant/ditto-subnet/blob/fe24ca661a3cc991aff8520488048595b2838ab4/.github/ISSUE_TEMPLATE/bounty.md)

## Background

B.Tech in Artificial Intelligence & Data Science · CSMSS, Chh. Shahu College of Engineering · 2026 cohort · India

I’m interested in backend, data and machine learning engineering roles. [Get in touch](mailto:chavhanhasnain30@gmail.com).
