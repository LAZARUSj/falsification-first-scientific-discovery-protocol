# Falsification-First Scientific Agent Protocol

**Falsification-First Scientific Agent Protocol (FFSAP)** is a reusable protocol for designing and reviewing scientific AI agents, agent benchmarks, and discovery workflows.

It treats unverifiable scientific claims as hallucinations by default. Instead of optimizing for plausible narratives, FFSAP requires each agent-generated claim to become a locked, measurable, falsifiable contract that can be tested against hidden validation data, decoys, negative controls, baselines, and calibrated scoring.

> **Status:** Public research protocol. FFSAP helps design stronger validation; using the protocol does not itself establish that a scientific claim is correct.

```mermaid
flowchart LR
    A[Hypothesis] --> B[Locked claim contract]
    B --> C[Hidden validation]
    C --> D[Decoys and baselines]
    D --> E[Calibrated scoring]
    E --> F{Independent evidence?}
    F -->|Yes| G[Supported claim]
    F -->|No| H[Failed or inconclusive]
```

## Start Here

| If you want to... | Use... |
| --- | --- |
| Apply the complete protocol | [`SKILL.md`](SKILL.md) |
| Copy a compact prompt into another agent framework | [`portable-agent-instructions.md`](references/portable-agent-instructions.md) |
| Specify a prediction before validation | [`claim-contract-template.md`](references/claim-contract-template.md) |
| Design blind or hidden evaluation | [`validation-patterns.md`](references/validation-patterns.md) |
| Select controls, baselines, and metrics | [`scoring-controls.md`](references/scoring-controls.md) |
| Adapt the protocol to a scientific field | [`domain-adapter-template.md`](references/domain-adapter-template.md) |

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

## What FFSAP Does Not Claim

- It is not a replacement for domain expertise, experimental design, or independent replication.
- It does not make literature citations, RAG output, or model self-critique equivalent to validation.
- It does not label workflow automation or hypothesis generation as scientific discovery.
- It does not prescribe one model, agent framework, or scientific discipline.

## Design Stance

RAG citations, self-reflection, and coherent mechanism stories are not validation. A credible discovery workflow must make predictions that can be wrong, lock them before validation, and report failures alongside successes.

## Maintainer and Feedback

Maintained by [Wenjie Zhang](https://github.com/LAZARUSj). Questions, critiques, and domain-adapter proposals are welcome through [GitHub Issues](https://github.com/LAZARUSj/falsification-first-scientific-agent-protocol/issues).
