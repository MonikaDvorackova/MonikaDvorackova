# Monika Dvořáčková

**AI/ML Engineer · Research Engineering · World Models · Agent Evaluation · AI Safety**

I build ML systems and experimental infrastructure for understanding, evaluating and controlling model and agent behaviour. My work spans learned dynamics, reproducible evaluation, runtime policy enforcement and evidence integrity.

Python · PyTorch · Rust · ML systems

[Website](https://monikadvorackova.net) · [ORCID](https://orcid.org/0009-0009-0879-1605) · [Hugging Face](https://huggingface.co/MonikaDvorackova)

## Selected work

| Project | Contribution and scope |
| --- | --- |
| [AIGov Core](https://github.com/AIGovDev/aigov-core) | Open-source Rust audit runtime and Python SDK: policy-gated evidence, hash-chain verification and offline audit exports. [Architecture](https://github.com/AIGovDev/aigov-core/blob/main/ARCHITECTURE.md) |
| [WorldConsistMem](https://github.com/MonikaDvorackova/worldconsistmem-experiments) | Experimental infrastructure for cross-query consistency in evolving synthetic worlds: frozen benchmark data, symbolic baselines, pilot results and evaluation scripts. |
| [Agent Reliability Bench](https://github.com/MonikaDvorackova/agent-reliability-bench) | Deterministic reference benchmark for tool-trace protocol adherence, with reproducible batch reports. |
| [Formal AI Verification](https://github.com/MonikaDvorackova/formal-ai-verification) | Rust policy predicates and SMT counterexample checks over a bounded Boolean model. |
| [World Models Lab](https://github.com/MonikaDvorackova/world-models-lab) | MuJoCo actuator-memory interventions, supervised history estimation, and adaptation to actuator parameter shifts. [Frozen holdout evaluation](https://github.com/MonikaDvorackova/world-models-lab/tree/main/results/actuator_shift_validation) with paired context bootstrap, raw data, and documented failure regimes. Controlled simulation, not physical-robot validation. |
| [Latent Dynamics Bench](https://github.com/MonikaDvorackova/latent-dynamics-bench) | Multi-seed linear rollout benchmark against a persistence baseline, with [400-cell reproducibility matrix and raw results](https://github.com/MonikaDvorackova/latent-dynamics-bench/tree/main/results); a synthetic reference, not a neural latent model. |

The smaller repositories are scoped research prototypes, not production systems or independently validated research results. AIGov Core and the world-model research are separate tracks.

## Research & publications

- [Research workspace](https://github.com/MonikaDvorackova/research) — research notes, implementations and publication materials.
- [The Preservation Gap in the AI Stack](https://www.oreilly.com/people/monika-dvorackova/) — O’Reilly Radar, 2026.
- *What Decision Traces Establish in AI Moral-Reasoning Evaluation: A Claim–Evidence Taxonomy* — MERe AI 2026 workshop.
- [WorldConsistMem experimental handoff](https://github.com/MonikaDvorackova/worldconsistmem-experiments) — reproducibility materials and pilot study, not a claim of peer-reviewed acceptance.

## Selected merged open-source contributions

| Project | Change |
| --- | --- |
| [Hugging Face Transformers #50950](https://github.com/huggingface/transformers/pull/50950) | UMT5 decoder scaling for untied checkpoints |
| [LLVM/MLIR #240111](https://github.com/llvm/llvm-project/pull/240111) | Missing ifunc resolver symbol handling |
| [CPython #160980](https://github.com/python/cpython/pull/160980) | Path-like objects in fnmatch filters |
| [NeuralForecast #1731](https://github.com/Nixtla/neuralforecast/pull/1731) | Multi-quantile loss normalization |
| [NeuralForecast #1734](https://github.com/Nixtla/neuralforecast/pull/1734) | RevIN denormalization stability |
| [Matplotlib #32575](https://github.com/matplotlib/matplotlib/pull/32575) | Non-finite tick handling |
| [Hugging Face Hub #5287](https://github.com/huggingface/huggingface_hub/pull/5287) | Reject write modes in streaming files |

## Reproduce the work

Start with the individual repositories' README, tests and documented experiments. See the [portfolio index](PORTFOLIO.md) for additional benchmarks, reference implementations and current limitations.
