# DSAINet 源侧训练配方开发

适用于一个已定义的架构及一个可检验的训练问题。此入口在指定 BNCI2014001 cue4 context 内只拟合该架构并比较源侧 NLL。该人群已经暴露。选出的配方可供后继全九折开发比较冻结，不能据此宣称留出人效用、机制支持或独立确认。

## 准备及运行

1. 在本轮 brief 说明训练瓶颈、可能改变判断的观察、与换题相比的投入价值和停止依据。按标准新一轮 draft 写入真实治理绑定、研究身份、源证据、简报哈希、预算和授权范围，允许的研究阶段为 `DSAINET_SOURCE_RECIPE_V1`。
2. 在 `source_screen` 指定受限命名空间的 `candidate_factory`、`pre_cuda_wait_seconds` 和 `cost_plan`。成本与显存字段沿[九折完整方法入口](../development_utility/README.md)。动态候选依赖由顶层 `candidate_sources` 列出。节点时间上限由 `node_timeout_seconds.smoke/screen` 与总时限 `execution.transaction_timeout_seconds` 固定。
3. 在 `source_recipe` 固定升序唯一的 `contexts` 和 `seeds`、`recipe_order`、`recipes` 及 `selection_rule`。例如两个配置 ID 为 `R00`、`R01`，对应不同的 Adam `lr` 和 `weight_decay`。规则指明 `reference_recipe_id`、相对参考配方的最低平均改善 `min_mean_improvement_nats` 以及至少多少配对单元须严格改善 `min_improved_cells`。此次生产入口固定训练长度、batch、数据和选模方式。更广的优化器或训练配置需要单独验证生产接口。
4. 在仓库根目录运行 `python -B ai4s/programs/dsainet/development_recipe/prepare.py SPEC.json PREVIEW.yaml`，再用共享 `transaction.py validate-new` 核对。准备器仅输出草案。后续按 Program 的原冻结、组包、登记及授权流程办理。生产预检使用预先指定的首个 context，实际 GPU 峰值、预算与任务占用按共享规则核查。

## 选择、封存与后继身份

同一 context、seed 下各配方使用相同划分、标准化、初始化和批次顺序。每个拟合单元只用合法的五人拟合和两人选点，以第 15–100 轮等人权 T/E raw NLL 的最早最低点为实测分数。所有拟合、轨迹和 checkpoint 哈希封存后才完成本 Transaction。没有审计任务。精简回传保留拟合回执、选点轨迹、封存清单和预算记录。权重实体保留在原 Run。

分析器从已验收的精简回收件复算每个单元的选中 checkpoint、验证配方哈希及配对闭集，再比较事前指定的最低改善与一致性边界。多个配置符合时，选择平均源侧 NLL 最低者；完全并列沿先前冻结的 `recipe_order`。没有合格的替代配方时返回 `STOP_NO_RECIPE`。有效的停止与选择均登记为 `DIAGNOSTIC_COMPLETE`，具体结果保存在判决的 `round_result.recipe_selection`。

后继效用合同使用单一固定配方时绑定该来源回执，固定源码及相容的训练身份，再按原九折效用入口完成同期 B0/P 比较。该结论仍是已暴露开发证据，因为本次源侧 context 与全九折的被试角色会交叉。如果要评价逐折合法选型规则的外推能力，需要另立逐 context 做配置选择的协议，现入口只支持选定全局配方。
