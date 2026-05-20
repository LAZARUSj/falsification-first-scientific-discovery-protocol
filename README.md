# Falsification-First Scientific Agent Protocol

**Falsification-First Scientific Agent Protocol (FFSAP)** is a reusable protocol for designing and reviewing scientific AI agents, agent benchmarks, and discovery workflows.

It treats unverifiable scientific claims as hallucinations by default. Instead of optimizing for plausible narratives, FFSAP requires each agent-generated claim to become a locked, measurable, falsifiable contract that can be tested against hidden validation data, decoys, negative controls, baselines, and calibrated scoring.

## What It Helps With

- Turn vague hypotheses into testable claim contracts.
- Design hidden validation vaults and leakage boundaries.
- Add falsifier checks, decoys, and negative controls.
- Score predictions by calibration, hit rate, replication, effect-size error, and false discovery claim rate.
- Separate hypothesis generation from validation.
- Review AI-for-science proposals for post hoc explanation, data leakage, weak controls, and unverifiable claims.

## Core Principle

Do not call an output a discovery unless:

- the claim was locked before validation data were opened;
- the endpoint and success threshold were predefined;
- the claim could have failed;
- decoys or negative controls were included;
- failed and inconclusive claims were counted;
- at least one independent validation layer supports the claim.

If these conditions are not met, call it hypothesis generation, literature synthesis, or workflow automation.

## Files

- `SKILL.md`: main protocol instructions.
- `references/portable-agent-instructions.md`: compact platform-neutral prompt for agent frameworks.
- `references/claim-contract-template.md`: structured falsifiable claim contract.
- `references/validation-patterns.md`: evidence levels, hidden validation vaults, and blind validation patterns.
- `references/scoring-controls.md`: metrics, baselines, calibration, decoys, and reporting requirements.
- `references/domain-adapter-template.md`: template for private or field-specific adapters.

## Suggested Use

Use this protocol when an AI system claims to discover scientific mechanisms, targets, interventions, materials, experimental strategies, or causal explanations.

Example prompt:

```text
Apply the Falsification-First Scientific Agent Protocol to critique this discovery agent validation plan.
Focus on leakage, claim contracts, hidden validation, decoys, baselines, and acceptance criteria.
```

## Design Stance

RAG citations, self-reflection, and coherent mechanism stories are not validation. A credible discovery workflow must make predictions that can be wrong, lock them before validation, and report failures alongside successes.
