# Historical Evolution Benchmark (HEB)

[中文简介](README.zh-CN.md) · [Draft specification](BENCHMARK_SPEC.md) · [First case](CASE-001.md)

**Status: v0.1 proposal for community review.** No validated historical dataset, simulator, or leaderboard has been released.

## The challenge

Can a computational system reconstruct the operating conditions of a historical country, reproduce its baseline historical evolution, and continue to simulate a causally coherent alternative history after a single specified intervention?

We seek affordable, reproducible research methods that connect economic, industrial, agricultural, demographic, institutional, technological, social, and external developments over time.

## Why this matters

Many approaches generate plausible accounts of individual sectors. A harder test is to maintain a shared state, respect resource and institutional constraints, propagate effects across sectors, distinguish facts from hypotheses, and report uncertainty as the scenario evolves.

The intended applications include historical research, computational social science, scenario analysis, and historically grounded fiction.

## Proposed stages

| Stage | Task | Evidence |
|---|---|---|
| A | Reconstruct the initial national state | Traceable historical inputs, definitions, uncertainties |
| B | Reproduce and test the baseline | Historical comparisons, mechanism checks, repeatability, leakage disclosures |
| C | Apply one specified intervention | Paired baseline and intervention runs, cross-domain impacts, resource balances, uncertainty |
| D (future) | Model a bounded decision-making agent | Explicit knowledge, authority, resource and time limits |

The initial candidate, HEB-001, covers the USSR in 1925–1930. Other countries and periods are welcome as independent cases.

## What counts as a contribution?

- Existing software, research papers, or datasets with demonstrated relevance.
- A gap analysis of available models and historical data.
- A small, reproducible prototype or a well-documented negative result.
- Better benchmark definitions, validation methods, or independent checks.
- A method that reduces computational cost or human intervention.

All approaches are welcome, including system dynamics, agent-based modeling, economic models, causal networks, language models, hybrid systems, and other techniques. Partial submissions are welcome if limitations are explicit.

## Research scope

Historical settings are experimental cases. The project has no required political or economic outcome. Evidence-based criticism of sources, mechanisms, and institutional assumptions is encouraged. Counterfactual results are conditional estimates, not verified alternative historical facts.

## Get involved

Start with [the specification](BENCHMARK_SPEC.md) and [HEB-001](CASE-001.md). Use Discussions for exploratory methods and questions, Issues for actionable corrections, and pull requests for proposed changes. See [contribution guidance](CONTRIBUTING.md) and [community standards](CODE_OF_CONDUCT.md).

The initial goal is to identify credible approaches and refine a testable specification. No prize, funded development, or guaranteed implementation is offered.

## Current limitations

This proposal has no settled calibration or holdout dataset, scoring thresholds, or reference implementation. The suggested review criteria and budget tiers are candidates for community feedback. Public historical outcomes may already be known to pretrained models; historical reproduction alone is insufficient evidence of causal simulation.
