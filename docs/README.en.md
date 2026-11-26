# Gemma 4 Developer Agent

[中文](README.md)

Configurations, packaging tools and experiment records for a Gemma 4 software-repair agent. The documentation covers LoRA training on a quantized base, tool-use evaluation, and what must be revalidated when applying these lessons to smaller models and edge inference.

## Reading guide

- [Training and controlled experiments](docs/experiments-20261124.en.md): what completed and which metrics did not translate into additional solved tasks.
- [Small-model fine-tuning](docs/small-model-finetuning.en.md): a minimal task, data, training and evaluation cycle.
- [Edge AI transfer](docs/edge-ai-transfer.en.md): the different roles of model size, adaptation, quantization and device deployment.
- [Early engineering notes, Chinese](docs/engineering-notes.md): original records of context-window, source-import and validation-environment issues.

## Results snapshot

Queried at 15:20 on 2026-11-26, UTC+8. This is not a live status page.

| Kaggle version | Configuration | Public score |
|---|---|---:|
| V6 / V7 | 31B, no LoRA, six tools | 0.15 |
| V8 | Same 31B, five-tool range reads, epoch-2 rank-32 LoRA | 0.13 |
| V9 | Same tools, prompt, sampling and budgets as V8, no LoRA | Submitted; pending |

Across four development tasks, the original six-tool base, five-tool base and five-tool LoRA arms recorded 1/4, 2/4 and 2/4 full-test passes. One task had existing test failures even with its reference patch and must be treated separately. The available results do not establish an independent task-success benefit from LoRA. V8 scored below V7, but both tool access and weights changed; the difference cannot be attributed solely to LoRA. See the [experiment report](docs/experiments-20261124.en.md) and [machine-readable summary](experiments/2026-11-24/summary.json).

## Which implementation is in the repository?

`submission/` and `notebooks/` remain the early 2026-11-18 12B implementation with multiple tools and a subagent. They illustrate declarative configuration and local notebook control; they are not the V7, V8 or V9 release sources. This update adds documentation and an experiment summary without silently replacing the earlier configuration.

The final 31B trainer, complete training data and detailed trajectories are not included, so the later training run cannot be independently reproduced from this repository alone. No validated small-model training or edge-device deployment is supplied here.

| Location | Purpose |
|---|---|
| `submission/` | Early agent configuration, prompts and subagent |
| `scripts/package_submission.py` | CPU-only structural checks and ZIP packaging |
| `notebooks/` | Early 19-cell Kaggle notebook |
| `tools/` | Dedicated Edge, CDP and notebook operations |
| `experiments/2026-11-18/` | Early evaluation summaries and generated patches |
| `experiments/2026-11-24/summary.json` | Curated later training and paired-evaluation summary |
| `docs/` | Experiment analysis, reusable methods and deployment boundaries |

## Local packaging

Run from the repository root in PowerShell with Python 3.10 or later. The packager uses only the standard library and needs no GPU. An existing output is overwritten; choose a new output path to retain an earlier archive.

```powershell
python scripts/package_submission.py
```

This packages the current `submission/`; it does not create V9. To change only the declared model alias:

```powershell
python scripts/package_submission.py --model gemma-4-31b-it-qat-w4a16-ct --output dist/submission-31b.zip
```

The option does not download or convert a model, train or attach LoRA, or make the early configuration equivalent to a later competition version. `--source` selects another configuration directory. Explicit relative paths are resolved against the command's working directory; omitted source and output defaults are anchored to the script's repository.

Structural checks cover file extensions, symbolic links, root configuration, `!include` paths and expanded size. They do not replace the official parser, real model-route validation or repository tests. Notebook inference cells additionally require the competition models, offline dependencies and suitable GPU environment.

## Boundaries

- Writing a ZIP, saving a notebook version, submitting it and obtaining a score are separate events.
- CPU packaging does not require loading the model. Successful four-GPU training does not establish single-GPU or mobile-device feasibility.
- Measure task success, end-to-end latency, memory and energy separately; loss and tokens per second do not replace task outcomes.
- The [process troubleshooting notes, Chinese](docs/orphan-process-troubleshooting.md) are historical operational guidance. Confirm ownership and active work before stopping or restarting a session.
- There is currently no LICENSE file. Check the separate terms for competition data, models and third-party materials; public readability does not itself grant unrestricted redistribution rights.
