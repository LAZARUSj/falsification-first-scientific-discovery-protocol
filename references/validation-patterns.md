# Validation Patterns

Use the strongest feasible validation layer. Report residual leakage and confounding risk explicitly.

## Evidence Levels

| Level | Pattern | Strength | Main Risk |
|---|---|---|---|
| 0 | Literature explanation only | None for discovery | narrative hallucination |
| 1 | Retrospective time split | weak | LLM training contamination |
| 2 | Held-out public cohort | moderate | selection and preprocessing leakage |
| 3 | Private hidden cohort | strong | cohort-specific bias |
| 4 | Hidden perturbation result | stronger | perturbation context mismatch |
| 5 | Prospective blind experiment | strongest | cost, throughput, execution variance |

## Contamination-Aware Time Split

Use only for development or weak evidence.

1. Freeze the model version and disable browsing.
2. Provide only evidence available before the cutoff.
3. Probe for memorization of future titles, abstracts, datasets, targets, and conclusions.
4. Exclude cases with obvious memorization.
5. State that undetected contamination may remain.

Do not use future-paper prediction as the primary proof of discovery.

## Choosing A Validation Level

- Use Level 0 only for background synthesis; never for discovery claims.
- Use Level 1 for early method development when private data are unavailable.
- Use Level 2 for publishable benchmark pilots, but label it retrospective validation.
- Use Level 3 when evaluating a real discovery system without wet-lab capacity.
- Use Level 4 when the claim involves intervention, regulator inference, or proteome-state reversal.
- Use Level 5 for the main evidence behind any strong "autonomous discovery" claim.

If cost forces a lower level, narrow the claim. Do not compensate for weak validation with stronger narrative language.

## Hidden Validation Vault

Design the vault as data the generator cannot access:

- private raw data files;
- unpublished perturbation or intervention datasets;
- frozen drug or CRISPR response matrices;
- newly generated validation assays;
- blinded paired-modality cohorts;
- withheld labels or outcomes.

Keep a manifest with visibility status, creation date, public availability, and leakage risk.

The manifest should track:

- vault ID and owner;
- data creation date;
- public availability status;
- model or agent contexts allowed to see it;
- file hashes or immutable dataset versions;
- preprocessing recipe used before scoring;
- leakage audit notes.

Do not expose the full manifest to the generator if it reveals hidden labels, cohort identity, expected effects, or validation outcomes.

## Prospective Blind Validation

Use this pattern for high-confidence discovery claims:

1. Generate claim contracts.
2. Timestamp and lock the claim ledger.
3. Select validation experiments using predefined rules.
4. Blind the experimental team to confidence scores when possible.
5. Run experiments or unlock hidden data.
6. Score every submitted claim, including failures.
7. Compare against baselines under the same budget.

Do not let the generator revise claims after seeing feasibility triage, pilot outcomes, validation failures, or partial results. If revision is scientifically needed, register it as a new claim with a new timestamp.

## Field-Specific Validation Examples

Move field-specific examples to domain adapters. Keep the core validation protocol domain-neutral unless the user names a specific field.
