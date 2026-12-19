# Monika Dvořáčková

**AI/ML Engineer · Research Engineering**

I build and evaluate ML systems, with two main research tracks: **world models and learned dynamics**, and **reliable, auditable AI agents**. My background in mathematics and law informs how I design experiments, formalize constraints and distinguish empirical evidence from stronger assurance claims.

Python · PyTorch · Rust · MuJoCo · ML systems

**Start here:** [Run a CPU-only consistency benchmark](https://github.com/MonikaDvorackova/worldconsistmem-experiments#public-reproducibility-check) · [Inspect AI-agent evidence in your browser](https://huggingface.co/spaces/MonikaDvorackova/aigov-core-evidence-viewer)

**Free course:** [AI Agent Reliability from Scratch](https://github.com/MonikaDvorackova/ai-agent-reliability-from-scratch#start-here). Seven runnable Python labs on checking tool effects, safe retries, partial completion, and evaluation. No keys or GPU.

[Website](https://monikadvorackova.net) · [ORCID](https://orcid.org/0009-0009-0879-1605) · [Hugging Face](https://huggingface.co/MonikaDvorackova) · [Full portfolio](PORTFOLIO.md)

## Selected projects

| Project | What to inspect |
| --- | --- |
| [World Models Lab](https://github.com/MonikaDvorackova/world-models-lab) | System identification, learned dynamics and selective adaptation under actuator shifts in MuJoCo. [Results and raw data](https://github.com/MonikaDvorackova/world-models-lab/tree/main/results/selective_adaptation) · [Replication guide](https://github.com/MonikaDvorackova/world-models-lab/blob/main/RESEARCH.md) · [Research release](https://github.com/MonikaDvorackova/world-models-lab/releases/tag/v0.1.0-research.1) |
| [WorldConsistMem](https://github.com/MonikaDvorackova/worldconsistmem-experiments) | Cross-query consistency benchmark for evolving synthetic worlds. Frozen data, symbolic baselines, pilot outputs and evaluation scripts. [Replication guide](https://github.com/MonikaDvorackova/worldconsistmem-experiments/blob/main/RESEARCH.md) · [Benchmark release](https://github.com/MonikaDvorackova/worldconsistmem-experiments/releases/tag/v0.1.0-benchmark.1) · [Dataset](https://huggingface.co/datasets/MonikaDvorackova/WorldConsistMem) |
| [AIGov Core](https://github.com/AIGovDev/aigov-core) | Open-source Rust audit runtime and Python SDK with hash-linked evidence, ledger-derived verdicts and offline verification. [Architecture](https://github.com/AIGovDev/aigov-core/blob/main/ARCHITECTURE.md) · [Interactive evidence viewer](https://huggingface.co/spaces/MonikaDvorackova/aigov-core-evidence-viewer) |
| [Static Agent Verification](https://github.com/MonikaDvorackova/static-agent-verification-experiment) | Scoped AST-based analysis of agent authorization and data flows; comparisons with Pysa and CodeQL, with explicit UNKNOWN outcomes. |
| [AI Agent Reliability from Scratch](https://github.com/MonikaDvorackova/ai-agent-reliability-from-scratch) | Seven runnable, dependency-free educational labs on authorization, execution and state verification. |
| [Latent Dynamics Bench](https://github.com/MonikaDvorackova/latent-dynamics-bench) | Synthetic linear rollout reference against persistence. [400-cell benchmark matrix](https://github.com/MonikaDvorackova/latent-dynamics-bench/tree/main/results) |

### Selected experimental evidence

- **Selective adaptation:** In a controlled two-joint MuJoCo task, macro action accuracy at horizon 15 was 94.98% with selective adaptation, 93.91% with always-adapt and 79.42% with fixed nominal dynamics. Three training seeds, 100 matched contexts per regime and disjoint calibration/test seeds. [Protocol](https://github.com/MonikaDvorackova/world-models-lab/blob/main/protocols/selective_adaptation.md) · [Raw report](https://github.com/MonikaDvorackova/world-models-lab/blob/main/results/selective_adaptation/report.json). Gains are task-specific; the selective method does not win in every regime and has not been validated on physical robots.
- **Consistency evaluation:** WorldConsistMem's symbolic pilot covers 102 worlds, 1,088 bundles and 7,140 queries. The reproducible public smoke test runs without a GPU, API key or private artifacts. [Pilot scope and replication instructions](https://github.com/MonikaDvorackova/worldconsistmem-experiments/blob/main/RESEARCH.md). These are pilot scales, not a final study.
- **Agent authorization:** The Core-backed smolagents demonstration exercises approval, argument binding, execution receipts and replay refusal through registered tool wrappers using a synthetic performer and a scripted model. [Reproduce the recorded run and verify the evidence](https://github.com/AIGovDev/aigov-core/blob/main/examples/integrations/huggingface/README.md#reproducible-smolagents-trusted-execution-demonstration). This is not universal interception of agent actions or proof of legal compliance.

## Open-source contributions

Selected **merged upstream pull requests** (implementation fixes and regression tests):

| Project | Contribution |
| --- | --- |
| [Hugging Face Transformers #50950](https://github.com/huggingface/transformers/pull/50950) | UMT5 decoder scaling for untied checkpoints |
| [LLVM/MLIR #240111](https://github.com/llvm/llvm-project/pull/240111) | Missing ifunc resolver symbol handling |
| [CPython #160980](https://github.com/python/cpython/pull/160980) | Path-like objects in fnmatch filters |
| [NeuralForecast #1731](https://github.com/Nixtla/neuralforecast/pull/1731) · [#1734](https://github.com/Nixtla/neuralforecast/pull/1734) | Multi-quantile loss normalization; RevIN denormalization stability |
| [Matplotlib #32575](https://github.com/matplotlib/matplotlib/pull/32575) | Non-finite tick handling |
| [Hugging Face Hub #5287](https://github.com/huggingface/huggingface_hub/pull/5287) | Reject write modes in streaming files |

The [RevIN fix](https://github.com/Nixtla/neuralforecast/pull/1734) also includes independent validation across three forecasting architectures, as documented in the PR.

Additional merged documentation contributions: [SciPy](https://github.com/scipy/scipy/pull/26592), [pandas](https://github.com/pandas-dev/pandas/pull/71798), [scikit-image](https://github.com/scikit-image/scikit-image/pull/8389).

[Browse merged upstream PRs](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AMonikaDvorackova+-user%3AMonikaDvorackova+-org%3AAIGovDev&type=pullrequests)

## Reproducible demos

**Agent reliability: does an approved action actually change external state?**

[Run the Prefect example](https://github.com/AIGovDev/aigov-core/tree/3ce50ecd1795035a107bd431f33154afa476da66/examples/integrations/prefect). In one synthetic run, a simulated reviewer approved the ticket update and the task reported success, but a separate read-only query found no change. An unavailable observation produced `UNKNOWN`, not a pass. [Recorded results](https://github.com/AIGovDev/aigov-core/blob/3ce50ecd1795035a107bd431f33154afa476da66/examples/integrations/prefect/smoke-results.jsonl). Tested locally; independent replication has not been reported. [Reproduce it and share your result](https://github.com/PrefectHQ/prefect/discussions/24486).

## Research & publications

- [Research workspace](https://github.com/MonikaDvorackova/research) — research notes, implementations and publication materials.
- [The Preservation Gap in the AI Stack](https://www.oreilly.com/people/monika-dvorackova/) — O’Reilly Radar, 2026.
- *What Decision Traces Establish in AI Moral-Reasoning Evaluation: A Claim–Evidence Taxonomy* — MERe AI 2026 workshop.

## Reproduce or collaborate

- [WorldConsistMem: public independent evaluation discussion](https://huggingface.co/datasets/MonikaDvorackova/WorldConsistMem/discussions/1)
- [AIGov Core: evidence verification and integration feedback](https://huggingface.co/spaces/MonikaDvorackova/aigov-core-evidence-viewer/discussions/1)

For an independent replication, start with the [WorldConsistMem CPU smoke test](https://github.com/MonikaDvorackova/worldconsistmem-experiments/blob/main/RESEARCH.md) or the [World Models Lab research guide](https://github.com/MonikaDvorackova/world-models-lab/blob/main/RESEARCH.md). For runtime engineering, try the [AIGov Core quickstart](https://github.com/AIGovDev/aigov-core#try-it-locally).

Reproducible bug reports, independent validation, negative results and focused research collaborations are welcome. Please include the tested revision, environment, commands, observed results and limitations.

The [portfolio index](PORTFOLIO.md) groups the supporting implementations by research track. Smaller repositories are scoped prototypes, not production systems or independently validated research results. AIGov Core and world-model research are separate tracks.


## Engineering prototype collection

[Browse the engineering prototype index](ENGINEERING.md) — AI governance, ML evaluation and reliability, and world-model dynamics. Includes live CI status and links to independently versioned source repositories.
