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

## Selected upstream contributions

| Project | Change |
| --- | --- |
| [Transformers #50950](https://github.com/huggingface/transformers/pull/50950) | Preserve UMT5 decoder scaling for untied checkpoints; regression tests. |
| [LLVM/MLIR #240111](https://github.com/llvm/llvm-project/pull/240111) | Handle a missing ifunc resolver symbol. |
| [CPython #160980](https://github.com/python/cpython/pull/160980) | Support path-like objects in fnmatch filters. |
| [NeuralForecast #1731](https://github.com/Nixtla/neuralforecast/pull/1731) | Correct multi-quantile loss normalization; regression tests. |
| [NeuralForecast #1734](https://github.com/Nixtla/neuralforecast/pull/1734) | RevIN denormalization stability; validation across three architectures. |
| [Matplotlib #32575](https://github.com/matplotlib/matplotlib/pull/32575) | Non-finite tick handling. |
| [Hugging Face Hub #5287](https://github.com/huggingface/huggingface_hub/pull/5287) | Reject write modes in streaming files. |
| [Touchdown #16](https://github.com/deepvariance/touchdown/pull/16), [#17](https://github.com/deepvariance/touchdown/pull/17), [#20](https://github.com/deepvariance/touchdown/pull/20), [#21](https://github.com/deepvariance/touchdown/pull/21) | Recognize justfile test recipes, Haskell test suites, and Terraform and Dart definitions. |
| [Pencil Puzzles #47](https://github.com/emieks/pencil-puzzles/pull/47) | Correct combination masks for wide regions. |
| [Pigment #7](https://github.com/SpeeNotPee/Pigment/pull/7) | Show read and parsing errors rather than treating them as missing configuration. |

### Standards and integration documentation (merged)

- [OWASP AISVS #1279](https://github.com/OWASP/AISVS/pull/1279) — control for model-repository code execution.
- [OWASP AISVS #1280](https://github.com/OWASP/AISVS/pull/1280) — chat-template integrity and rendering controls.
- [Inspect AI #7555](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7555) — add the independently packaged AIGov Inspect extension to Inspect's gallery. This is a documentation listing, not a change to Inspect's runtime.

These are selected independently merged pull requests. A listing is not a technical endorsement or certification. Verification date: 29 December 2026.

## Publication links and status

- [O’Reilly Radar author page](https://www.oreilly.com/people/monika-dvorackova/) — The Preservation Gap in the AI Stack.
- What Decision Traces Establish in AI Moral-Reasoning Evaluation: A Claim–Evidence Taxonomy — [MERe AI 2026 accepted workshop paper](https://www.mere-ai-workshop.com/2026/accepted-papers/dvorackova-taxonomy). See [research workspace](https://github.com/MonikaDvorackova/research) for research materials.

## Independent replication

The [MuJoCo selective-adaptation study](https://github.com/MonikaDvorackova/world-models-lab/blob/main/protocols/selective_adaptation.md) invites replication on held-out dynamics. Use the [research guide](https://github.com/MonikaDvorackova/world-models-lab/blob/main/RESEARCH.md) and report the exact commit, environment, seed-level outputs and limitations in [issue #15](https://github.com/MonikaDvorackova/world-models-lab/issues/15). The existing result is a controlled simulation and has no independently reported replication here.
