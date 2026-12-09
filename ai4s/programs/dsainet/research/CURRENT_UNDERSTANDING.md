# DSAINet 当前研究认识

## 当前研究判断

尚未确立能独立支撑论文的第一项结构创新。跨支条件化 FFN 门控在九人开发筛查登记 NO_SIGNAL，关闭该固定实例。此前跨支消息同刻参照、粗支跳连低通、双尺度同刻共波动读出和跨头共识调节复核均已登记 NO_SIGNAL。动态运行状态以 State 为准。[跨支 FFN 门控判决](dsainet-inter-ffn-cross-gate-r1_decision.yaml) · [跨支消息同刻参照判决](dsainet-inter-value-reference-r1_decision.yaml) · [粗支跳连判决](dsainet-coarse-skip-bandwidth-r1_decision.yaml) · [共波动读出判决](dsainet-coscale-readout-r1_decision.yaml) · [跨头共识复核判决](dsainet-inter-head-consensus-recheck-v1_decision.yaml) · [State](STATE.yaml)

## 基模设计先验

原论文的 Fine／Coarse 分支从同一输入构建不同时间感受野，intra 后的 inter 执行跨注意力交互。尺度差异不能直接赋予生理功能。论文的双向交互、共享评分与回注标量的必要性尚未由单项消融分别识别。本地实现、窗口、规范宿主及实际读出须按具体合同核对。论文陈述、解读、本地行为和实验效用各自保留边界。[作者论文](../../../../refs/paper-cards/dsainet/DSAINet-paper.md) · [X-Ray](../../../../refs/paper-cards/dsainet/DSAINet-paper-xray.md) · [综合笔记](../../../../refs/paper-cards/dsainet/DSAINet-note.md)

## 宿主与数据边界

以规范原生 DSAINet B0 为当前开发比较对象。BNCI2014001 cue4 九折的拟合、源选模、开发审计及排除人按具体冻结协议确定。旧 P0 的窗口、训练与选模身份与现行 B0 不自动等同。九人反复用于开发，不能将新 seed 作为新被试确认。模型构造与证据入口见 [L3](../PROJECT_PROMPT_v4.3.md) 和 [Evidence Index](EVIDENCE_INDEX.yaml)。

## 主要认识与反例

### 结构初筛中哪些优势值得复核

共用空间组合投影曾在 seed 0/1 通过九折开发门，对 B0 为 +2.56 pp，对同初值独立更新的控制为 +2.91 pp。去掉 A08 后对 B0 仅 +0.11 pp；三个新 seed 上对 B0 为 −0.334 pp。保留原初筛通过和复验失败两个判断。这样可以区分首轮是否值得复核，与该结构是否已有稳定效用。[首轮逐人结果](serial_screen_v42_20261201c/repair_c0/analysis/SUBJECT_RESULTS.md) · [复验报告](spatial_projection_replication_20261202/analysis/REPORT.md)

粗支交互前直达读出相对对称细支控制在两轮中均占优（+3.13、+1.56 pp），相对 B0 却从 +2.97 变为 −1.59 pp，复验中 A08 平均回撤 13.31 pp。分散组间接线相对集中控制也两轮均值占优，但对 B0 的方向未跨 seed 复现。在结构选择中同时使用原生宿主和解释该机制的对照，保留每名被试的风险；仅战胜较弱的结构变体不足以替代原生净效用。[粗支首轮](serial_screen_v42_20261204c/analysis/REPORT.md) · [粗支复验](intra_direct_readout_replication_20261204/analysis/REPORT.md) · [组间接线复验](group_route_replication_20261204/analysis/REPORT.md)

### 粗细表征与交互

粗支跨头共识调节的 P−B0 在 seed 0/1 分别 +4.07／+3.28 pp，九人开发均值 +3.67 pp。P−等熵控制为 −2.64／+7.66 pp，机制对照双 seed 同向门未过。个体均值风险门通过，逐人剔除任一被试后 seed 0 的机制比较仍为负。旧配置按原合同 NO_SIGNAL，保留 B0 效用观察，未建立定向重排独有价值。[原判决与逐人证据](inter_head_consensus_20261207/analysis/REPORT.md)

在原生双向 inter 中，用同一次 attention 读取接收支同刻参照并从供体消息减去。与原生 B0 比较平均 +0.28 pp，与逐接收 token 等范数的同试次错时参照比较平均 +0.17 pp。两项比较都低于晋级门，且 seed 0 为正、seed 1 为负。两项比较均无人平均回撤达到 5 pp。该结果关闭同刻减参照的当前固定实例，证据范围为这九名开发被试。[研究简报](inter_value_reference_20261208/research_brief.md) · [完整性核验](inter_value_reference_20261208_torch113_repair1/analysis_verified/RECOVERY_INTEGRITY.json) · [冻结分析](inter_value_reference_20261208_torch113_repair1/analysis_verified/ANALYSIS.json)

### 时间尺度与训练

粗支逐 token 局部跨度 P−B0 两 seed 为 +5.57／+2.62 pp；P−C 方向和个体风险未过冻结门。固定已训权重后，换成试次均值可保留效用；结果削弱推理时逐位置调度必要性的解释。固定比例双跨度从头训练在三个新 seed 均劣于 B0，不能据此断定先前收益来源。[原筛查](coarse_local_span_20261206/analysis/REPORT.md) · [同权重诊断](coarse_local_span_replication_20261206/CPU_DIAGNOSTIC_REPORT.md) · [静态双跨度](coarse_static_span_20261206/analysis/REPORT.md)

### 早期编码与二阶线索

共享 tokenizer 同刻有符号乘积在原协议下 P−B0 平均 +2.87 pp，但两个 seed 为 +6.19／−0.44 pp；P−总功率 C 平均 +0.13 pp 且方向反转。两人出现至少 5 pp 个体回撤，机制比较未通过。保留 C 相对 B0 的开发观察及风险，关闭固定 0.25 实例，不将其推广为所有二阶结构的否定。[最终报告](tokenizer_pair_coactivation_20261207/analysis_capacity2g/REPORT.md)

### 选模与效用判读

过去同类九折训练满 100 epoch，在 1–100 轮取双源等权 raw NLL 最小。八轮已验收轨迹中，去重 B0 的 45 个 seed×折有 10 个选在前 3 轮。用一名源人选点、另一名评价时，限制到 15–100 轮后 B0 源侧平均准确率提高 5.61 pp，部分 P−B0 与 P−C 的九折平均差变号。源侧证据说明比较对窗口敏感。审计人上的效用仍需按新协议检验。[源侧核查](../../../_work/research_knowledge_20261208/SELECTION_CHECK.md) · [新协议与实际选择器](development_protocol_20261208/PROTOCOL.md)

### 旧 P0 与分支必要性

旧 P0 的结构相关观察与不同窗口及配方的多轮复核不能直接作为当前 B0 的增量，更不能单独证明双支必要性。匹配读出后的对照仍存在风险迁移，原因可能包括训练、选模或被试差异。原条件及历史关闭边界见[累计复评](p0-cumulative-review/research_brief.md)。

## 当前待区分的问题

- 新九折检验共享 tokenizer 的滤波组归属。保留原生两路空间投影，将第一路的有符号短时差分加入第二路第一次 ELU 前。同期比较同滤波组注入、等剂量错组注入和原生 B0，以判断共享时空编码是否受益于真实滤波组接线。[研究简报](tokenizer_pair_differential_20261209/research_brief.md)

- 跨支条件化 FFN 门控相对等剂量自门控两 seed 均为正，平均 +0.96 pp。相对原生 B0 平均 −0.85 pp，seed 0／1 分别 +0.48／−2.18 pp。原生比较未达晋级门，关闭当前固定接线。A01 对原生平均回撤 5.21 pp，逐人风险门仍通过。保留门信号来源对该门控配置的相对效用观察，范围限于当前九名开发被试。[研究简报](inter_ffn_cross_gate_20261209/research_brief.md) · [冻结分析](inter_ffn_cross_gate_20261209/analysis_verified/ANALYSIS.json)
- 旧粗支排序回放中，原生共享直通输入经 intra 可以恢复局部解释线。随后的九人共同训练比较中，在这条跳连施加固定低通相对原生 B0 两个 seed 均为负，平均 −0.91 pp。相对等量细支放置平均 −1.05 pp，且方向跨 seed 反转。结论限于这一个固定算子及放置方式。[研究简报](coarse_skip_bandwidth_20261208/research_brief.md) · [核验分析](coarse_skip_bandwidth_20261208/analysis_verified/ANALYSIS.json)
- 保留原生双路交互和汇聚时，本轮同刻共波动读出未能稳定超过原生 B0 或同容量错时读出。两项平均增量和跨 seed 一致性均未达晋级门，逐人风险门通过。[核验分析](coscale_readout_20261208/analysis_verified/ANALYSIS.json)
- 粗支局部跨度原有效用来自怎样的训练期变化？新方案须能区分训练参数化、结构与一般正则的替代解释。
- 如何在完整合法输入下形成可联合利用的尺度或时空信息？与同质分支、共享编码或简单融合的比较按拟议机制选取。

## 历史查找

[重整前完整总览](UNDERSTANDING_CHRONICLE_20261208.md)与原件逐字节一致（SHA-256 `7e95775890807cbc4edd827f26aba30c606f3e5db602af45bf20fc236b7cc598`）。旧轮次可按原候选名或标题在快照中定位。已有文档直接引用的历史段落如下。

- <a id="2026-11-12-首次池化内顺序筛查收束"></a>[首次池化内顺序](UNDERSTANDING_CHRONICLE_20261208.md#2026-11-12-首次池化内顺序筛查收束)
- <a id="现有证据不能把p0写成双支必要性或coarse特异机制"></a>[P0 与双支必要性](UNDERSTANDING_CHRONICLE_20261208.md#现有证据不能把p0写成双支必要性或coarse特异机制)
- <a id="2026-11-25-已知缺样计算等价与跨尺度时间定位"></a>[缺样等价与跨尺度时间定位](UNDERSTANDING_CHRONICLE_20261208.md#2026-11-25-已知缺样计算等价与跨尺度时间定位)
