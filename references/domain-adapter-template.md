# Domain Adapter Template

Use this template to create a field-specific adapter for the falsification-first protocol. Keep adapters outside the shared protocol package when they include private project names, unpublished data types, internal assays, proprietary benchmarks, or lab-specific validation rules.

## Adapter Scope

- Domain:
- Data modalities:
- Claim types covered:
- Claim types excluded:
- Required expertise or reviewer role:

## Additional Evidence Requirements

List evidence that is necessary in this domain but not part of the general protocol.

- Modality-specific raw evidence:
- Measurement quality requirements:
- Replication requirements:
- Domain-specific artifact checks:
- Minimum metadata requirements:

## Domain-Specific Claim Contract Fields

Add fields that should be appended to the generic claim contract.

```yaml
domain_specific:
  modality_evidence: ""
  quality_thresholds: ""
  artifact_checks:
    - ""
  required_controls:
    - ""
  validation_assay: ""
```

## Validation Patterns

Describe which validation levels from `validation-patterns.md` are acceptable for this domain.

- Minimum evidence level for benchmark claims:
- Minimum evidence level for discovery claims:
- Strongest feasible prospective validation:
- Known leakage risks:

## Decoys And Negative Controls

Use matched controls that are plausible enough to expose narrative hallucination.

- Matched decoys:
- Label or outcome permutations:
- Inactive or irrelevant interventions:
- Batch or source-confounded controls:
- Time-mismatched or context-mismatched evidence:

## Baselines

List non-agent methods that must be compared under the same hidden validation protocol.

- Statistical baseline:
- Domain pipeline baseline:
- Human expert baseline:
- Retrieval-only or literature-only baseline:

## Acceptance Criteria

Define what counts as pass, fail, and inconclusive.

- Pass:
- Fail:
- Inconclusive:
- Required reporting:

## Private Adapter Hygiene

- Do not include private project names, hidden cohort identities, unpublished endpoint labels, or validation answers in shared adapters.
- Do not expose the adapter to the generator if it reveals expected effects or hidden validation structure.
- Store private adapters in a project-local or access-controlled location.
- Version adapter changes and record which adapter version was used for each claim ledger.
