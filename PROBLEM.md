# [Project Name] — Problem Statement & Scoping

| Field     | Value       |
| --------- | ----------- |
| Author    | Pramit Pand |
| Reviewers | Claude      |
| Status    | Draft       |
| Version   | v0.1        |
| Date      | 2026-12-17  |

## 0. TL;DR

<!-- 3 lines max. Problem, proposed approach, expected ₹ impact.
     A busy plant head reads only this. If it doesn't land, nothing else matters. -->

* Specific Power Consumption (power comsumed per MT of production) is one of the main factor that contributes towards total input cost of the production.
[H: assumption from plant knowledge — validate with tap costing]

* Our current avg sp power fluctuate through each tapping across all furnaces
[TBD: range / std per furnace — source: performance_rpt, last 90d]

* This project promises to identify the gap of imporvement, correlate with metrics that coudl affect the outcome and uses ML model to optimize the power consumption so that we can produce as much MT as we currently are with less sp. power (mwh/mt).

## 1. Background & Context

<!-- What the process is, in plain words. Why this matters NOW.
     Write for a reader who has never seen a furnace. -->

## 2. Problem Statement

<!-- One paragraph. NO ML WORDS. What is going wrong, where, and by how much.
     Must contain a measured number with its source table. -->

## 3. Impact Sizing

<!-- ₹ = (baseline − target) × annual volume × unit cost. Show the arithmetic.
     Give 3 scenarios: conservative / expected / optimistic (e.g. 0.5% / 1% / 2%).
     Every input number cites its source. No benchmarks, no guesses. -->

Cost today  = SP_now × MT × 1000 × ₹/kWh
Cost after  = SP_new × MT × 1000 × ₹/kWh
───────────────────────────────────────────
Saving      = (SP_now − SP_new) × MT × 1000 × ₹/kWh
            =        ΔSP        × MT × 1000 × ₹/kWh

## 4. Goals & Non-Goals

### Goals

<!-- What this project WILL deliver. -->
This project will deliver an machine learning model that has been tested and validated by the furance operator that it can accurately predict the sp. power consumtion figure with the current data & the metrics affecting/contirbuting to that value (SHAP analysis).

### Non-Goals

<!-- What it explicitly WON'T do. This is your scope wall. Be specific. -->
I will not be 100% accurate as the planned vs acutal can change due to external factor such as technical difficulty or errors.

## 5. Stakeholders & Decision

<!-- Who uses the output, and what decision changes because of it.
     | Stakeholder | Role | What they decide/do with this |  -->
| Stakeholder    | Role                 | What they decide/do with this                      |
|--------------------------------------------------------------------------------------------|
| IT team        | develop & Maintain   | develop the model and monitor after deployment     |
| Operation Dept | Monitor & support    | support during model building and domain knowledge |
| DOO & Charman  | Initialization       | initialize and drive the project                   |


## 6. Current State & Baseline

<!-- How is this managed today with no ML? What are current kWh/MT per furnace?
     Define the naive baseline your model must beat. -->

Currently we do not have any baseline or predictive way to accurately optimize the power consumption factor. All are relied on decade old rule passed down verbally. ie we should maintaint he electrode length as 200-220cm for any level of burden.

## 7. Hypotheses

<!-- Your hypothesis tree: outcome → lever groups → specific levers.
     Mark each lever as controllable / partly controllable / constraint.
     Each one is a falsifiable statement, e.g. "Days with electrode imbalance > X
     have higher kWh/MT at the same production rate." -->



## 8. ML Framing

| Item               | Decision                                                    |
| ------------------ | ----------------------------------------------------------- |
| Task type          | <!-- attribution / regression / classification... -->       |
| Unit of analysis   | <!-- the grain: furnace-shift? furnace-day? and WHY -->     |
| Target             | <!-- exact formula + how to handle ratio blow-ups -->       |
| Inputs             | <!-- feature groups; only what's known at decision time --> |
| Output             | <!-- what the system hands to a human -->                   |
| Excluded (leakage) | <!-- columns banned and why -->                             |

## 9. Success Metrics

| Type            | Metric                                                              | Bar to pass |
| --------------- | ------------------------------------------------------------------- | ----------- |
| Business        | Sp. Power consumtion decreated from current average                 | 3100 mwh/MT |
| Model (offline) | <!-- e.g. MAE vs naive baseline -->                                 |             |
| Validation      | Operation dept, furance operator & metalurgist                      |             |
| Guardrail       | Cr recovery, slag:metal ratio & power factor                        |             |

## 10. Data

| Source table | Grain | Rows / span | Role | Known issues |
| ------------ | ----- | ----------- | ---- | ------------ |

<!-- Flag dead sensors, estimated (not measured) fields, gaps. -->

## 11. Constraints

<!-- Data volume, interpretability, latency (batch?), people (solo), compute,
     safety (advisory only, no closed loop), time box. -->

## 12. Assumptions & Risks

| #   | Assumption / Risk | Impact if wrong | Mitigation |
| --- | ----------------- | --------------- | ---------- |

<!-- e.g. "Estimated electrode length is accurate" → verify vs shutdown measurements. -->

## 13. Milestones

| Phase | Deliverable | Exit criterion | ETA |
| ----- | ----------- | -------------- | --- |

<!-- Scoping → Data/fact table → Baseline → Model → Attribution → Recommendations
     → Trial → Measured savings. Each phase has a go/no-go gate. -->

## 14. Open Questions

<!-- Things you don't know yet and who can answer them. -->

## 15. Sign-off

| Name | Role | Decision | Date |
| ---- | ---- | -------- | ---- |
