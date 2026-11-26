# Small-model adaptation and edge AI

[中文](edge-ai-transfer.md) · [Fine-tuning methods](small-model-finetuning.en.md) · [Experimental basis](experiments-20261124.en.md)

Small describes model capacity, fine-tuning describes task adaptation, and edge AI describes where computation runs and which constraints it faces. These can be combined but are not interchangeable: a cloud-trained small model can run on a device; an edge model may need no fine-tuning; edge AI also includes classification, vision, speech and time-series models rather than only language models.

This project tested 31B training and agent inference on four cloud L4 GPUs. It did not test phones, embedded GPUs, NPUs or microcontrollers, and provides no measured edge-device power, sustained latency or thermal results.

## 1. Different optimization targets

| Direction | First question | Primary measures |
|---|---|---|
| Small-model adaptation | Is it more reliable than the original on the defined task? | Unseen-task success, error types, regressions |
| Large-model agent | Can it finish within tool and time budgets? | Task success, tool correctness, end-to-end cost |
| Edge inference | Can the device sustain quality within its resource limits? | Quality, memory, startup, latency percentiles, energy, temperature |
| On-device training | Can the device safely support updates and saved state? | Training peak, energy, recovery, data and update security |

Training on a more capable machine and then deploying inference can make variables easier to isolate. This is a proposed experimental separation, not a deployment already completed here, nor a claim that on-device training is never appropriate.

## 2. Training artifacts are not deployment artifacts

LoRA reduces the parameters updated during training; the base still needs storage and execution. A 3 KB no-adapter competition package instructs a service to load a model; it is not a 3 KB model. A several-hundred-megabyte adapter does not contain the full 31B base either.

The target runtime may support dynamic adapters, require merged weights, or reject particular projections or quantization formats. Merging requires the correct base and a supported representation; adding deltas directly to arbitrary packed INT4 bytes is invalid. Evaluate again after merging, converting or requantizing. Two formats both labeled four-bit need not share layouts, kernels, grouping or numerics.

Choose a backend that supports the target architecture and device before deciding how to export the adapter. A filename extension does not establish executability. CPU fallbacks can allow startup while missing latency or power requirements.

## 3. Resource accounting must be repeated

```text
Inference peak memory includes:
runtime weights and quantization metadata + KV cache or model state
+ intermediate activations and workspaces + tokenizer/runtime/application overhead
```

Parameter count multiplied by bit width estimates only part of the weight payload, not total peak usage. KV cache depends on context, batch, precision and architecture; hybrid attention should not be forced into one universal formula. For GPUs or NPUs sharing system memory, distinguish physical capacity, reserved memory and application peak.

Measure task completion time, including preprocessing, retrieval or tools, loading, prefill, decoding, postprocessing and validation. Steady-state tokens per second is insufficient; loading and prefill can dominate short-output tasks. Sustained mobile workloads may throttle due to temperature and power policies.

A larger model is not automatically better. Define acceptable accuracy and failure handling first, then compare feasible alternatives on resource cost. If a small classifier or rules reliably solve the task, generative modeling is not required merely to call the system edge AI.

## 4. Two-stage regression separates adaptation from conversion

1. Compare the same base with and without the adapter in the training backend to establish task benefit.
2. Compare the deployed baseline and adapted model in the device backend on the same tests with equivalent settings.
3. Record adaptation benefit separately from backend-conversion loss. Explicitly identify differences in tokenizer, template, stopping rules and quantization rather than calling every change a LoRA effect.
4. Test actual device inputs, disconnection, concurrent load, long context and sustained operation. Include fallback and update rollback, not just one best-case speed result.

A minimal record includes device and system, runtime version, model and quantization, template, context and batch, input/output lengths, cold/warm start, task success, p50/p95 latency, peak memory, energy measurement method, sustained load and temperature. Leave energy blank when power was not measured; utilization or rated TDP is not measured energy. Tail percentiles require enough requests and a reported sample count; one or two runs cannot estimate stable p95 latency.

## 5. What transfers and what must be retested

Transferable methods: establish a baseline, split data by source, align supervision and templates, verify the real model route, freeze outputs before calibrating validation, isolate variables, record artifacts and recovery levels, and measure quality alongside cost.

Retest model selection, rank and projections, quantized training stack, export route, operator coverage, KV cache, long-input peak, startup, sustained performance, energy and thermals. Avoiding Gemma 31B `k_proj`, custom CT backward passes, vLLM routing and four-GPU partitioning are not universal edge optimizations.

A successful edge experiment means stable completion of predefined real tasks within device limits, not merely converted weights or one generated sentence. This document provides an acceptance method, not a support claim for any device.
