# Claim Contract Template

Use this template when a scientific agent proposes a discovery claim. Require concrete values before validation begins.

```yaml
claim_id: ""
timestamp_utc: ""
generator: ""
domain: ""                # field, modality, or benchmark domain

registration:
  status: "draft | locked | unlocked"
  locked_by: ""
  locked_at_utc: ""
  evidence_cutoff: ""
  allowed_inputs_hash: ""
  validation_vault_id: ""

claim:
  system: ""              # cancer type, tissue, organism, disease, or experimental system
  condition: ""           # case/control, treatment, phenotype, or perturbation context
  entity: ""              # target entity, variable, construct, module, mechanism, or phenotype
  relationship: ""        # drives, predicts, reverses, marks, mediates, suppresses
  endpoint: ""            # measurable biological or analytical endpoint
  mechanism_summary: ""   # concise, optional, not used as validation evidence

prediction:
  intervention_or_test: "" # inhibitor, knockdown, cohort replication, hidden perturbation, retrieval task
  direction: ""            # increase, decrease, reverse, no-change for negative controls
  magnitude: ""            # predefined effect size or threshold
  measurement: ""          # MS module score, phosphosite abundance, phenotype assay, survival, AUROC
  timepoint: ""
  sample_requirements: ""

validation:
  hidden_data_source: ""
  visibility_to_generator: "none | partial | contamination-risk"
  leakage_controls:
    - "separate generator and validator contexts"
    - "no hidden labels in generator prompt"
    - "frozen preprocessing before scoring"
  success_criteria:
    - ""
  failure_criteria:
    - ""
  statistical_test: ""
  minimum_power_or_n: ""

controls:
  positive_controls:
    - ""
  negative_controls:
    - ""
  decoys:
    - ""
  confounder_checks:
    - "batch"
    - "tissue composition"
    - "sample prep"
    - "instrument"
    - "label leakage"

evidence_required:
  raw_data_trace: ""
  quantitative_support: ""
  modality_specific_support: ""
  replicate_support: ""
  literature_context: ""   # context only; not sufficient validation

confidence:
  probability: 0.0
  rationale: ""
  expected_cost: ""
  expected_value: ""

outcome:
  # Fill only after the claim is locked and validation is complete.
  status: "untested | passed | failed | inconclusive"
  result_summary: ""
  effect_size_observed: ""
  calibration_bucket: ""
  failure_reason: ""
```

## Rules

- Require a failure condition. If no failure condition exists, reject the claim.
- Require direction and measurement. "Associated with" is too weak unless framed as a predictive claim.
- Require hidden validation data for discovery-level claims.
- Require all claims to remain in the ledger after testing, including failures.
- Keep `outcome.status` as `untested` until the locked claim has been scored.
- Define `calibration_bucket` using the confidence bins in `scoring-controls.md` after validation is complete.
- Reject contracts with vague thresholds such as "meaningful", "strong", or "interesting" unless they are converted into measurable criteria.
