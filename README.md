# Monika Dvořáčková

**AI/ML Engineer · Open-Source Maintainer · Research Engineering**

I maintain [AIGov Core](https://github.com/AIGovDev/aigov-core), open-source runtime authorization and evidence infrastructure for AI agents, and build reproducible ML experiments on model behavior and learned dynamics. My upstream contributions focus on implementation correctness, regression testing and developer tooling.

Python · PyTorch · Rust · MuJoCo

[Website](https://monikadvorackova.net) · [ORCID](https://orcid.org/0009-0009-0879-1605) · [Hugging Face](https://huggingface.co/MonikaDvorackova) · [Research portfolio](PORTFOLIO.md)

## Selected work

| Project | Evidence to inspect |
| --- | --- |
| [World Models Lab](https://github.com/MonikaDvorackova/world-models-lab) | MuJoCo selective adaptation; [protocol](https://github.com/MonikaDvorackova/world-models-lab/blob/main/protocols/selective_adaptation.md) · [raw results](https://github.com/MonikaDvorackova/world-models-lab/blob/main/results/selective_adaptation/report.json) · [reproduce](https://github.com/MonikaDvorackova/world-models-lab/blob/main/RESEARCH.md) |
| [WorldConsistMem](https://github.com/MonikaDvorackova/worldconsistmem-experiments) | Cross-query consistency in synthetic worlds; [CPU reproduction guide](https://github.com/MonikaDvorackova/worldconsistmem-experiments/blob/main/RESEARCH.md) |
| [AIGov Core](https://github.com/AIGovDev/aigov-core) | Runtime authorization, policy enforcement and verifiable execution evidence; [architecture](https://github.com/AIGovDev/aigov-core/blob/main/ARCHITECTURE.md) · [smolagents demo](https://github.com/AIGovDev/aigov-core/blob/main/examples/integrations/huggingface/README.md#reproducible-smolagents-trusted-execution-demonstration) |
| [Static Agent Verification](https://github.com/MonikaDvorackova/static-agent-verification-experiment) | Scoped AST analysis and comparison with Pysa and CodeQL; explicit UNKNOWN outcomes. |
| [Agent Reliability Bench](https://github.com/MonikaDvorackova/agent-reliability-bench) | Deterministic tool-call reliability benchmark and [interactive demo](https://monikadvorackova.github.io/agent-reliability-bench/). |
| [AI Agent Reliability from Scratch](https://github.com/MonikaDvorackova/ai-agent-reliability-from-scratch) | Seven runnable Python labs on authorization, execution and state verification. |

### A result to inspect

In a controlled, contact-free two-joint MuJoCo study, horizon-15 macro action accuracy was **79.42% fixed**, **93.91% always-adapt**, and **94.98% selective**. The paired selective vs always-adapt effect was 1.07 percentage points, with a conditional bootstrap interval of 0.22–2.02 points. The interval is conditional on three trained seeds and fixed regimes. Physical-robot generalization has not been established.

[Protocol and limitations](https://github.com/MonikaDvorackova/world-models-lab/blob/main/protocols/selective_adaptation.md) · [Result chart](https://github.com/MonikaDvorackova/world-models-lab/blob/main/results/selective_adaptation/accuracy.svg) · [Machine-readable report](https://github.com/MonikaDvorackova/world-models-lab/blob/main/results/selective_adaptation/report.json) · [Replication instructions](https://github.com/MonikaDvorackova/world-models-lab/blob/main/RESEARCH.md)

## Open-source contributions

Selected changes merged into independent upstream projects (not my own repositories):

- [Transformers #50950](https://github.com/huggingface/transformers/pull/50950) — UMT5 decoder scaling for untied checkpoints.
- [LLVM/MLIR #240111](https://github.com/llvm/llvm-project/pull/240111) — missing ifunc resolver symbol.
- [CPython #160980](https://github.com/python/cpython/pull/160980) — path-like objects in fnmatch filters.
- [NeuralForecast #1731](https://github.com/Nixtla/neuralforecast/pull/1731) and [#1734](https://github.com/Nixtla/neuralforecast/pull/1734) — quantile loss normalization and RevIN denormalization stability.
- [Hugging Face Hub #5287](https://github.com/huggingface/huggingface_hub/pull/5287) — reject unsupported write modes in read-only streaming files.
- [Matplotlib #32575](https://github.com/matplotlib/matplotlib/pull/32575) — reject non-finite tick locations with a clear error.
- [Touchdown #16](https://github.com/deepvariance/touchdown/pull/16), [#17](https://github.com/deepvariance/touchdown/pull/17), [#20](https://github.com/deepvariance/touchdown/pull/20) and [#21](https://github.com/deepvariance/touchdown/pull/21) — Rust developer-tooling improvements for justfile/Haskell test discovery and Terraform/Dart code mapping.

**AI assurance standards:** [OWASP AISVS #1279](https://github.com/OWASP/AISVS/pull/1279) and [#1280](https://github.com/OWASP/AISVS/pull/1280) — accepted controls for model-code execution and chat-template integrity. These are standards contributions, not product certification.

[More contributions and publication status](PORTFOLIO.md#selected-upstream-contributions)

## Replication and collaboration

Independent replications, negative results and focused research collaborations are welcome. For the MuJoCo study, please report the tested commit, environment, commands, per-seed results and limitations in [replication issue #15](https://github.com/MonikaDvorackova/world-models-lab/issues/15). For the consistency benchmark, see the [public replication discussion](https://huggingface.co/datasets/MonikaDvorackova/WorldConsistMem/discussions/1).

[Full portfolio](PORTFOLIO.md) · [Engineering prototypes](ENGINEERING.md)
