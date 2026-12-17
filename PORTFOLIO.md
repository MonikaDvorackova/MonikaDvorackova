# Research engineering portfolio

This index consolidates related public repositories into research tracks. It does not merge or delete source repositories. The six [selected projects](README.md#selected-work) are the entry points; the rest are supporting experiments, reference implementations and teaching material.

## Start here

| If you want to inspect… | Direct entry point |
| --- | --- |
| A held-out simulation experiment | [Selective adaptation protocol and results](https://github.com/MonikaDvorackova/world-models-lab/tree/main/results/selective_adaptation) |
| A reproducible evaluation benchmark | [WorldConsistMem public CPU smoke test](https://github.com/MonikaDvorackova/worldconsistmem-experiments/blob/main/RESEARCH.md) |
| A runtime integration | [Core-backed smolagents authorization demo](https://github.com/AIGovDev/aigov-core/blob/main/examples/integrations/huggingface/README.md#reproducible-smolagents-trusted-execution-demonstration) |
| A browser-based evaluation demo | [Agent Reliability Bench](https://monikadvorackova.github.io/agent-reliability-bench/) |
| First-party open-source code and upstream contributions | [Profile and merged PRs](README.md#open-source-contributions) |

The listed experiments and demos have distinct scopes and evidence types. Consult each linked protocol, exact revision and limitations before interpreting its results.

## Model behaviour, dynamics and planning

| Repository | Role |
| --- | --- |
| [WorldConsistMem](https://github.com/MonikaDvorackova/worldconsistmem-experiments) | Experimental handoff; frozen synthetic data, pilot predictions and evaluation |
| [World Model Planner](https://github.com/MonikaDvorackova/world-model-planner) | Planning-method prototype |
| [Latent Dynamics Bench](https://github.com/MonikaDvorackova/latent-dynamics-bench) | Linear dynamics baseline and rollout errors |
| [World Models Lab](https://github.com/MonikaDvorackova/world-models-lab) | Controlled MuJoCo interventions, held-out actuator shifts, selective adaptation and recurrent synthetic dynamics |
| [Counterfactual Rollout Lab](https://github.com/MonikaDvorackova/counterfactual-rollout-lab) | Supporting prototype |
| [Trajectory Dataset Spec](https://github.com/MonikaDvorackova/trajectory-dataset-spec) | Reference specification |

## Agent evaluation, reliability and inference

- [Agent Reliability Bench](https://github.com/MonikaDvorackova/agent-reliability-bench)
- [Model-Based Evaluation Suite](https://github.com/MonikaDvorackova/model-based-eval-suite)
- [Static Agent Verification Experiment](https://github.com/MonikaDvorackova/static-agent-verification-experiment)
- [Agent Language Research](https://github.com/MonikaDvorackova/agent-language-research)
- [Neurosymbolic Reasoning](https://github.com/MonikaDvorackova/neurosymbolic-reasoning)
- [Selective Prediction Calibration](https://github.com/MonikaDvorackova/selective-prediction-calibration)
- [Distribution Shift Eval](https://github.com/MonikaDvorackova/distribution-shift-eval)
- [Causal ML Benchmarks](https://github.com/MonikaDvorackova/causal-ml-benchmarks)
- [Explanation Consistency Audit](https://github.com/MonikaDvorackova/explanation-consistency-audit)
- [Auto Insight Agents](https://github.com/MonikaDvorackova/auto-insight-agents-E2B)

## AI safety infrastructure

[AIGov Core](https://github.com/AIGovDev/aigov-core) is the main open-source project. Supporting reference implementations are not substitute production components.

- [Formal AI Verification](https://github.com/MonikaDvorackova/formal-ai-verification)
- [Evidence Ledger Core](https://github.com/MonikaDvorackova/evidence-ledger-core)
- [Policy Gated Runtime](https://github.com/MonikaDvorackova/policy-gated-runtime)
- [Auditable AI System](https://github.com/MonikaDvorackova/auditable-ai-system)
- [Governance Chaos Harness](https://github.com/MonikaDvorackova/governance-chaos-harness)
- [Robustness Fault Injection](https://github.com/MonikaDvorackova/robustness-fault-injection)
- [Obligation Evidence Compiler](https://github.com/MonikaDvorackova/obligation-evidence-compiler)
- [Model Lineage Service](https://github.com/MonikaDvorackova/model-lineage-service)
- [Privacy Accounting Engine](https://github.com/MonikaDvorackova/privacy-accounting-engine)
- [ML Systems Engineering](https://github.com/MonikaDvorackova/ml-systems-engineering)

## Reproduction checklist

For new experiments, record the exact commit, environment and dependency versions, data provenance, seeds, baseline, metric definition, per-seed outputs and failure cases. Keep raw machine-readable results with plotting scripts. Report pilot and synthetic results as such. Avoid aggregating runs with incompatible settings or making performance claims without actual measurements.

## Publication status

See [research](https://github.com/MonikaDvorackova/research) and the [personal website](https://monikadvorackova.net). A software repository, submitted manuscript and accepted publication are different evidence types.
