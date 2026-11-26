# Gemma 4 Developer Agent

[English](README.en.md)

Gemma 4 软件修复 Agent 的配置、打包工具与实验记录。除了比赛结果，本仓库整理了量化基座上的 LoRA 训练、工具调用评测，以及把这些经验迁移到小模型和端侧推理时需要重新验证的条件。

## 先读什么

- [2026-11-24 训练与对照实验](docs/experiments-20261124.md)：训练完成了什么，哪些指标没有转化成解题收益。
- [小模型微调方法](docs/small-model-finetuning.md)：从任务、数据、训练到评测的最小闭环。
- [边缘 AI 迁移边界](docs/edge-ai-transfer.md)：小模型、微调、量化和端侧部署分别解决什么问题。
- [早期工程记录](docs/engineering-notes.md)：上下文窗口、源码导入与验证环境问题，保留原始历史。

## 结果快照

北京时间 2026-11-26 15:20 查询；状态不是实时更新。

| Kaggle 版本 | 配置 | 公榜 |
|---|---|---:|
| V6 / V7 | 31B，无 LoRA，六工具 | 0.15 |
| V8 | 同一 31B，五工具范围读取，第二轮 rank-32 LoRA | 0.13 |
| V9 | 与 V8 相同的五工具、提示、采样和预算，不挂 LoRA | 已送评，待出分 |

四道开发题中，六工具基座、五工具基座、五工具 LoRA 的原始整组通过数分别为 1/4、2/4、2/4。其中一道题连参考补丁也有旧测试失败，须单列验证环境问题。现有结果没有证明 LoRA 独立提高了解题数；V8 比 V7 低，但两版同时改变了工具读取方式和权重，不能只把差异归因于 LoRA。逐题结果、限制和提交号见[实验记录](docs/experiments-20261124.md)与[机器可读摘要](experiments/2026-11-24/summary.json)。

## 仓库里的代码是哪一版

`submission/` 和 `notebooks/` 仍是 2026-11-18 的早期 12B 多工具与子代理实现。它们用于理解声明式配置和本地控制流程，不是 V7、V8 或 V9 的发布源码。此轮更新的是实验文档与摘要，没有把旧配置静默替换为新候选。

仓库尚未包含最终 31B 训练器、完整训练数据和逐步轨迹，因此不能只靠本仓库独立重现后续训练。本仓库也没有已验收的小模型训练或端侧部署实现。

| 位置 | 用途 |
|---|---|
| `submission/` | 早期 Agent 配置、提示和子代理 |
| `scripts/package_submission.py` | 无 GPU 的结构检查与 ZIP 打包 |
| `notebooks/` | 早期 19 单元 Kaggle Notebook |
| `tools/` | 独立 Edge、CDP 与 Notebook 操作工具 |
| `experiments/2026-11-18/` | 早期评测汇总和模型生成补丁 |
| `experiments/2026-11-24/summary.json` | 后续训练、两题及四题对照的整理摘要 |
| `docs/` | 实验分析、可复用方法和部署边界 |

## 本地打包

在仓库根目录用 PowerShell 和 Python 3.10 或更新版本执行。打包器只使用标准库，不需要 GPU；默认输出路径如已存在会被覆盖，需保留旧包时指定新路径。

```powershell
python scripts/package_submission.py
```

这会打包当前 `submission/`，不会生成 V9。可以仅改变配置里声明的模型别名：

```powershell
python scripts/package_submission.py --model gemma-4-31b-it-qat-w4a16-ct --output dist/submission-31b.zip
```

该参数不下载或转换模型，不训练或挂载 LoRA，也不使早期配置等价于后续比赛版本。`--source` 可指定另一个配置目录；显式相对路径按命令的当前目录解析，未传参时默认源目录与输出目录按脚本所在仓库定位。

结构检查覆盖文件扩展名、符号链接、根配置、`!include` 路径与展开大小，不代替官方解析器、真实模型路由和仓库测试。运行 Notebook 的推理单元另需比赛模型、离线依赖及对应 GPU 环境。

## 使用边界

- 生成 ZIP、保存 Notebook Version、正式送评和得到成绩是不同步骤。
- CPU 打包不需要启动模型。四卡训练成功不代表同一方案可在单卡或移动设备运行。
- 任务成功率、端到端耗时、内存和能耗分别测量，不用 loss 或 tokens/s 替代用户任务结果。
- [进程与控制端排查](docs/orphan-process-troubleshooting.md)是历史操作参考；停止或重启前先确认会话归属和运行中任务。
- 仓库当前没有 LICENSE 文件。比赛数据、模型与第三方素材的使用范围按各自条款确认；公开可读不等于已经授予任意再分发许可。
