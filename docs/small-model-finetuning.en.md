# From one LoRA run to small-model fine-tuning

[中文](small-model-finetuning.md) · [Experimental basis](experiments-20261124.en.md) · [Edge transfer](edge-ai-transfer.en.md)

This guide draws on both the engineering successes and negative results of a 31B agent experiment. The experimental sequence, diagnostics and stopping criteria transfer; the complete parameter recipe does not. This repository has not completed a small-model training run. The following is a design basis, not a validated small-model recipe.

## 1. Identify the problem before choosing a method

| Method | What changes | Required condition |
|---|---|---|
| Prompt and tool interface | Input representation, operational constraints and feedback | The model has the ability but the workflow or interface fails |
| Retrieval | External material available to the current request | Missing, updateable knowledge is the main issue |
| SFT | Outputs supervised by demonstrations | Correct demonstrations represent the actual input distribution |
| Preference training | Preference for chosen over rejected behavior | Both are comparable in the same context and labels are reliable |
| Distillation | A student learns from teacher outputs or behavior | Teacher examples can be validated and student capacity fits the task |
| Quantization | Numerical representation and execution of weights or activations | The target backend supports it and regressions are acceptable |

LoRA is a parameter-update method, not a task objective or a base-model compression algorithm. It can be combined with SFT or preference objectives. QLoRA generally involves low-rank training on a quantized base; this does not imply compatibility across all INT4 formats, exports and runtimes. The custom CT W4A16 trainer in this experiment is not a generic NF4 recipe.

The reading-interface change mitigated path errors, whereas adding LoRA solved no additional task in the four-task batch. Classifying failures before selecting an intervention matters more than training merely because traces exist.

## 2. A minimal learning cycle

Start with a narrow task whose inputs are short, outputs are objectively testable and distribution resembles intended use. Constrained field extraction, device-state classification and structured command generation are example task shapes, not projects already selected or started.

1. Define inputs, expected outputs and failure rules. Separate semantic errors, format errors, execution failures and refusals.
2. Freeze a no-adapter baseline with model version, template, sampling and evaluator. Measure it before assuming adaptation is necessary.
3. Split by source or task into training, development and final test groups before creating derived examples. Rewrites, conversation fragments and repeated templates from one source must not leak across groups.
4. Inspect individual examples, then the distribution: independent sources, labels, lengths, hard cases and missing cases. Example count and independent-task count are different measures.
5. Run short training with representative long inputs. Check supervision boundaries, real gradients, updates, saving and reloading. Deliberately overfitting a tiny dataset can check implementation, not generalization.
6. When good demonstrations are available, small-scale SFT can provide an interpretable comparison. Add a preference objective when behavioral comparisons and reliable labels justify it. This is not a requirement that every task first undergo SFT.
7. Compare the baseline and adapter on fixed tests, then rerun evaluation in the deployment backend. Keep the baseline if there is no net benefit; additional epochs do not resolve an unsupported conclusion.

Dataset size, rank, learning rate, context length and epoch count follow task and hardware experiments. Rank 32, 31 pairs and 2 epochs from this run are not universal starting values.

## 3. Data and supervision failure modes

- Context consistency: preference alternatives must refer to the same real state. Reasoning that asks to read a file paired with a chosen action that submits a patch teaches conflicting behavior.
- Realistic negatives: synthetic bad escaping or paths can supplement real failures, but ease of generation should not determine the dataset distribution. High synthetic-validation accuracy does not replace task success.
- Template agreement: training and deployment must align roles, tool schemas, argument types, control tokens and reasoning settings. Similar rendered strings are not sufficient.
- Explicit masks: inspect which tokens contribute to loss, nonempty lengths and boundaries. This run supervised only the final tool call, not complete reasoning or repair strategy.
- Current failure distribution: after changing prompts or interfaces, recheck whether old defects still occur. Errors already fixed by engineering should not dominate training.
- Group-level independence: eight of nine validation pairs came from one task, so 8/9 is weaker evidence than results from nine independent tasks.

Retain data provenance, terms and generation procedures. Test answers belong in independent scoring, not agent inputs, demonstrations or task-ID-specific rules.

## 4. What a runnable training job must establish

Use a supported stack for the selected model first. Write custom quantized layers or backward passes only after demonstrating a compatibility gap. Custom engines add responsibility for buffers, scaling, RNG and numerical agreement.

```text
Training peak memory includes:
base weights and quantization metadata + adapter parameters and gradients
+ optimizer state + activations and temporary workspaces + framework overhead
```

File size is not peak memory. Aggregate capacity across GPUs does not prevent one GPU from running out. Test representative long inputs, backward passes and optimizer updates in the actual process, not just model loading.

Save the adapter, optimizer, progress, RNG and model/data/template configuration. Complete a new snapshot before switching its pointer. Read it back, then test actual interrupted-run recovery. Successful writing, readable state and numerically equivalent resumed training are three separate claims. This run recovered complete final state but did not test real 31B recovery in a fresh session.

With a zero-initialized LoRA B, an initially zero A gradient can be expected. Check A/B gradients and changes after the second update. Low loss, nonzero gradients and exported weights each establish a different layer of functionality.

## 5. Evaluation and stopping criteria

| Layer | Establishes | Does not replace |
|---|---|---|
| Structural and training checks | Data, masks, gradients and saving function | Deployment or task quality |
| Free-generation probes | Output format, arguments and behavior change | Real task success |
| Paired end-to-end evaluation | Pass/fail changes under fixed conditions | Generalization to uncovered tasks |
| Deployment-backend regression | Quality after export, quantization and device execution | Sustained operation and energy measurements |

Change one major factor at a time and record both gains and losses: newly solved tasks, regressions, empty outputs, timeouts and resource cost. Task success is primary; call count, loss and tokens per second help explain it.

Calibrate agent validators as well. An unfixed repository should fail for the target defect, and a known correct patch should pass. Imports from an old installation, missing dependencies or a failing reference patch are environment concerns to separate first. Freeze generated outputs before repairing validation; do not substitute newly generated answers into the old experiment.

Pause expansion when labels conflict with context, the baseline is unreproducible, the adapter is not actually active, formatting improves without net task gains, solved tasks regress, lengthy output causes timeouts, or the test set is repeatedly used for tuning. Pausing means the current evidence does not justify further investment, not that the method can never work.

## 6. Records worth retaining

Retain the task definition, grouped data splits, baseline, training configuration, actual devices and peaks, mask examples, checkpoint recovery test level, deployment format, per-task outcomes and failure reasons. Label numbers as measured, estimated or untested.

The reusable asset is a runnable, credible evaluation cycle rather than a supposedly optimal hyperparameter set. Edge applications additionally need [device acceptance tests](edge-ai-transfer.en.md). A trainable small model is not proof of a stable product on the target hardware.
