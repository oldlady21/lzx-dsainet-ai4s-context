# DSAINet 九折 B0 精确复用资格

**当前状态（2026-12-16）**　新立普通九折按[九折效用 v2](../development_utility_v2/README.md#b0-部分复用)默认从含完整运行凭据的 filter-covariance-contrast 轮复用 12 格 B0。[专项逐格对照](../../../_work/dsainet_checkpoint_fairness_20261216/baseline_map.csv)中，四格轨迹分叉、两格同权异输出，六格均排除复用。原参照继续用于跨轮一致性检查。双选点专项仍须完整同期 B0。下面保留早期资格核查，来源以当前入口及新合同为准。

本次核查使用已结案并验收的 BNCI2014001 cue4 数据、九个 5/2/1/1 开发 context、seed 0/1、100 轮 FP32 拟合和 15–100 双源选模。建议将末次同滤波组差分 Run 的 18 个原生 B0 单元列为首选参照资产，来源为 [冻结合同](../research/dsainet-tokenizer-pair-differential-r1.yaml)、[正式判决](../research/dsainet-tokenizer-pair-differential-r1_decision.yaml) 和 [原精简 intake](../../../../results/logs/remote/2026-12-09_dsainet_tokenizer_pair_differential_r1-full-w1/ANALYSIS_INTAKE.json)。记录中的 B0 为原生实现。后续研究先按所选问题与协议过下面的资格核对，再登记实际实跑数和复用数。

## 离线回放

从 `ai4s/` 运行：

```powershell
python -B programs/dsainet/baseline_reuse/verify.py --known-runs
```

程序按 Evidence Index 找到唯一冻结合同和原判决，通过 transaction 的 `verify_intake` 核对 Run、合同、标记、manifest、闭集和实际文件 SHA-256。逐 seed 与 context 比较实际拟合、源选模和审计角色，检查预处理数据与标签、原生源文件、配方、初始化、batch 序列、标准化、完整选模轨迹、封存 checkpoint 和 T/E 预测。对 18 个单元全部匹配的来源，原分析器读取源 Run 的 36 份预测；原目标接收包、权重封存和其他臂保持原样。逐试次纠错与误改、逐人风险、各 seed 和总体指标及正式判决与原回放完全一致。工具不写回研究记录。同一命令可用一个或多个 `--source-run` 核查其他已结案来源与该参照的匹配情况。

| 对比来源 | 18 个精确单元 | 冻结回放 | 资格差异 |
|---|---:|---|---|
| [同刻共波动读出](../research/dsainet-coscale-readout-r1_decision.yaml) | 18 | 完全一致 | 核对的合同基线身份和产物均匹配 |
| [粗支跳连带宽](../research/dsainet-coarse-skip-bandwidth-r1_decision.yaml) | 18 | 完全一致 | 核对的合同基线身份和产物均匹配 |
| [跨支 FFN 门控](../research/dsainet-inter-ffn-cross-gate-r1_decision.yaml) | 18 | 完全一致 | 核对的合同基线身份和产物均匹配 |
| [跨头共识新窗复核](../research/dsainet-inter-head-consensus-recheck-v1_decision.yaml) | 18 | 完全一致 | 冻结 B0 revision 指向共同 wrapper。实际产物复现，严格复用需显式映射旧 revision |
| [跨支消息参照](../research/dsainet-inter-value-reference-r1_decision.yaml) | 17 | 未放行整矩阵替代 | `B0_s0_t7` 的轨迹、选点、权重和预测不匹配。两轮 CPU 兼容记录均显示 PyTorch 1.13.1+cu116，差异成因未定 |
| [跨头共识旧窗](../research/dsainet-inter-head-consensus-r1_decision.yaml) | 未比较 | 拒绝 | 原 1–100 轮可选，不符合 15–100 轮身份 |

另外验证了不同解释器、改变 B0 配方、CO 身份和缺少 E 会话预测的反例。执行器和解释器入口属于必要身份检查。历史回执未保存足以逐任务核对整个 PyTorch/CUDA、GPU 和数值配置的统一指纹，历史精确输出验证只覆盖已核查资产。重复得到同一 B0 输出不能增加研究重复数。

## 新合同如何使用

- **样本级审计预测。** 精简 intake 保存了源 B0 的 T/E 行身份、标签、logits、拟合回执和选模轨迹，支持本次离线回放。未来跨 Run 消费须把来源合同、Run、验证标记、manifest 和各单元的证据哈希绑定到目标合同，由实际分析器重新核查相同数据角色与比较分母。只拿 B0 平均分无法做配对。
- **拟合和权重。** 本次核对的精简 intake 中，18 个 B0 checkpoint 有原 manifest 绑定的哈希，本地没有权重文件。如果要减少拟合但仍现场审计，先在获准的留存端对权重实体逐项核对。若既没有合格预测复用入口，也没有可加载且匹配的权重，按同期 B0 计入拟合和审计。
- **源和目标身份。** 重新确定本轮规范 B0 的输入、数据与预处理、模型实现、折/seed、训练配方、初始化与 minibatch 随机流、标准化、数值环境、选模、审计及选择暴露。若本轮出于公平性给 B0 新配方，旧配方资产不抵扣。新增 seed 或 CO 需独立寻找同协议资产或获取新的匹配参照。
- **实际启动前。** 历史资格与新合同、原协议许可及授权分别核对。按合同中的 `exact_reference` 和实跑任务表计费。来源缺失或不适用时冻结全量合同。所有旧合同维持原绑定。
