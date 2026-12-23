# RE：v16 主方法与选择性传播实验运行指南

## 1. 研究定位

唯一训练程序：`src/RE_DFG_v16_Paper.py`（普通、可直接编辑的 Python 文件，无 pyz、无运行时解包）。

SHA256：`0a8f228af4b78312c502730d700334c84b20353cb2d8050c8ffd9aab9ae303b4`

主方法固定为 `dfg_rel_no_structure`，即 CodeT5 + DFG 相关性表示 + 交叉置信度 + 预测一致性，去除伪标签筛选中的结构近邻一致性，保留 DFG 编码器。固定覆盖率 100% 为历史 v16 候选主方法。50%/70%/90% 与预设可靠性下限停止属于机制对照，不默认作为主方法。

本程序基于上传的 v16/v17 重建版，非丢失的原始源码。历史 F1=0.8449 不属于本程序的实际测量值。`paper` 为 Jupiter 重建对照，不是经验证的原作者代码复现。DFG 是 AST 标识符局部 def/use 近似，不是跨过程、路径敏感的精确静态分析。

可靠性分数保留重建公式：相关性置信度、交叉置信度、预测一致性及可选结构一致性的几何平均；固定覆盖率版本阈值为 min(0.6, Q90)。交叉置信度无符号，预测一致性也不保证两个辅助模型支持主 SVM 的类别，不将可靠性分数解释为已校准的正确概率。预设下限停止对照使用 tau=0.6，不放宽阈值；本轮没有合格样本时停止，并非经过验证的自适应最优停止算法。

## 2. 环境及输入

复用已有可工作的 Linux 或 Windows GPU Python 环境、真实 RE JSON、本地 CodeT5-base 模型、Solidity grammar。不要重新安装已验证可用的全部依赖。

原上传包的依赖清单：

```text
# Install only into a dedicated Jupiter environment; do NOT uninstall global packages.
# GPU PyTorch must be installed separately for the actual OS, Python and NVIDIA driver.
# Earlier working Transformers and Solidity grammar family, not latest arbitrary versions.
numpy>=1.26,<3
scipy>=1.11,<2
scikit-learn>=1.3,<2
transformers==4.46.3
tokenizers==0.20.3
huggingface-hub==0.26.5
tree-sitter==0.26.0
tree-sitter-language-pack==1.16.2  # Linux: also restore the previously downloaded native grammar
filelock>=3.12,<4
```

需要支持 StratifiedGroupKFold 的 scikit-learn（建议 >=1.1）。程序依赖 torch、numpy、scipy、scikit-learn、filelock、transformers、tokenizers、tree-sitter 及可用 Solidity grammar。真实 CodeT5 权重和 CUDA 需在服务器验证。

Linux 示例（按真实路径修改）：

```bash
cd /path/to/DFReL
export DFREL_PROJECT="$PWD"
# 若默认 grammar 路径已可用，可省略下一行；否则填入真实本地文件。
# export SOLIDITY_GRAMMAR="$PWD/parsers/libtree_sitter_solidity.so"
APP="$PWD/src/RE_DFG_v16_Paper.py"
DATA="$PWD/Jupiter_Data/reentrancy/data.json"  # 目录名沿用历史配置，可用 --data 指向任意位置
MODEL="$PWD/codet5-base"

# 使用服务器现有 GPU Python 环境；先激活它。
python "$APP" --help
python "$APP" profiles
python "$APP" self-test
```

复跑旧 850 条 RE 数据时，DATA 必须指向实际历史数据，而非随意替换为新数据。加载器拒绝重复 UID、重复规范化源码、未知标签和空代码。计划绑定代码、数据、模型及软件版本哈希。去重检查不能保证不存在语义近克隆。正式实验建议提供项目/克隆家族分组文件 `--group-map`（JSON 字典：UID -> group ID）；必须完整覆盖全部 UID。

## 3. 选择实验矩阵

| 矩阵 | 设置数 | 三次重复作业数 | 用途 |
|---|---:|---:|---|
| v16 | 7 | 21 | 用户要求的六种半监督版本 + 10%监督 |
| coverage | 5 | 15 | 50/70/90/100%固定覆盖率 + 可靠性下限停止 |
| paper-core | 13 | 39 | v16 + 同骨干监督/自训练/置信度与图边控制 |
| complete | 17 | 51 | paper-core + coverage（100%主方法去重） |
| low-label | 20 | 60 | 5种方法 × 10/30/50/70%真实标签 |
| full | 32 | 96 | complete + low-label 去重 |

建议先完成 v16 21 个作业，确认能否复现趋势。如果愿意一次冻结全部机制研究，直接运行 complete（避免重复训练100%覆盖率对照）。full 用于核心候选确定之后的完整研究，非必须立即启动的第一批训练。不同计划的成绩不能自动混用为一次受控实验。

## 4. 首先复核历史 v16 实验

`legacy-dev` 模拟上传重建版的固定 80/20 划分：外层测试集相同，训练集十等分中分别取第 0/1/2 个分区作为约10%真实标签。因此不是独立三折交叉验证，而是三次标注子集实验。既往已看过成绩的 RE 数据只能用作开发/验证。

```bash
PLAN="$PWD/Results/RE_v16_dev_plan"
SEALED="/private/RE_v16_dev_labels"
REPORT="/private/RE_v16_dev_results"

# 三个目录均须新建，且不互相嵌套。
python "$APP" plan \
  --data "$DATA" --model "$MODEL" --dataset-name RE \
  --protocol legacy-dev --matrix v16 --budget fast \
  --seed 42 --split-seed 666 --fold-ids 0,1,2 \
  --out "$PLAN" --sealed "$SEALED"
```

`fast`：对比学习每轮最多20 epoch，采用历史训练损失早停逻辑；最终检测训练50 epoch；CodeT5 最大1024 token；DFG 最大64节点；有效 batch 8；微批次4。`paper` 为50 CL/50 detector训练预算，不意味着严格复现原作者方法；需要显式指定折号。所有对照按冻结设置使用相同的数据与基础训练配置，实际训练轮数和优化步数随方法变化。

若显存不足，在计划生成前添加 `--cl-micro-batch 2 --cls-micro-batch 2 --gradient-checkpointing`。改变设置必须新建计划，不能继续旧 checkpoint。

双 GPU（每个 GPU 独立运行不同作业）：

```bash
mkdir -p "$PLAN/logs"
CUDA_VISIBLE_DEVICES=0 python "$APP" run --plan "$PLAN" \
  --num-shards 2 --shard-index 0 --resume >"$PLAN/logs/gpu0.log" 2>&1 &
PID0=$!
CUDA_VISIBLE_DEVICES=1 python "$APP" run --plan "$PLAN" \
  --num-shards 2 --shard-index 1 --resume >"$PLAN/logs/gpu1.log" 2>&1 &
PID1=$!
S0=0; S1=0
wait "$PID0" || S0=$?
wait "$PID1" || S1=$?
echo "gpu0=$S0 gpu1=$S1"
test "$S0" -eq 0 && test "$S1" -eq 0
python "$APP" status --plan "$PLAN"
```

单 GPU：`python "$APP" run --plan "$PLAN" --resume`。

训练命令不需要 sealed 目录，也不读取隐藏标签。实际应由数据管理员持有原始标注数据与 SEALED，训练账户只读公共计划与源码模型，并可写作业目录。公共计划包含各重复实验的初始真实标签集合；训练程序只使用当前作业的集合，但单个公共目录不是防止人为跨折查看标签的安全沙箱。独立评分须在全部已冻结作业完成后进行。

独立评分账户：

```bash
python "$APP" score --plan "$PLAN" --sealed "$SEALED" --out "$REPORT"
```

只有全部盲预测完成才评分。结果目录应为新的独立目录。程序检查文件内容与收据哈希一致性，用于发现意外变更，不是防恶意伪造的数字签名。

SVM+ISD 的原方法/DFG 对照可能无法推进；保留原逻辑，达到停滞限制时报错且不生成正式结果。不能以强行标注或静默丢弃失败作业来补齐表格。若真实运行出现这种情况，需要如实报告失败并重新定义全部受控实验的协议。

## 5. 完整消融和选择性传播

若从零开始，建议把上一节 `--matrix v16` 改成 `--matrix complete`，使用新的 PLAN/SEALED/REPORT 路径，其他命令相同。

- v16 组：paper、dfg、dfg_reliability、dfg_rel_no_agreement、dfg_rel_no_cross_conf、dfg_rel_no_structure、supervised10。
- 新增同条件对照：DFG监督、源码置信度自训练、DFG置信度自训练、DFG仅相关性置信度、源码仅相关性置信度、去除DFG消息边。
- 固定覆盖率目标为 ceil(initial_U × coverage)，当最后一轮候选超过剩余配额时按可靠性稳定降序截断。612个U时为306/429/551/612。由于向上取整，实际覆盖率可略大于名义值。100%使用原有全量传播逻辑。
- 下限停止策略保持固定可靠性阈值0.6；不达阈值的样本不进入最终检测训练；不读取隐藏标签。它可能只接收很少样本，也可能一个都不接收，这同样是有效的实验结果。
- 标准置信度自训练独立对照采用0.95阈值、最多3轮；每轮默认5 epoch，再进行最终检测训练。

固定覆盖率并非最终算法超参数选择的证据。先在开发数据上比较、确定方法，再冻结独立测试条件，不能从独立测试结果中选择最好的覆盖率。

## 6. 独立外层折与最终独立测试

如果希望使用真正的外层三折，在新的开发实验中使用 `--protocol outer-dev --outer-folds 3 --fold-ids 0,1,2`。提供完整 `--group-map` 时按项目/克隆家族分组，否则仅进行分层。外层每折测试样本不相交；已被研究使用的 RE 数据仍是开发数据。

真正的独立最终评价使用此前未用于任何模型/阈值/方法选择的新标注测试集：

```bash
FINAL_PLAN="$PWD/Results/RE_final_plan"
FINAL_SEALED="/private/RE_final_labels"
FINAL_REPORT="/private/RE_final_results"
NEW_TEST="/private/unseen_RE_test.json"
python "$APP" plan --data "$DATA" --test-data "$NEW_TEST" \
  --confirm-unseen --model "$MODEL" --dataset-name RE \
  --protocol independent --matrix paper-core --budget fast \
  --fold-ids 0,1,2 --out "$FINAL_PLAN" --sealed "$FINAL_SEALED"
python "$APP" run --plan "$FINAL_PLAN" --resume
python "$APP" score --plan "$FINAL_PLAN" --sealed "$FINAL_SEALED" \
  --out "$FINAL_REPORT"
```

根据已冻结研究设计选择需要的矩阵（如 complete）。独立协议的三个编号是训练标注重复，测试集固定。`--group-map` 对独立协议使用带 `train:` / `test:` 前缀的 UID，且训练、测试的项目组不得交叉。未提供组信息时只能保证规范化源码重复检查，不能宣称项目级隔离。分类阈值默认0.5；不能使用 FINAL 标签调阈值。

低标签对照可在开发或独立计划中使用 `--matrix low-label`（10/30/50/70%，嵌套真实标签集合）。由于分类分层及整数取整，报告实际标注比例。

## 7. 输出文件

独立评分统一生成：

- `table1_main_performance.csv`：10%标签主结果，P/R/F1/Accuracy/AP/MCC 均值及样本标准差。
- `table2_reliability_ablation.csv`：可靠性组件和相关性置信度对照。
- `table3_coverage.csv`：固定覆盖率及下限停止对照。
- `table4_low_label.csv`：实际已有标注预算结果。
- `table5_efficiency.csv`：训练、推理耗时、显存和尝试的优化步数；AMP跳过的更新不等同于成功步数。共享预处理/缓存不纳入单模型训练时间，另在运行日志记录。
- `table6_pseudo_quality.csv`：伪标签覆盖率、F1、准确率、接纳数等。
- `table7_supervision_controls.csv`：监督/半监督对照。
- `pseudo_rounds_scored.csv`：逐轮阈值、单轮及累计F1、接纳数、剩余U、类别及混淆矩阵。
- `pseudo_coverage_checkpoints.csv`：按达到10/30/50/70/90/100%覆盖率的轮次对齐。
- `pseudo_early_late.csv`：前后期准确率/F1、累计F1峰值与最终值、阈值变化。跨50%覆盖率的整轮归入前期，不拆分同一轮；无后期样本的指标留空。
- `dataset_splits.csv`、`per_fold.csv`、`all_summary.csv`、`pr_curve.csv`、`paired_effects.csv`、`paired_independent_bootstrap.csv`、`report_receipt.json`。

单轮没有正例或没有接纳样本时，F1的解释需结合支持数与准确率；没有接纳样本的伪标签指标不填虚构的0。独立测试Bootstrap是固定训练模型下对测试样本/项目的条件不确定性估计，不估计全部训练随机性；重复折差异只作描述性分析。输出空表表示所选矩阵没有对应实验，不代表结果为零。

外部作者方法可以通过以下命令取得相同输入，只有初始 L 含标签：

```bash
python "$APP" export-fold --plan "$PLAN" --fold 0 --label-fraction 0.1 \
  --out "$PWD/author_inputs_RE_fold0"
```

实际 Clear、Peculiar、Jupiter 作者仓库的训练适配及其预测的独立评分不在当前上传源码内；本文件不假装已完成这些外部方法的正式复现。正式投稿仍需补充可信的同数据、同标注预算的外部方法结果，尤其是原作者 Jupiter 实现。

## 8. 已完成的程序验证及限制

- Python语法检查通过。
- 17个合成设置完成训练、盲预测、独立评分和汇总。
- 在相同微型编码器、样本和随机种子下，候选主方法100%/50%覆盖率、Jupiter重建对照、DFG对照，与上传重建代码的伪标签序列及预测概率完全一致。
- 固定覆盖率精确计数、未标注样本不进入最终训练、已完成作业跳过、模拟中断恢复一致、全矩阵评分门槛、预测文件意外修改检测通过。
- 96作业矩阵与嵌套标注计划检查通过；6个独立协议合成作业、分组隔离和配对Bootstrap测试通过。
- 未验证真实Solidity grammar、真实CodeT5权重、真实RE数据、CUDA完整训练、原作者代码或F1提升。所有合成分数只用于程序测试，不得写入论文。

先将 v16 开发结果与历史结果核对；若主方法在相同数据和划分上无法复现优势，不应仅凭历史均值继续声称性能提升。
