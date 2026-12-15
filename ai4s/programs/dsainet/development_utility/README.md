# DSAINet 九折完整方法效用开发

适用问题是完整方法在 BNCI2014001 的未见被试开发条件下是否值得复核。主比较为候选 P 对原生 B0，两至五个事前指定的配对 seed。完整方法效用的晋级只进入复核。需要同步区分机制时，另选适当的同期控制设计。

共享 5/2/1/1 角色表、cue4 资产、100 轮、B32 FP32、双源等权 T/E raw NLL 选择第 15–100 轮及最早并列规则。每个 seed 要对两臂完成九折。所有拟合记录、选点轨迹和权重封存后方可审计。九名被试均已暴露。逐人汇总，seed 为重复测量。保留原生的 Adam 配方；P 如需适配，当前入口支持冻结不同的学习率和权重衰减。两臂划分、训练批次和选模边界一致。完整方法的初始化可随结构不同。更多配方变化须核对相应运行入口。

## 准备入口

时间估算按共享预算规则给恢复留余量。如果估算已含同类余量或用户另定限额，可在预算中冻结实际还需的 `remaining_recovery_seconds` 与依据 `recovery_basis`，预检按该值计一次。

研究会话按现行 L2 准备本轮 brief 和标准新轮 draft，提供实际身份、治理绑定、authorization_transition、简报 SHA-256、执行时限和现有授权。draft 不复制旧 Run 的 authorization_transition。准备器读取已冻结数据合同的哈希、角色和数据身份。选择器、判决和资源字段随新合同绑定。

```powershell
python -B ai4s/programs/dsainet/development_utility/prepare_screen.py <draft.yaml> <new-contract.yaml>
python -B scripts/ai4s/transaction.py validate-new --contract <new-contract.yaml> --bundle-root .
```

draft 的专用字段如下。

- `source_screen.seeds`、`candidate_factory`（`src.models.ai4s.dsainet.<module>:<factory>`，调用 `factory(seed=seed)` 返回四类 torch 模型）、`recipes.P`（`lr`、`weight_decay`）及变化时的 `recipe_rationale`。将动态依赖列入顶层 `candidate_sources`。
- `source_screen.gates` 包含 `baseline_min_seed_acc_percent_exclusive`、`mean_p_minus_b0_acc_pp`、`harm_threshold_pp`、`max_people_at_or_beyond_harm_threshold`、`severe_harm_threshold_pp`、`max_people_at_or_beyond_severe_threshold`。各 seed 的配对方向严格为正。
- `source_screen.cost_plan` 包含 `fit_memory_commitment_mib`、`memory_estimate_basis`、`planned_unit_seconds`、`sustained_gpu_lanes`、`closeout_seconds`（包含审计过程采样等待）。另提供 `source_screen.pre_cuda_wait_seconds`、`node_timeout_seconds.smoke/screen` 与 `execution.transaction_timeout_seconds`。预算基于实际候选的生产形状、同类历史耗时及可持续并发，恢复余量沿共享规则。生产 smoke 仍校验完整进程显存、实际前反向和估算时限。

准备器输出草案。实际授权下按 Program 原流程冻结，再调用共享 `prepare_transaction_bundle.py` 组包。随后按现行登记、预检与派发规则执行。进入 screen 后沿共享 Lab10 容量策略运行拟合和审计。控制器通过精确 `DSAINET_NINE_FOLD_UTILITY` 分支从已验收回收件复算。判决输入仅允许 Run、合同关联身份和验收字段。首轮 B0 采用同期训练。

## 消费经登记的源侧配方

如果本轮承接源侧开发，在草案顶层填 `source_recipe_run_id`，并令 `authorization_transition.source_decision_record` 和 `source_evidence_ids` 绑定该源判决与 Evidence ID。两轮沿用同一科学问题、候选工厂及依赖、cue4 资产和源侧划分。草案可省略 `recipes.P`，有显式值时须与源侧选中值完全一致。

准备、冻结及组包核对正式源判决，并由原来源 Bundle 从已验收 intake 复算选择；只有 `RECIPE_SELECTED` 可交接。新合同固定来源和配方的哈希，下游拟合、审计及判读使用该精确合同。源配置仅用 001 的全局开发子集选择，被试在各折角色有交叉，后续仍是已暴露整法效用证据。此入口固定全局一套配方；逐折内层选择须另行设计。
