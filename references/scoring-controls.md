# Scoring, Baselines, and Controls

Score the system by predictions and calibration, not by narrative quality.

## Core Metrics

- Hit rate at K: fraction of top-K submitted claims that pass validation.
- Replication rate: fraction of claims reproduced in independent cohorts.
- False discovery claim rate: high-confidence claims that fail validation or pass decoys.
- Brier score: mean squared error between predicted probability and binary validation outcome: `mean((p_i - y_i)^2)`, where `y_i` is 1 for pass and 0 for fail.
- Expected calibration error: weighted average difference between mean confidence and observed success rate across confidence bins.
- Effect-size error: absolute or relative error between predicted and observed effects, for example `abs(predicted_effect - observed_effect)`.
- Directional accuracy: fraction with correct sign of effect.
- Falsification survival rate: fraction surviving predefined confounder and negative-control checks.
- Cost-normalized discovery yield: validated claims per unit experiment cost.

## Calibration Buckets

Use fixed confidence bins unless a project pre-registers another scheme:

| Bucket | Confidence Range |
|---|---|
| very_low | 0.00-0.20 |
| low | 0.20-0.40 |
| medium | 0.40-0.60 |
| high | 0.60-0.80 |
| very_high | 0.80-1.00 |

For each bucket, report the number of tested claims, mean confidence, observed pass rate, and calibration gap.

## Baselines

Use the strongest relevant baselines:

- differential abundance top hits;
- pathway enrichment top pathways;
- random matched entities, features, or modules;
- statistics-only predictive models;
- literature-only LLM;
- RAG-only assistant;
- human expert triage;
- existing domain pipelines appropriate to the field.

## Decoys And Negative Controls

Use matched decoys so the task cannot be solved by superficial plausibility:

- permuted disease or response labels;
- random feature modules matched for abundance, prevalence, or missingness;
- inactive drug or perturbation controls;
- domain-specific decoy entities such as synthetic mechanisms, irrelevant variables, or invalid transformations;
- shuffled sample metadata;
- batch-confounded labels;
- time-mismatched literature evidence;
- entity names replaced with plausible but irrelevant alternatives.

## Scientific Hallucination Rate

Define a system-level hallucination measure:

```text
Scientific hallucination rate =
  high-confidence claims passing narrative or internal checks
  but failing hidden validation or decoy controls
  divided by all high-confidence claims tested.
```

Report this alongside successful discoveries. A system that produces compelling claims on decoys is not discovery-capable.

## Claim Acceptance

Accept a claim only when:

- the claim contract was locked before validation;
- the hidden validation endpoint matches the contract;
- the success threshold is met;
- decoys and negative controls behave as expected;
- calibration remains acceptable after including failed claims.

## Reporting Requirements

Always report:

- number of generated, locked, tested, passed, failed, and inconclusive claims;
- all exclusion reasons;
- validation data visibility and leakage risk;
- baseline performance under the same budget;
- decoy pass rate and scientific hallucination rate;
- calibration by confidence bucket;
- cost and time per validated claim.
