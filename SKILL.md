---
name: falsification-first-scientific-discovery-protocol
description: Design, critique, or implement scientific discovery agents and benchmarks that prioritize falsifiable claim contracts, hidden validation data, decoy controls, prospective blind tests, calibrated prediction scoring, and end-to-end validation. Use when an AI assistant, agent platform, research team, or benchmark designer needs to create a rigorous discovery system, avoid hallucinated scientific claims, design claim schemas, build hidden validation vaults, compare agents against human or statistical baselines, or turn hypotheses into executable tests.
---

# Falsification-First Scientific Discovery Protocol

## Core Rule

Treat unverifiable discovery claims as hallucinations by default. Do not optimize for plausible explanations, literature-style narratives, or workflow acceleration. Design the system so each claim can fail under blinded validation.

Invoke the protocol with requests such as `Apply the Falsification-First Scientific Discovery Protocol to design a validation benchmark for this discovery agent` or `Use falsification-first review to critique whether this proposed AI-for-science system can make credible discovery claims`.

The default output should be one of:

- A falsifiable discovery system design.
- A claim contract schema.
- A validation protocol.
- A benchmark with hidden data, decoys, baselines, and scoring.
- A critique of a proposed scientific agent's validation weaknesses.

## Portable Use

This protocol is platform-neutral. It can be used as:

- a reusable instruction package through this `SKILL.md` wrapper;
- a system or developer prompt for another LLM agent;
- a benchmark design checklist;
- a lab SOP for evaluating AI-generated scientific claims;
- a review rubric for grants, papers, or internal AI-for-science proposals.

For other agent frameworks, use `references/portable-agent-instructions.md` as the compact prompt and load the other reference files only when claim schemas, validation levels, or scoring details are needed.

## Workflow

1. Define the scientific claim space before designing the agent.
   - Specify disease, tissue, perturbation, biological level, endpoint, and allowed evidence.
   - Reject claims that cannot be converted into measurable predictions.

2. Convert every hypothesis into a claim contract.
   - Include the causal or predictive claim, measurable prediction, validation data, success threshold, failure condition, confidence, required controls, and expected cost.
   - Use `references/claim-contract-template.md` when the user needs a concrete schema.

3. Separate generation from validation.
   - The generator may propose hypotheses.
   - The validator must use hidden or blinded data not visible to the generator.
   - Prefer private cohorts, unpublished experiments, or frozen perturbation results over retrospective literature-only checks.
   - Never paste hidden labels, future outcomes, validation results, or vault manifests containing answers into the generator context.

4. Add a falsifier stage before validation.
   - Search for batch effects, tissue composition confounding, label leakage, sample prep artifacts, instrument artifacts, known negative literature, and alternative explanations.
   - Require hypotheses to survive predefined falsification checks before expensive experiments.

5. Add decoys and negative controls.
   - Use matched random feature sets, permuted labels, inactive or irrelevant controls, domain-specific decoys, batch-confounded datasets, and time-mismatched evidence.
   - If the system produces high-confidence claims on decoys, report a scientific hallucination rate.

6. Score predictions, not prose.
   - Use calibration, hit rate, replication rate, effect-size error, false discovery claim rate, cost-normalized discovery yield, and comparison to baselines.
   - Use `references/scoring-controls.md` when defining metrics.

7. Rank evidence strength.
   - Retrospective time-split literature tests are weak because language models may have training contamination.
   - Hidden private cohorts are stronger.
   - Prospective blind perturbation experiments are strongest.
   - Use `references/validation-patterns.md` when selecting validation levels.

8. Compare against real baselines.
   - Include traditional differential analysis, pathway enrichment, random matched controls, literature-only LLM, statistics-only models, and human expert triage when feasible.
   - Do not claim agentic discovery unless it beats relevant baselines under the same hidden validation protocol.

## Response Pattern

When designing or critiquing a system, select the relevant headings from this list. Use the full set for complex system designs, and use a shorter subset for narrow critiques or quick reviews:

1. Claim space
2. Claim contract
3. Leakage boundary
4. Hidden validation vault
5. Falsifier checks
6. Decoys and negative controls
7. Metrics and baselines
8. Acceptance criteria
9. Residual risks

If the user proposes an agent, lead with the strongest validation failure modes before suggesting architecture.

## Examples

Example request:

```text
Design a benchmark for an AI agent that claims to discover causal mechanisms from scientific datasets.
```

Expected response focus:

- define the allowed claim space and forbidden post hoc claims;
- require locked claim contracts before opening hidden validation data;
- specify private, blinded, or prospective validation;
- add matched decoys, permuted labels, and inactive or irrelevant-control tests;
- score hit rate, calibration, effect-size error, false discovery claim rate, and cost-normalized yield.

Example request:

```text
Critique this discovery agent validation plan.
```

Expected response focus:

- flag any use of RAG, self-reflection, or literature agreement as false validation;
- identify leakage, confounding, missing failure criteria, weak baselines, and missing negative controls;
- require a claim ledger, decoy tasks, hidden validation, and reporting of failed hypotheses.

Example request:

```text
Turn this biological hypothesis into something a discovery agent can test.
```

Expected response focus:

- convert the statement into a claim contract with direction, magnitude, endpoint, failure criteria, controls, confidence, and validation data visibility;
- reject vague thresholds until they become measurable criteria.

## Domain Adapters

Keep this protocol domain-neutral by default. Add domain-specific evidence requirements only when the user names a field, dataset type, or experimental modality. Use `references/domain-adapter-template.md` to create field-specific adapters outside the shared protocol package when they contain project details, private terminology, unpublished data types, or lab-specific validation rules.

## Minimum Bar For Discovery Claims

A system may call a result a candidate discovery only if:

- The claim was generated before validation data were opened.
- The validation endpoint and success threshold were fixed in advance.
- The claim could have failed.
- Negative controls or decoys were included.
- All tested claims, including failures, are counted.
- The result survives at least one independent validation layer.

If these conditions are not met, call the output hypothesis generation, literature synthesis, or workflow automation rather than discovery.

## Recommended System Architecture

Use this architecture unless the user's context demands a smaller design:

```text
Raw/private data + public evidence
  -> evidence builder
  -> generator agent
  -> claim contract registry
  -> falsifier agent
  -> hidden validation vault
  -> decoy and negative-control engine
  -> scoring and calibration engine
  -> accepted/rejected claim ledger
  -> leakage-safe iteration policy
     -> evidence builder / generator update for future rounds
```

Keep a timestamped ledger of every generated claim, confidence, validation decision, and failure reason. The ledger is part of the scientific output. Iteration is allowed only after an evaluation round closes, and should use released aggregate error patterns or training-set outcomes, not hidden labels from the active benchmark.

## Leakage Boundary

Use a hard boundary between hypothesis generation and validation:

- Generator context may include public evidence, allowed training data, discovery cohorts, and documented metadata.
- Validator context may include hidden labels, private cohorts, perturbation outcomes, and blinded experimental results.
- Claim registry stores locked claims before validation, but must not reveal validation results back to the generator until scoring is complete.
- If the same model session has seen validation answers, do not use it as an uncontaminated generator for that benchmark.

## Avoid

- Do not treat RAG citations as validation.
- Do not use self-reflection as evidence of correctness.
- Do not claim discovery from post hoc explanations.
- Do not hide failed hypotheses.
- Do not use future-paper time splits as strong evidence unless contamination is explicitly assessed and acknowledged as residual risk.
- Do not optimize for the beauty or coherence of mechanism narratives.

## References

- `references/portable-agent-instructions.md`: platform-neutral prompt for any LLM or agent framework.
- `references/claim-contract-template.md`: structured contract for falsifiable hypotheses.
- `references/validation-patterns.md`: evidence levels and contamination-aware validation designs.
- `references/scoring-controls.md`: metrics, baselines, decoys, and negative controls.
- `references/domain-adapter-template.md`: template for field-specific adapters that should usually live outside the shared protocol package.
