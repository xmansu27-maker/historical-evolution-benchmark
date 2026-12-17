# HEB v0.1 — Draft benchmark specification

Status: proposal; subject to review. A final benchmark requires a versioned dataset, agreed evaluation thresholds, executable or independently auditable submission formats, and a documented validation protocol.

## 1. Scope and reference boundary

Each case defines an initial date, geographic boundary, time step, historical observation window, required domains, external conditions, and intervention. National aggregates may be supplemented by regions and sectors. Granularity must be declared in advance. A macro-scale prototype is acceptable as a partial result.

Maintain a **shared evolving state**. Sector-specific calculations may be modular, but they must exchange inputs and outputs with consistent definitions, units, time and geography. Record unobserved variables, estimates, and source limitations. Evidence must support the chosen level of detail.

Distinguish historical observations, assumptions, supplied exogenous inputs, endogenous model state and simulated outcomes.

## 2. Stages

### A. Reconstruct the initial state

- Provide a time-stamped state with units, geographic and accounting boundaries, source references, confidence/uncertainty and missing values.
- Identify relationships between sectors, institutional constraints, and shared stocks and flows.
- Resolve or explicitly record incompatible historical definitions and gaps. Do not silently substitute zero for missing values.
- Document the entities, decision rules, resource capacities, time lags and external drivers used by the model.

### B. Baseline evolution

Run the model from the initial state with no additional experimental intervention. Internal decisions and state changes remain endogenous to the extent claimed by the submission.

Two evaluation modes must be reported separately:

1. **Historical replay.** Selected observed external conditions or historical policy inputs may be supplied. Disclose each fixed input and avoid scoring it as a predicted outcome.
2. **Held-out evaluation.** Freeze the calibrated model and parameters before measuring the declared held-out targets. Do not provide those target observations or tune to them during the evaluation. If data or pretrained-model familiarity prevents genuine withholding, disclose that limitation and describe the test as retrospective, not blind.

Do not reward historical memorization. Compare quantitative levels and trends where data permit, investigate mechanisms behind deviations, and compare results with transparent simple baselines (for example, persistence or trend extrapolation). Separate run repeatability from historical fit. A good fit does not identify a unique causal mechanism.

### C. Single-intervention counterfactual

Freeze the baseline specification. Create a paired scenario with exactly one declared additional experimental intervention, including timing, magnitude, affected mechanism, duration, and scope. Other exogenous inputs are kept identical unless an explicit causal mechanism connects them to the intervention. Endogenous outcomes may differ.

Use matched random seeds where applicable, and report variability across seeds or scenarios. Check the intermediate state transitions and direct, indirect, feedback and delayed effects. Record plausible unchanged domains, detected violations and unresolved consequences.

If the external world responds endogenously, document the interaction rule and model boundary. An intervention is a hypothetical test input, not a historical claim.

### D. Bounded agent extension (future)

A later case may introduce a synthetic agent, subject to stated knowledge, position, legal or institutional authority, resources, information, time, and uncertainty. The agent cannot be assumed to succeed or receive resources automatically. This extension is outside the initial acceptance scope.

## 3. Required cross-domain coverage

| Domain | Candidate state or mechanisms |
|---|---|
| Population and labor | Population, workforce, migration, skills |
| Agriculture and food | Land, yields, food stocks and uses |
| Industry and construction | Capacity, production, inputs, completion lags |
| Energy and materials | Supply, distribution, competing uses |
| Public finance and money | Revenue, expenditure, financing, monetary constraints |
| Trade and external finance | Imports, exports, prices, foreign exchange |
| Transport and communications | Capacity, demand, bottlenecks |
| Institutions and administration | Authority, decision rules, policy implementation |
| Education, science and health | Capacity, human capital, time lags, welfare |
| Society and living standards | Consumption, employment, distribution, social responses |
| Defense and external relations | Aggregate resource demands and external conditions |

Coverage can be coarse at first. Each omitted or exogenous domain must be labeled with its implications for claims of nationwide simulation.

## 4. Minimum conservation and consistency checks

Examples, adapted to the accounting conventions of the case:

- Closing food stock = opening stock + production + imports − consumption − exports − losses − other net uses.
- Closing foreign-exchange stock = opening stock + inflows − outflows + declared valuation or other adjustments.
- Available labor, transport, materials and production capacity must respect reported competing demands and feasible time lags.
- Financial flows must reconcile under the chosen accounting framework; domestic currency and foreign exchange are distinct.
- A decision requires a mechanism, available inputs, an authorized actor or institution and a feasible implementation schedule.

Record units, tolerances, balance residuals and explanations. Prevent double counting, hidden sources or sinks, and invalid dates. Not every social or institutional relationship can be encoded as a conservation equation.

## 5. Evaluation dimensions

| Criterion | Minimum evidence |
|---|---|
| Historical grounding | Traceable data and explicit coverage gaps |
| Baseline skill | Errors and trends for declared targets; simple-model comparison |
| State consistency | Identical definitions across domains and time |
| Causal coherence | Traceable mechanisms, impact chains, lags and feedback |
| Constraint compliance | Reconciled stocks and flows, residuals and capacity checks |
| Reproducibility | Inputs, versions, configuration, seeds or repeat-run description |
| Autonomy | Record all prompts, corrections, retries and manual decisions |
| Uncertainty | Sensitivity analysis and limits of supported conclusions |
| Efficiency | Compute, time, model usage and monetary cost |

Proposed hard failure examples: undisclosed target leakage; fabricated historical sources; inconsistent accounting that invalidates a central result; unexplained manual insertion of a purportedly predicted effect; or an untraceable core result. Report these transparently rather than hiding failed runs.

No official pass score or leaderboard exists in v0.1. Numeric metrics, tolerances and any weighting should be agreed before formal submissions. Do not claim the counterfactual is true merely because it is internally consistent.

## 6. Cost and reproducibility

Report the total resources used for the submitted experiment, including setup/calibration related to the submission, baseline and intervention, validation, failed/repeated runs, and manual effort. Separate one-time costs from marginal rerun costs. Include token counts by category if the provider exposes them, API spend, model/version, hardware, wall time, and human interventions. If some costs are unknown, say so.

Candidate tracks for discussion:

- No paid API calls (local compute and other costs still disclosed).
- Low-cost track (proposed ceiling of USD 10 in direct API charges for the defined evaluation run, with setup and other costs still reported).
- Unrestricted reference track (all costs reported).

These are provisional numbers, and neither free local computation nor a subscription is assumed to have zero economic cost. The evaluation workload and cost boundary must be fixed before comparing submissions.

## 7. Submission and validation

Use [the submission template](SUBMISSION_TEMPLATE.md). Provide a minimal runnable example or sufficiently detailed reproducible artifacts, source references and output tables. Share only materials you are authorized to distribute. Provide links and extraction instructions for sources that cannot be redistributed.

Encourage independent reproduction. Publish negative results and distinguish partial capability from a complete pass. Keep a versioned record of changes to the test definition.
