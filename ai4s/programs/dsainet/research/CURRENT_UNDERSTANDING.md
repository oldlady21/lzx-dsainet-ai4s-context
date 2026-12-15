# DSAINet 当前研究认识

## 当前研究判断

**第一项结构创新仍待确立。**[双速率分层注意力](nested_rate_attention_20261214/RESULT_ANALYSIS.md)保留了拟合能力，但九折仅 +0.694 pp，两次方向相反，去掉 A08 后净增为零。[三臂扩大复核](nested_rate_replication_20261215/RESULT_ANALYSIS.md)只判新 seed 2、3、4，P−B0 为 −0.720 pp，仅 seed 3 正向，逐次留出一人仍为负。A08 从原净增 72 条变为净减 17 条。P−C 虽为 +1.215 pp，但普通双网格 C 在 A01 的 seed 2 出现极端采样梯度与源验证损失尖峰。去掉 A01 后 P−C 为 −0.412 pp。关闭本实例，不将弱对照上的优势归因于分层。若另查稳定性，先用源侧证据区分归一化方式和训练异常。

共享波动条件投影和[双视图交叉配对](crossed_view_pairing_20261214/RESULT_ANALYSIS.md)都未过九折整法门。两轮均只和原生 B0 比较，不能据此判断简单相加或同配的相对价值。[独立功率图](shell_path_contrast_20261214/RESULT_ANALYSIS.md)在训练与源验证阶段已经落后，优先查明保留了哪些可学信息，再考虑更早的编码替换。同人跨日按另一种信息条件选题。[当前待区分的问题](#当前待区分的问题) · [F 条件式路线](../../../_work/integrated_research_strategy_20261213/REPORT.md#s6)

[2026-12-13 专题 A–F](../../../_work/integrated_research_strategy_20261213/REPORT.md#s1) 与候选稿共用历史记录。事后复算和代数反例帮助选择对照，不增加独立实验次数。选题随新证据调整，不构成实验排期。[G 的用途核查](../../../_work/independent_confirmation_strategy_20261213/EXPOSURE.md)将 OpenBMI 原预留 18 人列为待核实对象，按[共享保护边界](../../../references/CONFIRMATION_COHORTS.md)隔离。运行与判决分别查 [State](STATE.yaml) 和 [Evidence Index](EVIDENCE_INDEX.yaml)。

## 基模设计先验

原论文的 Fine／Coarse 分支从同一输入构建不同时间感受野，intra 后的 inter 执行跨注意力交互。尺度差异不能直接赋予生理功能。论文的双向交互、共享评分与回注标量的必要性尚未由单项消融分别识别。本地实现、窗口、规范宿主及实际读出须按具体合同核对。论文陈述、解读、本地行为和实验效用各自保留边界。[作者论文](../../../../refs/paper-cards/dsainet/DSAINet-paper.md) · [X-Ray](../../../../refs/paper-cards/dsainet/DSAINet-paper-xray.md) · [综合笔记](../../../../refs/paper-cards/dsainet/DSAINet-note.md)

**先共享、再分化是可检验的解释。** 本地 1000 点输入经 Avg4 和 Avg8 后只剩 31 格，内部相邻两格在原信号上仍重叠 123 点。粗细两支首次进入各自 intra 前，初始化时都得到两倍的同一输入。表征相似、固定权重下可替换、从头训练可删支是三个问题。改变分工时要辨明是否连共享直通也一起删掉。MVCNet 的辅助支只参加训练，其删支结果无法说明这里能否删掉一条推理支路。[原生实现](../../../../refs/models/DSAINet-main/DSAINet-main/model/DSAINet.py) · [A 原生结构](../../../_work/dsainet_scientific_retrospective_20261213/REPORT.md#native) · [B 辅助训练复盘](../../../_work/mvcnet_scientific_retrospective_20261213/REPORT.md)

## 宿主与数据边界

规范原生 DSAINet 为 B0。BNCI2014001 cue4 同类九折每折五人拟合、两人源选模、一人开发审计、一人排除。训满 100 轮，现行选择窗为第 15–100 轮，取两名源人等权 raw NLL 最低点，并列取早。旧 P0、旧选窗与当前 B0 分开解释。九人均已用于开发，新 seed 只能增加训练重复。下文 P 指候选，C 指当轮控制，pp 为准确率等指标的百分点差。[L3](../PROJECT_PROMPT_v4.7.md) · [九折协议](development_protocol_20261208/PROTOCOL.md)

## 主要认识与反例

### 结构初筛中哪些优势值得复核

共用空间组合投影曾在 seed 0/1 通过九折开发门，对 B0 为 +2.56 pp，对同初值独立更新的控制为 +2.91 pp。去掉 A08 后对 B0 仅 +0.11 pp。三个新 seed 上对 B0 为 −0.334 pp。保留原初筛通过和复验失败两个判断。这样可以区分首轮是否值得复核，与该结构是否已有稳定效用。[首轮逐人结果](serial_screen_v42_20261201c/repair_c0/analysis/SUBJECT_RESULTS.md) · [复验报告](spatial_projection_replication_20261202/analysis/REPORT.md)

粗支交互前直达读出相对对称细支控制在两轮中均占优（+3.13、+1.56 pp），相对 B0 却从 +2.97 变为 −1.59 pp，复验中 A08 平均回撤 13.31 pp。分散组间接线相对集中控制也两轮均值占优，但对 B0 的方向未跨 seed 复现。因此要同时看原生净效用、机制差异和逐人风险。[粗支首轮](serial_screen_v42_20261204c/analysis/REPORT.md) · [粗支复验](intra_direct_readout_replication_20261204/analysis/REPORT.md) · [组间接线复验](group_route_replication_20261204/analysis/REPORT.md)

### 粗细表征与交互

**混用摘要的线索比固定分工强。** 旧源侧比较中，激活均值与能量各给一支，较两支同用一种的平均优势在有、无 inter 时分别为 +1.369、+1.034 pp。九人中无人跨两个后端和两个 seed 都支持固定由粗支接能量。两组比较共用数据和原生参照，适中用量也可能解释差异，不能据此认定跨支交互必要。[A 池化复盘](../../../_work/dsainet_scientific_retrospective_20261213/REPORT.md#pooling) · [F 逐人复算](../../../_work/integrated_research_strategy_20261213/EVIDENCE.md#d-old)

**改变信息来源未必带来原生净收益。** 跨支 FFN 门控对等剂量自门控两 seed 均正，平均 +0.96 pp，对 B0 却为 −0.85 pp。同刻共波动读出没有稳定超过 B0 和错时读出。供体消息减同刻参照对 B0 和等范数错时参照仅 +0.28、+0.17 pp，均跨 seed 反向。三种固定接线均登记 NO_SIGNAL，不能合并推断双支无用。

- FFN 门控见[设计](inter_ffn_cross_gate_20261209/research_brief.md)、[分析](inter_ffn_cross_gate_20261209/analysis_verified/ANALYSIS.json)和[判决](dsainet-inter-ffn-cross-gate-r1_decision.yaml)。共波动读出见[分析](coscale_readout_20261208/analysis_verified/ANALYSIS.json)与[判决](dsainet-coscale-readout-r1_decision.yaml)。
- 同刻参照见[设计](inter_value_reference_20261208/research_brief.md)、[完整性核验](inter_value_reference_20261208_torch113_repair1/analysis_verified/RECOVERY_INTEGRITY.json)、[分析](inter_value_reference_20261208_torch113_repair1/analysis_verified/ANALYSIS.json)和[判决](dsainet-inter-value-reference-r1_decision.yaml)。

### 时间尺度与训练

**在已压缩的 token 上重组时间，不能直接回答压缩前缺什么。** 两种完整后端对同期 B0 均为双 seed 下降。[有序三段切分与汇聚](dsainet-ordered-segment-evidence-r1_decision.yaml)平均 −1.56 pp，个体风险门通过。[多分辨率金字塔](dsainet-token-pyramid-r1_decision.yaml)平均 −2.71 pp，A09 回撤 11.46 pp。两项 NO_SIGNAL 只关闭原组合，各部分贡献未单独识别。

原生共享直通输入经 intra 可以恢复局部线索，但在粗支跳连上固定低通对 B0 两 seed 均负，平均 −0.91 pp，对等量细支放置平均 −1.05 pp 且方向反转。关闭该算子在此处的固定用法。[设计](coarse_skip_bandwidth_20261208/research_brief.md) · [分析](coarse_skip_bandwidth_20261208/analysis_verified/ANALYSIS.json) · [判决](dsainet-coarse-skip-bandwidth-r1_decision.yaml)

粗支逐 token 局部跨度 P−B0 两 seed 为 +5.57／+2.62 pp。P−C 方向和个体风险未过冻结门。固定已训权重后，换成试次均值可保留效用。结果削弱推理时逐位置调度必要性的解释。固定比例双跨度从头训练在三个新 seed 均劣于 B0，不能据此断定先前收益来源。[原筛查](coarse_local_span_20261206/analysis/REPORT.md) · [同权重诊断](coarse_local_span_replication_20261206/CPU_DIAGNOSTIC_REPORT.md) · [静态双跨度](coarse_static_span_20261206/analysis/REPORT.md)

### 早期编码与二阶线索

**合成保真和胜过弱控制都不足以证明结构有用。** [试次内正交空间参照抵消](dsainet-trial-spatial-canceller-r1_decision.yaml)在合成输入上保留主方向，对同期 B0 却为 −1.85 pp。[持续空间槽](dsainet-persistent-spatial-slots-r1_decision.yaml)平均 −9.98 pp，九人同降，五人回撤至少 10 pp。两项 NO_SIGNAL 限于整套实现，未拆分空间投影、时间编码和交换各自的作用。

同滤波组有符号差分对 B0 为 −0.45 pp，对等剂量错组为 +1.68 pp，两项均跨 seed 反转，A04 对两参照回撤都超过 10 pp。关闭固定接线。[判决](dsainet-tokenizer-pair-differential-r1_decision.yaml) · [分析](tokenizer_pair_differential_20261209/analysis_verified/ANALYSIS.json)

**同刻乘积的历史参照有冲突。** 原 0.25 实例对 B0 平均 +2.87 pp，对总功率 C 仅 +0.13 pp，均跨 seed 反向，且两人回撤至少 5 pp。A 复盘 N150 的 A07、seed 1 中，B0 与其他记录的选中权重摘要、源轨迹及审计行一致，576 条分数却整组恒定，正确数为 144 对 306。差额足以改变 C−B0 的单 seed 方向，不影响 P−C。根因未明，原数和原判决保留，暂不据此提升总功率路线。复用需分别核对预测、拟合和权重身份。[原报告](tokenizer_pair_coactivation_20261207/analysis_capacity2g/REPORT.md) · [A 冲突定位](../../../_work/dsainet_scientific_retrospective_20261213/REPORT.md#anomaly) · [复用边界](../baseline_reuse/README.md)

### 选模与效用判读

**同一批训练换选点可以翻转增量方向。** 旧 1–100 轮窗中，去重 B0 的 45 个 seed×折有 10 个在前三轮选中。[源侧核查](../../../_work/research_knowledge_20261208/SELECTION_CHECK.md)促成[新窗口](development_protocol_20261208/PROTOCOL.md)。跨头共识的两次比较有 54 对相同源轨迹，17 个选点改变。P−B0 从 +3.675 变为 −0.212 pp，P−等熵 C 从 +2.508 变为 −0.367 pp。旧轮对等熵 C 的增量在两 seed 上方向相反，两轮均 NO_SIGNAL。此例支持选模敏感性，不能当作两批独立训练。[原筛](inter_head_consensus_20261207/analysis/REPORT.md) · [复核](inter_head_consensus_recheck_20261208/capacity_repair2/analysis_verified/REPORT.md) · [复核判决](dsainet-inter-head-consensus-recheck-v1_decision.yaml) · [A 轨迹配对](../../../_work/dsainet_scientific_retrospective_20261213/REPORT.md#nine)

**两 seed 能揭示明显退化，近零时难分小增益。** [九折专项](../../../_work/dsainet_ninefold_reliability_20261213/REPORT.md)覆盖当前窗 12 轮，均未达到原宿主均值门，也没有一轮双 seed 均涨。最佳 D153 +0.280 pp，去掉最大贡献人后 −0.206。源验证与开发审计增量的相关性受极端退化主导。W3 虽会更换 173/216 个 P 的选点，没有替代点目标预测。保留原选点，通过训练记录判断是否值得有限适配。[配对复算](../../../_work/workflow_second_batch_20261213/RECHECK.json)

**重复基线不等于重复证据。** 216 格 B0 的 18 个坐标对应 21 种预测。D161 对 D155 的 A04 出现训练分叉，A07 seed 1 同登记权重却异输出。D161 相对 D160 的 T/E 各 9 行分数变化，集中于批内第 27 条，仅 1 次分类改变。即使仅让该格 B0 在全部可能正确数间变化，整轮增量上界仍为 +0.772 pp。保留原判决并隔离冲突身份，不拿多数结果替换。历史 D149 同坐标曾出现整组常数，根因仍待核。[逐会话核查](../../../_work/dsainet_ninefold_reliability_20261213/A07.csv) · [参考范围](../../../_work/workflow_second_batch_20261213/RECHECK.json)

八轮回放中，全九折双 seed 下按第 15–30 轮与第 15–100 轮选点，P 对 B0 的源侧平均差方向都一致。缩到三折单 seed 后，每轮 168 个组合中有 97–161 个同向。短训练或冻结探针阴性不能普遍否决需重学表征的结构。若合法源轨迹显示训练障碍，再考虑有界配方适配。[回放](../../../_work/architecture_maturation_20261210/HISTORICAL_REPLAY.json) · [配方入口](../development_recipe/README.md) · [75 轮截断的证据边界](../../../_work/integrated_research_strategy_20261213/EVIDENCE.md#d-cut)

### 旧 P0 与分支必要性

旧 P0 的结构相关观察与不同窗口及配方的多轮复核不能直接作为当前 B0 的增量，更不能单独证明双支必要性。匹配读出后的对照仍存在风险迁移，原因可能包括训练、选模或被试差异。原条件及历史关闭边界见[累计复评](p0-cumulative-review/research_brief.md)。

## 当前待区分的问题

**粗支衰减记忆已按 NO_SIGNAL 收束。** [补跑后完整分析](coarse_decay_memory_20261212/RESULT_ANALYSIS.md)与[判决](dsainet-coarse-decay-memory-r1_decision.yaml)显示，P−B0 平均 −1.736 pp，两个 seed 分别 −0.193、−3.279 pp。A01、A07 回撤超过 5 pp。36 项拟合、36 项审计齐全。关闭当前两层粗支替换组合，不触发依赖整法阳性的平窗对照。无机制臂，不能据此排除一般长时记忆。

### 压缩前该保留什么

[修订二 D](reserve_batch3_20261213/research_brief.md#d)在格内把相邻关系加回均值。折 0 的 128 条无标签源输入上，初始化时整项相对均值的 RMS 上界为 18.70%／17.78%，扣掉简单缩放二次项后只剩 2.53%／2.23%。这是两种不同的作用量，不能外推至训练后。[技术检查及条件](ordered_cell_pooling_20261213/research_brief.md) · [原始读数](ordered_cell_pooling_20261213/TECH_CHECK.json)

[九折两臂结果](ordered_cell_pooling_20261213/RESULT_ANALYSIS.md)对 B0 为 −1.968／−2.411 pp，平均 −2.189 pp，A06、A09 回撤至少 5 pp。按[原判决](dsainet-ordered-cell-pooling-r1_decision.yaml)关闭这一共享池化实例，不追调增益或追加依赖阳性的 Cβ。两臂未区分相邻性、非线性与共享输入。Cβ 仍保留邻接，只能检验超出一般二次关系的部分，顺序归因须有无序替代。[F 的代数核验](../../../_work/integrated_research_strategy_20261213/EVIDENCE.md#third)

**格内波动条件投影已收束。** [九折结果与冲突核验](dispersion_conditioned_tokens_20261213/RESULT_ANALYSIS.md)中，P−B0 两 seed 为 −2.797、−2.874 pp，三人回撤至少 5 pp，其中 A03 超过 10 pp。[判决](dsainet-dispersion-conditioned-tokens-r1_decision.yaml)为 NO_SIGNAL，科学释放保留 REVIEW。A08 seed 1 的同登记权重和历史参照有 9 行分数冲突。A06 seed 1 的 B0 在审计只预测一类，[源轨迹回放](../../../_work/training_health_20261214/A06.json)显示该折两名源验证人的 T/E 百轮均为 25%，末轮训练准确率仍达 88.44%。异常早于审计，同格其他 13 轮共用一种源轨迹，病因未明。两格均不改变 seed 0 和 A01、A03 的失败。隔离冲突复用，不追调增益或自动追加对照。双臂未拆分波动信息、一般加法和乘性调节。

**独立保留摘要的原设计假设。** 在八点格内分别计算均值与中心化波动量，让两者以独立通道进入可学习投影，再由网络选择融合。先说明它相对[旧固定残差](dsa-rns-v0.1/research_brief.md)和[原判决](dsa-rns-v0.1-audit-resume2_decision.yaml)多了哪种可利用信息或训练自由度。方差由一、二阶矩决定，若紧接线性投影就等价于已有混合，先收窄贡献。整法效用先与 B0 对比，若主张独立通道必要，须和同宽均值投影、简单混合中最强的替代比较。检查归一化后是否仍可区分，不能预称无损或互补。

### 什么证据会改变优先级

- **双支配对首个实例已收束。** [三 1](reserve_batch3_20261213/research_brief.md#cross)在同权预检中换配能改变类别分差，[九折整法](crossed_view_pairing_20261214/RESULT_ANALYSIS.md)对同期 B0 仍两次下降，逐人平均风险门通过，[判决](dsainet-crossed-view-pairing-r1_decision.yaml)为 NO_SIGNAL。[训练回放](../../../_work/training_health_20261214/REPLAY.md)中 P 末十轮训练准确率 18 对均更高，源验证损失相对 21–30 轮全部上升。拟合优势未转化为审计收益，不支持单纯延长训练。停止该实例，不追加依赖阳性的消融。若重开，需要能分开同配、交叉配对与廉价中点融合的新依据。上轮 A08 seed 1 的九行冲突在两轮载入状态和标准化输入核对后仍未解释，继续隔离该格跨轮复用。
- **共享残差竞争。** [二 A](reserve_batch2_20261212/research_brief.md#b2a)按[第三批反例](reserve_batch3_20261213/research_brief.md#rerank)先重做设计。保留匹配直通，匹配短长核初始范数并量实测激活，区分共同误差与独立误差、一般收缩和零阈值版本。若普通抑制足以解释，或直通淹没新增类别差异，不以分工图立项。
- **独立空间架构。** [二 C](../../../_work/candidate_competition_20261213/REPORT.md#dc)的[等距路径对比变体](shell_path_contrast_20261214/RESULT_ANALYSIS.md)在无标签检查中通过了跨人可见性、固定几何替代和单桥点检查，整法仍在所有人上平均下降。与双视图配对不同，早段与末段的训练及源验证准确率均在全部配对中落后。停止当前七窗三带功率图实例，不因路径能到达输出而继续投入。若重开，须有能区分前端压缩、容量或优化与路径作用的新预测和匹配对照。[双侧矩形方案](reserve_batch3_20261213/research_brief.md#c)与普通端点图没有单独受测，不能按本轮判其无效。
- **本人跨日。** 允许本人有标签历史时，按 [CO](../development_co/PROTOCOL.md) 单独评估[修订乙](reserve_batch3_20261213/research_brief.md#b)的三窗关系能否超过同阶单窗与窗对。若合法资料显示本人类别差方向可复现，且同片状态耦合超出固定功率加权，再前移[三 2](reserve_batch3_20261213/research_brief.md#sign)。保留符号有用不等于学习状态门必要，也不证明生理方向。[C 个人方向](../../../_work/mi_eeg_science_20261213/REPORT.md#personal) · [F 应用边界](../../../_work/integrated_research_strategy_20261213/REPORT.md#s4)

设计原稿可查[第一批](reserve_20261212/research_brief.md)、[第二批](reserve_batch2_20261212/research_brief.md)及[前两批重排条件](reserve_batch2_20261212/research_brief.md#route)、[第三批深化](reserve_batch3_20261213/research_brief.md)的[最小比较](reserve_batch3_20261213/research_brief.md#stages)与[重排条件](reserve_batch3_20261213/research_brief.md#rerank)。

## 历史查找

[重整前完整总览](UNDERSTANDING_CHRONICLE_20261208.md)与原件逐字节一致（SHA-256 `7e95775890807cbc4edd827f26aba30c606f3e5db602af45bf20fc236b7cc598`）。旧轮次可按原候选名或标题在快照中定位。已有文档直接引用的历史段落如下。

- <a id="2026-11-12-首次池化内顺序筛查收束"></a>[首次池化内顺序](UNDERSTANDING_CHRONICLE_20261208.md#2026-11-12-首次池化内顺序筛查收束)
- <a id="现有证据不能把p0写成双支必要性或coarse特异机制"></a>[P0 与双支必要性](UNDERSTANDING_CHRONICLE_20261208.md#现有证据不能把p0写成双支必要性或coarse特异机制)
- <a id="2026-11-25-已知缺样计算等价与跨尺度时间定位"></a>[缺样等价与跨尺度时间定位](UNDERSTANDING_CHRONICLE_20261208.md#2026-11-25-已知缺样计算等价与跨尺度时间定位)
