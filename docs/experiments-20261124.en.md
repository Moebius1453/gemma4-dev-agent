# 31B LoRA training and controlled experiments

[中文](experiments-20261124.md) · [Project](../README.en.md)

Training and local comparisons completed on 2026-11-24. Public submission status was checked at 15:20 on 2026-11-26, UTC+8. This is a record compiled from actual reports, not an independently reproduced general training tutorial. See the [structured summary](../experiments/2026-11-24/summary.json).

## 1. Conclusions and comparison arms

Four-L4 training, adapter and optimizer-state recovery, real inference mounting, and two-task and four-task comparisons completed. These engineering milestones do not establish better software-repair performance.

| Version | Model and tools | Submission | Public score |
|---|---|---|---:|
| V7 | Frozen 31B, original six tools | `58725006` | 0.15 |
| V8 | Same 31B, five-tool range reads, epoch-2 LoRA | `58826435` | 0.13 |
| V9 | Same configuration as V8, no LoRA | `58921109` | PENDING; no score |

V7 versus V8 changes both reading interface and weights, so it is not a LoRA-only ablation. V8 and V9 share tools, prompt, sampling and budgets; V9 removes only the adapter files and declaration. Even this comparison, once scored, is a single public evaluation rather than a deterministic causal estimate for all workloads.

## 2. What was trained

The base was `gemma-4-31b-it-qat-w4a16-ct`. LoRA adds a low-rank update to frozen linear outputs:

```text
output = frozen_linear(x) + (alpha / rank) * B(A(x))
```

A starts randomly and B at zero. The initial adapter therefore leaves that layer's output unchanged. The first update can produce nonzero gradients only for B; A receives a gradient after B changes. A single backward pass is an incomplete check.

| Parameter | Recorded final run |
|---|---|
| rank / alpha / dropout | 32 / 64 / 0 |
| Target projections | `q_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj` |
| Modules / trainable parameters | 350 / 227,328,000 |
| Optimizer / learning rate | AdamW8bit / `3e-5` |
| Data | 31 training pairs, 9 internal validation pairs |
| Epochs / accumulation / updates | 2 / 8 pairs / 8 updates total |
| Final accumulation window | 7 pairs per epoch, scaled by the actual 7 |
| Trainer duration | 7,892.74 seconds; enclosing process separately recorded 8,156.48 seconds |

An earlier 410-module stress test included `k_proj`; the final candidate did not. This exclusion addressed a shared K/V projection compatibility risk in the then-used Gemma/vLLM implementation, not a universal rule about `k_proj`.

Training used 15 task IDs and validation used 2 disjoint IDs. Training contained 25 edit-escaping pairs, 3 real invalid-argument recovery pairs, 2 temporary-path pairs and 1 submission-behavior pair. These were not 31 complete correct repairs. Eight of nine validation pairs came from one Rich task, and eight were escaping examples. Disjoint IDs do not establish repository separation, semantic deduplication or representative coverage.

## 3. Templates, masks and loss

Chosen and rejected sequences share context and target-turn reasoning, differing only in the final tool call. Supervision covers that call and its control tokens, excluding prompts, tool results, earlier calls and the reasoning passage. The formatter checks that token prefixes before the final call match.

Let `s` be the sum of supervised-token log probabilities and `n_c` the chosen supervision length. The objective was reference-corrected DPO plus chosen NLL:

```text
margin = s_chosen - s_rejected
reference_margin = s_ref_chosen - s_ref_rejected
loss = -logsigmoid(0.1 * (margin - reference_margin))
       + 0.2 * (-s_chosen / n_c)
```

Reference probabilities were cached from the same frozen base with LoRA disabled. The preference term uses sequence sums; only the NLL term is token-normalized. The older reference-free objective is not standard DPO and cannot be relabeled SimPO without implementing its actual definition.

Internal preference wins were 7/9 before training and 8/9 after each epoch. This metric checks raw `margin > 0`, not reference-corrected margin or repair success. The sole real invalid-argument validation pair still lost. An improved average margin does not imply improvement across every error type.

## 4. Engineering checks and remaining limits

- Initialization used the original notebook's full offline dependency setup, followed by imports in the actual subprocess and checks of all four GPU models. Directory or package-name presence was insufficient.
- The final loader retained packed CT INT4 weights and temporarily unpacked individual linear matrices instead of permanently materializing the entire model in BF16. Log probabilities were calculated in vocabulary chunks only at supervised positions; chosen and rejected backward passes were replayed separately to avoid retaining both long-sequence graphs.
- Persistent buffers had to be restored from the checkpoint, including actual `layer_scalar` values. Successful loading and finite output do not establish numerical base-model equivalence.
- Stress checks used a roughly 6,952-token sample and historical OOM samples, with complete preference backward passes and two optimizer updates. Synthetic small-model checks did not replace real 31B tests.
- Checkpoints contained adapter, optimizer, CPU/CUDA RNG, progress and configuration/data contracts. A new snapshot was completed before atomically switching the pointer. The recovered final state recorded step 8, 700 optimizer parameter states and four GPU RNG states. Files and state were readable, but final 31B interruption/resume equivalence was not tested in a fresh Kaggle session. An atomic pointer is not a power-loss durability guarantee.
- Separate vLLM routes, fixed-input probability differences and real tool traces established adapter activity. HTTP 200 or absence of missing-key warnings alone would not.
- Process exit, editor disconnection, browser closure and GPU-session shutdown were distinct events. Session closure was checked after artifact recovery.

CT loading, Gemma templates and projection names, the vLLM version and four-GPU partitioning are model/backend-specific. They are not defaults to copy into small-model training.

## 5. Two-task and four-task results

With the six-tool configuration, both base and LoRA solved `rich_3882` and `fastapi_14794`, producing identical per-task patches. Total tool calls were 41 versus 34, while elapsed time was 371.80 versus 386.93 seconds. Fewer calls did not mean faster completion or additional solved tasks.

The later comparison interleaved three arms, once per task: original, five-tool base and five-tool LoRA. Tasks were single-file small changes in Rich and FastAPI, not a broad repair benchmark. Each arm used the project's 7-minute, 28-tool-call, 50-turn and 60-second-command limits, not competition-mandated task limits.

| Task | Original six tools | Five-tool base | Five-tool LoRA |
|---|---|---|---|
| `rich_2725` | 19 tests passed | 19 passed | 19 passed |
| `fastapi_14246` | Failed | Failed | Failed; empty patch |
| `rich_3296` | Target test passed; full group failed | Same | Same |
| `fastapi_11194` | Failed; empty patch | 4 tests passed | 4 passed |
| Raw full-group successes | 1/4 | 2/4 | 2/4 |
| Tool calls | 86 | 80 | 99 |
| Total seconds | 765.08 | 955.25 | 1,020.26 |

On the form-parameter task, the original arm concatenated line ranges into paths six times. Both revised arms used single-string commands for range reads and solved it. This supports a task-specific benefit, not universal superiority of removing `read_file`. Historical traces preserve parsed arguments, not enough evidence to locate the original fault in generation versus parsing.

Validation needs separate interpretation:

- The schema task initially lacked `inline_snapshot`. After freezing every candidate patch, only real validation dependencies were added. The reference patch passed 15 tests; the unmodified repository and all candidates still failed. This was a calibrated failure.
- For the Rich background task, the reference and all candidate patches fixed the target test but retained the same four pre-existing failures. It is not a reliable full-task discriminator. Target-test success must not be reported as full-group success. The raw 1/4, 2/4 and 2/4 counts remain visible rather than changing denominators to manufacture a gain.

## 6. Revised conclusions and transferable value

“Training completed, loss fell and preference accuracy improved, therefore this is a better repair agent” is unsupported. V8 scored 0.13 against V7's 0.15. No LoRA-only net increase in solved tasks has been demonstrated. V9 is an adapter ablation, not a proven upgrade.

The reusable contribution is the method: calibrate validation, freeze a no-adapter baseline, inspect labels and masks, verify real updates and deployment routes, then compare task outcomes. Future small-model work must establish a new base/backend baseline. Edge deployment additionally requires sustained latency, memory, energy and thermal measurements. See [fine-tuning methods](small-model-finetuning.en.md) and [edge transfer](edge-ai-transfer.en.md).

[Official evaluation](https://www.kaggle.com/competitions/gemma-4-developer-agent/overview/evaluation) · [Model and tool rules](https://www.kaggle.com/competitions/gemma-4-developer-agent/overview/model-selection-budget-and-harness-rules) · [Timeline](https://www.kaggle.com/competitions/gemma-4-developer-agent/overview/timeline)
