# DSAINet 当前研究认识

## 当前研究判断

2026-12-24，[选模与效用判读](#选模与效用判读)新增同一训练轨迹的双选点实证。普通九折保持 R0。下列架构方向和已有判决不变。

2026-12-24，**保留时空直接读出与深层双支共同学习的问题。** 结合两库四臂和 MVCNet 已结案的时间窗研究，把[事件时间与共同学习](#事件时间与共同学习)放在一起看。原生模型对早段波形与位置的对应很敏感，继续强化同一读数的收益却因库而异。值得追问的是，哪些判别信息需要精确的事件位置，哪些能容许时移，它们共同学习后能否纠正原生错误并保住已有的动作判别。位置敏感性是有待检验的分化依据，尚未确定双支职责或创新 A。此次只综合既有开发证据，保留[旧 P0-CUE 的关闭边界](P0_CUE_LINEAGE_CLOSURE_20261101.md)及下述短支延后访问判决。

2026-12-24，**本次两库四臂扩大复核已完成。保留 001 整法开发信号，结束当前短支延后访问实例的重点培育。** [两库综合与投入判断](access_four_20261223/TWO_DATASET_RESULTS.md) · [事前方案](access_four_20261223/TWO_DATASETS.md)。两库各用 seed 2、3、4 的完整同期 B0、P、C 和从头训练的直接读出 D，共 57 个四元组、228 个有效拟合。沿用原生配方与 15–100 单点。P−B0 在 [001](access_four_20261223/RESULT_ANALYSIS.md) 为 +3.993 pp，8/9 人正，删一最低 +2.951，[SCREEN_POSITIVE](dsainet-access-four-r1_decision.yaml)。在 [PhysioNet MI](access_pn_20261223/RESULT_ANALYSIS.md) 为 −2.480 pp，三枚都负，82/109 人下降，两组动作内也都下降，[NO_SIGNAL](dsainet-access-pn-r1_decision.yaml)。各库独立判定，均为已有暴露开发。两库 P−C 分别 −0.064、−0.140，001 合初筛共五枚描述 +0.062，已选源人即时切换也很小。缺少延后访问的独立判别增量，不能推断两模型等效。

[从头 D 改变了归因](access_four_20261223/TWO_DATASET_CHECKS.json)。D−B0 从 +2.887 变为 −3.860 pp，P−D 从 +1.106 变为 +1.380，C−D 从 +1.170 变为 +1.520。001 的 P−D 有一枚少对 1 条，C−D 过单项，但两对去 A08 都反号且增加 NLL 和高置信错率。PN 两对多数人正，却都出现三人重复重损，双拳对双脚组内无增量，净收益主要在追回 B0 已会而 D 不会的试次。两种后端都不具备普遍双支增益证据。[PN 训练诊断](access_pn_20261223/RESULT_ANALYSIS.md#训练健康分析)显示 P、C、D 前十轮源侧全部领先 B0，到 41–60 轮训练仍领先但源侧明显落后。保留能否让时空读出补足原生判别且保护个人的问题。后继须有区别于简单直读和完整访问的新预测，能解释动作组差异及原生能力保留。单纯补种子、改选点或改推 C 无法解决当前争议。本批到此收束，无后续派发或正式 Claim。

[PN 设备风险与恢复](access_pn_20261223/RECOVERY_CLOSEOUT.md) · [专项外审处置](access_pn_20261223/result_review/DISPOSITION.md)。原拟合 3 项源侧失败同身份补一次，其余 117 不动。编号 2 集中出现源复读差、两项同条件 B0 首轮轨迹分叉和交付拟合中最高的五个梯度峰。未确认硬件原因。即使给全部 17 个关联任务最有利的数学界，四对仍各有重复重损者。可保留原否决，不能保证无扰动效应值。新研究应先核实该设备一致性，不将本批疑点权重直接当作无争议复用参照。未修改共享设备策略。

2026-12-23，**原生双支加时空直接读出获得可信的 001 开发收益，短支推迟取得这组方向的独立收益尚未成立。** [完整同期三臂](delayed_contrast_20261223/RESULT_ANALYSIS.md)中，只有 P−B0 决定[整法 SCREEN_POSITIVE](dsainet-delayed-contrast-r1_decision.yaml)。两枚与两会话均正、逐人留一稳健。同头完整输入 C 已获得相近收益，P−C 两枚反向，去掉最大贡献人转负。两者共有的净纠错占主要部分。两枚均稳定受益者只有四人，源选点明显提前，第二枚 NLL 与高置信错误反向。按[复核](delayed_contrast_20261223/result_review/DISPOSITION.md)保留早期读出与深部路径联合学习问题，暂不认定创新 A。结论限已反复使用的 001 九人和原单选点配方，PN 仍仅有相关原生探针，不能据此推及跨库或运动生理。

2026-12-22，**完整校正 F 的波形作用在两库选点源人上可见，稳定的跨导分类增量尚未确立。暂不列为创新 A 主攻。** [001 同期九折三臂](spatial_001_20261222/RESULT_ANALYSIS.md)以原生 B0 和逐导 D 分开检验整法与增量。F−B0 +0.270 pp（+2.373 / −1.833），F−D +0.318（−0.019 / +0.656），两者均过保护，均未过均差和两次严格正向，[登记 NO_SIGNAL](dsainet-spatial-001-r1_decision.yaml)。前者 5 人正，后者 6 人正，各仅 2 人两次都正。F−D 合计净多 33 次，A01 一人多 131 次，A08 少 86 次。两项 NLL 都更高。三臂都能拟合，无改选或延长训练依据。

[PN 专项](spatial_diagonal_20261221/RESULT_ANALYSIS.md)的整法收益限于同一已暴露 109 人十折。种子 2、3 的 F（旧 C）、D 对[原生](branch_relation_20261219/RESULT_ANALYSIS.md) +2.118、+1.408 pp，F−D +0.710 且 14 人退至少 5 点，超过上限 12，[原判 NO_SIGNAL](dsainet-spatial-diagonal-r1_decision.yaml)。种子 0、1 复用上轮 F、B0，仅补 D。四次 F−D 都正、NLL 都降，描述 +1.086 不改判。两批个人增量相关仅 0.019。主批双拳双脚组内 +1.896，左右拳 +0.137，右拳召回 −2.907。[PN 结果意见](spatial_diagonal_20261221/result_review/DISPOSITION.md)仍适用。

[001](spatial_001_20261222/SOURCE_DIAGNOSTICS.json)和 [PN](spatial_diagonal_20261221/SOURCE_REPLAY.json)在 F / D 已选权重下换入 F 波形的源侧边际分别为 +0.924 / +0.581 和 +0.697 / +0.591 pp。PN 的 D 权重上组内只余 +0.029。001 左手对脚条件排序改善，四类直接互错却增加。两库角色与任务不同，不合并。[复核及处置](spatial_001_20261222/result_review/DISPOSITION.md)保留波形线索和 F、D 参照，收束现有实例。重开须有新预测，能在不参与拟合与选点的合规开发角色中区分同幅值下波形重混合与普通收缩，兼顾四类首位、真类概率和个人风险。不追种子、不补审计、不据源响应分人。

[上轮三臂](spatial_response_split_20261220/RESULT_ANALYSIS.md)的开发 [SCREEN_POSITIVE](dsainet-spatial-response-split-r1_decision.yaml) 保留。种子 0、1，P、固定 C 相对原生 +2.146、+2.169 pp，P−C −0.022。额外学习两个剂量尚无增量依据，仍暂缓 P。[前次外审](spatial_response_split_20261220/result_review/DISPOSITION.md)限定跑次、提示与重复暴露。[原空间方向](relative_modes_review_20261220/RESULT.md)未支持改时间核。[原生点源侧拆分](relative_modes_review_20261220/GAIN_RESULT.md)的完整与逐导增益，在 PN 为 +1.415 / +0.676，001 为 +0.521 / +0.535，001 完整收益依赖 A09。两库不互推。它们用于[立题](relative_modes_review_20261220/DISPOSITION.md)、[三臂](spatial_response_split_20261220/research_brief.md)和[本次机制对照](spatial_diagonal_20261221/research_brief.md)，不与审计分数合并。保留[时差路线的关闭边界](action_structure_review_20261220/DISPOSITION.md)。

2026-12-20，[跨轮复核](trial_clock_review_20261220/DISPOSITION.md)覆盖波形与无向轴。停止由类别共同波形给全窗估时。用原拟合人二阶矩加岭的逆作[类均值内积](trial_clock_review_20261220/PRECISION.md)，001／PN 源人 ACC 32.60→44.78／36.65→50.18%，六对 AUC +.145／+.116，均胜仅去全导均值。逐条、分带调整均未稳胜。不能当作 B0 增量，首段和提示仍是重要限制。[类差波形的前两轴](trial_clock_review_20261220/RANK.md)在 001 不及余空间的组内排序，去两轴后段协方差不稳胜错配。停止只用该平面或只让偶部排除该平面的设计。保留完整空间混合，先检验相对人群的空间变化能否为时间滤波提供条件。

2026-12-20，[波形与无向轴编码](wave_axis_tokenizer_20261220/RESULT_ANALYSIS.md)登记 [NO_SIGNAL](dsainet-wave-axis-tokenizer-r1_decision.yaml)。同一时间滤组空间对按波形和共同反号不变的方向各用一半卷积核，s0/s1 −4.456/−6.134 pp，合计 −5.295。A04、A08 两次正，6 人至少退 5 pp，A07 −16.493。训练 11–20 轮 +5.26、末十轮 +1.03 pp，末十轮源 ACC −2.18，选中源 NLL 17/18 格更差。直接跨组、组内净正确 −310/−239。不能从拟合快推到动作有用，也未区分轴向内容本身和波形核减少的代价。不在原压缩比上救援。保留两库对早期信息的依赖与提示边界，优先比较能保护本来就有效的有符号信息且具有跨人依据的设计。

2026-12-20，**两库原生解码显著依赖早期有符号波形与时间坐标的对应。** 在[38 份已选 B0 的原源验证人](spatiotemporal_access_20261220/WITNESS.md)上，只去掉拟合人首秒四类均值的三维对比方向，001 / PN 准确率 −15.38 / −29.46 pp，去掉后面三秒相应方向 −2.36 / −2.53。四段真方向相较等范数错时扣减多损 13.09 / 27.02 pp。类别和视觉提示未交叉，不能分出诱发、动作、眼动等原因。[只换相邻位置表](spatiotemporal_access_20261220/LOCATION.md)前八格 −4.73 / −2.19 pp，后面 −.29 / +.05；后段单独抹平奇分量仍 −1.88 / −1.61。保留现有时间线索，避免额外强化时刻模板。放弃[学习时间基与残差抵消](spatiotemporal_access_20261220/ADVISORY.md)。[优先检验](spatiotemporal_access_20261220/DISPOSITION.md)同一时间滤组的两行相对方向在共同反号下能否保留效用。仅为已暴露设计依据，不能单凭后段推断 MI 成分。

2026-12-20，[查询集合注意力](query_set_attention_20261220/RESULT_ANALYSIS.md)已登记 [NO_SIGNAL](dsainet-query-set-attention-r1_decision.yaml)。在两支 intra 按读取分布重叠合并查询，令重复计票饱和。P−B0 −2.730 pp，s0 −3.221、s1 −2.238。4 人至少退 5 pp，A07 −11.111，只有 A08 两次正。跨组和组内净正确 −141/−142，末段拟合接近，不能按训练不够救援。保留原生选择侧“读取内容比逐行地址更重要”的有界观察，不推广为集合去重有效。不开延后的条件归因或剂量调参。重新比较早期时空形成和可学习自由度。

2026-12-20，**多个时刻共同选择了哪些内容，比消息是否逐行返回更影响原生首位。** [两库原生选点的源验证人](event_or_query_20261220/SOURCE_RESULT.md)上，intra 两支都改读均匀 V，001／PN 的四类 ACC 降 12.577／12.269 pp。以每头原注意力行平均来读取，所有查询收同一消息，ACC 仅 −.318／+.023 pp，38 格全胜均匀，NLL 却较原生升 .057/.019。注意力均值不等于平均 Q 的读取。局部残差、后续 inter 等都保留。[用两套读取量限定写回](event_or_query_20261220/DISPOSITION.md)与错条接近，等量普通收缩的 NLL 还更好。停止该结构，不开训练。源人参与原选点，不能据此声称新架构获益。[时间轨迹与持续](persistence_or_turn_20261220/DISPOSITION.md)和[局部场位移](local_field_review_20261220/DISPOSITION.md)也无足够的专属依据。下一项先研究集体读取怎样形成，怎样进入判别。

2026-12-20，[同刻联合通道交换](reciprocal_channel_mix_20261220/RESULT_ANALYSIS.md)已登记 [NO_SIGNAL](dsainet-reciprocal-channel-mix-r1_decision.yaml)。P 保留原独立编码并对同刻两支 V 做正交分派，s0 +1.794、s1 −2.797 pp，平均 −0.502 pp，每次留一仍负。s1 六类对排序均损，两次组内条件 NLL 均升。末段训练接近，选中点 s1 源 ACC 较低。未证明交换比固定直达有用，先不追调交互剂量。保留多时点值不保证新人动作可分，下一步比较对时序形成的不同假设。

2026-12-20，[两库复盘和路线收束](action_structure_review_20261220/DISPOSITION.md)。001 的 L/R 开发信号保留，时差专属、固定分配和短支独有作用证据不足。PN 不动用剩余重复。[两库分账](action_structure_review_20261220/MASS_TABLE.md)换分组仍有同类现象，[源侧空间梯度](action_structure_review_20261220/GRADIENT_RESULT.md)也不支持把类别树提前写死。保留两支独立估计与完整波形，优先区分对分支内容做时间平均与同刻交换。数学保真、实际用途及新人的动作净效用要分开。

2026-12-20，**[保留两支估计、仅分配共同关系](branch_relation_20261219/RESULT_ANALYSIS.md)有小幅四类增益，组内动作证据不足，关闭当前固定分配实例。** [判决](dsainet-branch-relation-r1_decision.yaml)为 NO_SIGNAL。PhysioNet-MI 同一批 109 人固定十折开发，s2、s3 四臂全部从头训练。P 63.135%，相对 B0、等幅抑制 C、固定乱序 G 均为两次正，均差 +0.444、+0.773、+0.267 pp，各自低于 1 pp 且未过动作组门。P−B0 双次平均退至少 5 pp 有 6 人，无人退至少 10 pp，逐次留一折方向仍正，同人两次增量相关约零。[同一批已选权重的机制复核](short_common_20261220/ASSESSMENT.md)显示，短支原本就含 R，扣 L 对只抑制长支的源组内增量仅 +0.055 pp，真实长支配对没有稳定优势。保留独立估计与 R 的局部作用线索，收束固定分配的重点培育。当前谱系 001 为 5/5，PN 为 4/5，未追加 seed 或形成论文 Claim。

此前 2026-12-19，**[L/R 重点培育复验](lag_physionet_20261219/RESULT_ANALYSIS.md)在 PhysioNet-MI 未通过，暂停扩大原实例。** [判决](dsainet-lag-physionet-r1_decision.yaml)为 NO_SIGNAL。109 人已暴露开发，固定十折、两次训练、同期三臂。原生 B0 62.795%，L/R 62.181%，共享整图 M/M 61.847%。L/R 对 B0 两次均负，平均 −0.614 pp。L/R 对 M/M 两次均正，平均 +0.334 pp，未达 1 pp，左/右拳内 −0.127，双拳/双脚内 +0.449。保留相对差线索，未证明共享本身、正交独立价值、分支互补或跨条件效用。无论文 Claim。此前 001 开发信号与关闭边界保留。

此前 2026-12-19，**[时差关系分解 L/R 的整法通过，真实时差几何未通过](lag_geometry_20261218/RESULT_ANALYSIS.md)**。[判决](dsainet-lag-geometry-r1_decision.yaml)为 SCREEN_POSITIVE。BNCI2014001 九名已暴露开发被试，唯一新 seed 4 同期七臂，P 52.508% 对 B0 49.749%，+2.758 pp，7 人改善，A03 −5.556 pp，个体门通过。相对前四次，B0 低 2.252 pp，P 低 .468 pp。本次差值不能当作典型增量。五个固定乱序对照平均 52.546%，P 仅赢两套，源同轮和全窗分别 −.442 / −.268 pp。五套均与 P 同向的试次合计贡献 [104 条净增](lag_geometry_20261218/SHARED_CORRECTIONS.json)，P 总净增 143。保留一般关系组织的整法信号，停止时差几何专属优化，未证明互补分解单独有效。001 此条件已达谱系 5/5。

2026-12-18，[时刻与时差双坐标](time_lag_bridge_20261218/RESULT_ANALYSIS.md)已登记 **NO_SIGNAL**。49 项首次成功，12 格 B0 按固定来源复用。P 45.216% 对 B0 52.324%，两次 −6.501 / −7.716 pp，九人平均全降，A05、07、09 降幅至少 10 pp。六类对 AUC .85831 → .78119，九人全降。P 末十轮训练 ACC 高 6.68 pp，源 ACC 低 7.99 pp。与先前[空间强度图](spatial_composition_anchor_20261217/RESULT_ANALYSIS.md)相似，开头两个五轮窗源 ACC 较高，按训练 ACC 60–70、70–80、80–90% 分层，各有完整 18 对，均无 P 源 ACC 更高。关闭当前组合。局部时差在已拟合人上可读、独立配对能影响分类，都未保护联合训练后的跨人增量。与空间图共同警示用整条统计取代时间支的代价，尚不能将损害单独归因于时差值。上次[路线复核](shared_offset_review_20261218/research_brief.md)后首个登记结果。

2026-12-18，[时差方向的取舍](relation_transfer_20261218/DISPOSITION.md)。原[时差关系分解](lag_value_review_20261217/ASSESSMENT.md)不加 seed。用接收单元之外的关系选择原时间值，未看到足以优先于普通估计的优势。[粗格诊断](time_lag_coordinates_20261218/DIRECTION_RESULT.md)不支持强调远距。回到最早的共享有符号波形，[端点一致的检查](time_lag_coordinates_20261218/LOCAL_RESULT.md)发现五个原拟合人中，全条时差读数强于即时和置乱，弱于逐行对数功率。排除端点局部尺度后，同一行时差形状与原生时间内容的同格协变 AUC .6459 / .6248，错开 15 格 .5160 / .5191。内容来自相同波形，受感受野重叠影响，不能推出互补。故选[时刻与时差双坐标交互](time_lag_bridge_20261218/research_brief.md)单独检验整法。保留原生时间支，用时差作另一支的值，并让同一位置的实际配对控制互读。首轮仅问是否有九折效用，按原门停止。活动状态以 State 为准。

**空间方向能重复，不代表一条输入足以选对方向。** [区域条件二次型](shared_offset_review_20261218/REGION_RESULT.md)在原折五人同人会话内类对 AUC .691，同类却不同条配对 .510，普通全头 .680。[对照](shared_offset_review_20261218/REGION_CONTROL_RESULT.md)显示逐导轮流留出 .688，分区专属性弱。[按同刻其他区域的强弱调节](shared_offset_review_20261218/SCALE_RESULT.md)不胜固定分母。[重叠位置竞争](shared_offset_review_20261218/COMPETITION_RESULT.md)不及各中心独立。[同类同带的空间偏移](shared_offset_review_20261218/DISPOSITION.md)在额外给出同人会话标签时可改善另一会话图样的匹配，合法单条边缘化却没有超过静态模板。停止这几种接法，不能据此放宽盲解码边界。

**共享条件、局部空间图与格内寻址的三条边界。** [跨轮复核](shared_offset_review_20261218/research_brief.md)涵盖正交转向与滤组预测。原折五个拟合人的[分类分差零空间](shared_offset_review_20261218/SOURCE_RESULT.md)在 seed 1 无法双向给出会话间可迁移的分差参照，另一支也没有稳定增量。[局部有向关系](shared_offset_review_20261218/SHARING_RESULT.md)有跨位置重复，固定奇偶取法仍弱于位置分开及普通旋转平均，逐导功率对未解释分差的一阶方向更强。[短支先分别查询再求共同取值](shared_offset_review_20261218/RETRIEVAL_RESULT.md)确有机会照顾到同格较少见的匹配，但在两份已选 B0 上均不如逐位置查询后取普通均值的类对排序，真配对与移开 15 格的区别很小。停止当前三项设计理由，无新增训练。仅限制这些拟合人及固定算子，不能由此判定联合学习后的上限。

2026-12-18，[跨滤组预测与残差分流](cross_filter_prediction_20261218/RESULT_ANALYSIS.md)已登记 **NO_SIGNAL**。保留 23 拟合，仅换卡补齐首次分配前容量不足的 P_s1_t5。实跑 24 拟合、24 审计，另固定复用 B0 12 格。P 50.743% 对原生 52.324%，两次 −1.080 / −2.083 pp，总体 −1.582 pp。A01、A09 平均降幅超过 5 pp，无人两 seed 都获益。拟合末段 P 训练和源 ACC 均略高，原单选点源 ACC 低 2.05 pp。审计类对 AUC .85831 → .84532，两个 seed 均降。合并 NLL 下降 .03424，主要来自共同错分项且跨 seed 反转。可跨段预测、分解可加和还原、末段可拟合均不能保证后端能利用。关闭实例，不用反向分配或换选点营救。与正交转向连续出现前端改造后排序受损，提前复核近期研究路线，先对照已有反例，再决定保留哪段原生表示及应检验的新增机制。

2026-12-18，[正交空间引导的局部时间核转向](orthogonal_wave_steering_20261218/RESULT_ANALYSIS.md)已判 **NO_SIGNAL**。24 拟合和 24 审计一次通过，12 格 B0 复用。P 50.338% 对 B0 52.324%，两个 seed 各少对 103 条（−1.987 pp），但 A01、A02、A08 均反转。A03 −13.108、A07 −5.729 pp，T/E 类对排序在两次均降，九次留一仍负。P 末段训练与源 ACC 略高，各自封存点源 ACC 反低 1.22 pp。未见共同欠拟合，不据此更换选模规则。核范数、条件线性及[同组空间方向的变形偏好](response_family_review_20261218/DECISION.md)都不能保证跨人效用。关闭这一组合，未判自选与互选谁强。[本次提前复盘](response_family_review_20261218/research_brief.md)覆盖空间图和邻接差分两项；此后仅此一个正式负判。同期放下[按分支分歧选择格内波动](response_family_review_20261218/CONFLICT_DECISION.md)，反向位置不及等权。下一步评估如何同时保护排序和实际四分类，先查人际偏移的已有反例，不按单个被试或错误亚组发起救援。

2026-12-18，[邻接差分包络双支分配](edge_envelope_split_20261218/RESULT_ANALYSIS.md)已登记 **NO_SIGNAL**。原 Run 保留 23 项，仅在首次分配容量不足后换卡补齐 B0_s1_t2。实跑 24 项拟合与 24 项审计，另固定复用 12 格 B0。P 51.186% 对原生 52.324%，两 seed −1.717 / −0.559 pp。四人平均受益，其中 A05、A08 两次都正。A01 seed 0 净少对 115 次，T/E 均降，跨 seed 少对 114 次；其余八人合计少对 4 次，留一均为负。两臂末段训练 ACC 约 87.69%，各自封存点 P 源 ACC 落后 1.66 pp。类对 AUC .8583 → .8479，NLL 差仅 −.0012。保住原生拟合能力及输入总能量不保证分类增量，作用于电极边的起伏也可能随人变化。关闭该整法，不按强度、符号或种子救援，不据此否定所有空间建模。上次[提前复核](wave_power_review_20261217/research_brief.md)后已有连续两项正式负判，两者都从空间起伏切入，下一次选题先合并复查。

2026-12-18，**同一批拟合人的两个时间位置都有类别信息，不保证需要重复取证。** [端点共同量](temporal_excursions_20261218/DISPOSITION.md)的 .5808 类对 AUC 可由单点位置项解释，纯两点项 .4988。[短长支持不重叠](transfer_options_20261218/TIME_DECISION.md)的功率乘积在扣除独立边缘后 .5018，未超过错排中位 .5052。[公共波形与差分波形](clocked_spatial_frame_20261218/DISPOSITION.md)的低阶变化在后半段消失，单独的差分功率仍可读。三个检查共享 context 0 五名原拟合人，第三项还使用其已有两套原生参数。收束特定持续性、两段强制匹配及按固定时刻转向的预案。转问[保留全时段有符号波形，用局部空间差分起伏给两支不同输入](edge_envelope_split_20261218/research_brief.md)，需区分投影前的等能与实际判别分工。

2026-12-18，[空间相对强度图单向交互](spatial_composition_anchor_20261217/RESULT_ANALYSIS.md)已登记 **NO_SIGNAL**，两 seed −9.105/−11.497 pp，合计 −10.301 pp，九人均降，同人会话类对 AUC .8583 → .7553。最初五轮 P 有 17 格源 ACC 较高，实际封存点 0 格较高，末段训练 ACC 反而 18 格更高。[训练程度分层](spatial_composition_anchor_20261217/curve_bins.py)中，60–70%、70–80%、80–90% 三个固定训练 ACC 档各有 18 对，P 每档源 ACC 全低、源 NLL 全高。分箱非因果匹配，不换点。此整法关闭。空间共同增益不变仍允许拟合人特有映射，尚不能单独归因于地图或交互。完整电极图再入主干前需有能排除相同问题的理由。

[提前路线复核](wave_power_review_20261217/research_brief.md)覆盖滤组时间耦合、集合与时间指派两项负判。本次空间图是其后第一项正式负判。原五名拟合人的[逐导功率观察](wave_power_review_20261217/ROUTE_INITIAL.md)保留为诊断，去除整体强度有利于同条真类比较但损失部分人内类别排序，不能直接推断端到端收益。提示起点的低频方向线索可能包含视觉反应，不把 cue4 解码等同于纯运动想象机制。

2026-12-17，[集合与时间指派](set_time_assignment_20261217/RESULT_ANALYSIS.md)把显式时间位置留给一支出口读模板，保留无序内容交互。P 50.608% 对 B0 52.324%，两枚 seed 分别 −2.546 / −0.887 pp，每次留一人仍负。高置信错判 798 → 577，NLL 1.489 → 1.373，但人内会话类对排序 .8583 → .8400，末段训练 18 格全低。登记 NO_SIGNAL。已训 B0 在有限置换中能用单点指派逼近打分，不能推出从头训练可以移除中间时序混合。与上一轮合看，降低过度自信不保证保留排序，不凭 NLL 扩大或另选点。下次要明确保留或重建哪些时间计算。

2026-12-17，[各空间行分别取时](filter_time_coupling_20261217/RESULT_ANALYSIS.md)在同一个有符号时空滤波器后给短支真实波形、长支放开行间同时性的局部波动。B0 52.324% → P 52.903%，净多 60 条，seed 0 / 1 为 +1.775 / −0.617 pp。六人均值受益，逐人留一仍正，但仅两人两次均升。原四门未过均值和逐 seed 方向，登记 NO_SIGNAL。高置信错判 798 → 566、类别频率偏离 .270 → .227，类对排序 AUC 却 .8583 → .8549，第二枚 NLL 反升。放开局部同时性并未稳定增强区别类别的能力。原实例不扩大，不按均匀程度补偿分数或换选点。后继需能区分减少偏向与保留真实判别信息。[上次路线复核](regional_span_review_20261217/research_brief.md)后共新增两轮正式负判。

**相位可跨滤组对齐，读成分类线索仍不及幅度。** [相对时长](duration_alignment_20261217/DISPOSITION.md)被错格或固定方向追上。用其他组给两格定角则[每个人会话](cross_group_phase_20261217/PHASE_MATCH.md)都胜过单载波，但[实际类别和残差方向](cross_group_phase_20261217/DISPOSITION.md)更支持幅度。转向[不同空间行是否必须同时出现](filter_time_coupling_20261217/research_brief.md)。[固定点核查](filter_time_coupling_20261217/ROUTE_DECISION.md)显示，逐行完整滤波与更便宜的逐抽头能量在全量梯度上接近，只看波动项则有区别。两臂只筛整法，必须保留简单解释。

**两项免训练反证减少了后继选项。** [组内两极](shared_context_review_20261217/CONSENSUS_RESULT.md)能对组间身份排序，但给跨尺度一致性再加时间一致性，两个 B0 交换后排序均降，交换前反向。暂不取代交互。[邻频带相对变化](ordered_band_change_20261217/DISPOSITION.md)的异人跨会话四类方向为负，自然邻接只胜 1.59% 其他路径。单带时间变化仍为正，保留跨度与共享问题。以上只来自五名原拟合人。

**L/R 优于 L/M 的旧结构取舍保留，新增证据收窄时差解释，未确立创新 A。** [旧权重复核](lag_value_review_20261217/ASSESSMENT.md)提示长支 L 被使用，短支恢复整图的即时影响很小。[新 seed 2、3 从头比较](lag_relation_cultivation_20261218/RESULT_ANALYSIS.md)中，L/M 对完整同期 B0 为 −0.087 pp，两次都负，主判 NO_SIGNAL，关闭本次解除约束的实例。原设计 L/R 作 C，对 L/M 为 +1.196 pp，按冻结取舍偏向保留 R。C 对 B0 为 +1.109 pp，两次均正，A05 −5.295 pp，恰用满一个回撤名额。C 相对 P 的 124 条增量中三人占 123 条，且较晚选点的 7 格贡献 101 条。C 比 B0 的审计 NLL 高 0.046。只支持本配方下的相对偏好，未隔离长支 L 的独立价值或证明分支互补。[原轮](lag_relation_split_20261216/RESULT_ANALYSIS.md)与本轮判决分开，未互换主臂、合并成绩或晋级。

[全九折已选权重机制复核](lag_mechanism_review_20261218/ASSESSMENT.md)覆盖 36 份 L/R 与 18 份 L/M。错配长支 L 使拟合 CE 在 36/36 格上升，源选模侧仅 19/36 格上升，均匀读取、乱序坐标同秩投影未见稳定净代价。短支双向替换对源 ACC 的即时项 −.017 pp，训练与选点历史项 +.176 pp，源 CE 有微小即时获益。[原日志敏感性](lag_mechanism_review_20261218/TRACE_CHECK.json)显示同一源 ACC 原差 +.159 pp 在两处历史时间坐标上对称拆分为同轮 −.2194、时间 +.3786 pp，不能归因为梯度分工或外推到原审计。由此将第一项核心结构的培育重点放在区分真实时差与一般投影约束。这个问题已用最后一次初始化检验。

[同秩乱序配对](lag_geometry_20261218/PAIRED_DETAIL.md)保留真实内容、值路径、共享 Q/K、尺度规则、对角方向与长短支正交余量。G1、G3、G5 在 seed 4 的审计 ACC、NLL 同时胜 P。P 和五控制均早期学得更快，末段源 ACC 都落后于 B0。几何门 7 项中 5 项未通过，不能以真实时差为核心机制继续投入，也不能声称统计等效。[五次描述](lag_geometry_20261218/TIMING_REVIEW.txt)整法对各自 B0 净增 81、6、56、59、143，共 +1.331 pp，A07 与 A08 贡献 276/345，A05 四次为负。前四次不并入晋级。若以后复核整法，关键证据是未暴露条件下的配对外推和个体风险。若解释归因，须区分共享关系处理、互补约束与学习节奏。[结果复核及处置](lag_geometry_20261218/result_review/DISPOSITION.md)保留载入异常的工程限制。

**共享关系前移后的早期优势与末段泛化要分开。** [PhysioNet 三臂的原始选点与同轮拆分](lag_physionet_20261219/RESULT_ANALYSIS.md)中，L/R 与 M/M 都更快学会拟合，末段源 NLL 均在 19/20 格落后 B0。L/R 每格更早选中，平均早 27.15 轮。按 L/R 选中时点比较，源 ACC 比 B0 高 2.208 pp，按 B0 选中时点则低 0.526 pp。L/R 对 M/M 的源差 +0.385 pp，同轮仅 +0.029 pp。不能据此更换审计点。[两库按拟合进度对齐、旧 B0 源侧替换](branch_relation_20261219/BOTTLENECK.md)仍见旧 PN 在高拟合阶段的概率损失。冻结旧 B0 去除各头的 key 共同偏好使源 ACC 20/20 格下降，抹平本支逐头成对差异使 NLL 19/20 格变差。两者支持保留这些能力，不能单独解释旧版退化。

**共同项的能量、实际分配和动作判别是三件事。** [同期四臂](branch_relation_20261219/RESULT_ANALYSIS.md)保留各自 Q/K 和头差异。P 末段训练 ACC 比 B0 低 1.479 pp，源 ACC 和 NLL 相对原生在两次训练方向相反，P−C 对称同轮仅 −0.0015 pp。[源侧首批](branch_relation_20261219/ALLOCATION_CHECK.json)的 P 实扣平方能量占两支原成对分数的比例从早期 4.15% 降到末段 1.13%，其中长支占 92.94%。非零操作与正交恒等式不能保证实现互补。[同库两轮原单点分解](branch_relation_20261219/FAMILY_DIAGNOSTIC.json)中，旧 L/R 对 M/M、新 P 对 C 的优势都主要落在动作组间。P−B0 的净跨组和同组内纠错分别为 +0.465、−0.021 pp，条件 NLL 变化 −0.00020。P−C 条件 NLL 下降 0.00522，保留为弱线索。组别与跑次嵌套，不能断言存在采集捷径。两轮并非独立人群，没有同期新旧对照。[复核与取舍](branch_relation_20261219/result_review/DISPOSITION.md)

**保留 R 有小幅作用，主动扣 L 的增量不足以支持双侧分配。** [同一 PN Run 的四臂 80 个原选点](short_common_20261220/ASSESSMENT.md)仅回放各自拟合及源验证。固定长支，在源侧移走短支 R 使组内 ACC 低 0.111 pp，不扣 L 时移走 R 也低 0.051 pp。扣 L 对短支完整仅改对 23、改错 12，左右拳净零，NLL 两 seed 分向。仅错换计算 R 的长支伙伴后，真配对的 NLL 两次反而较高。P 的删除敏感性大于 G，实际组内 ACC 却低 0.260 pp。P 权重关掉两侧扣减，同跑次组内排序仍比实际 B0 低 0.399 pp。拟合侧分数幅度对齐后，P 对 B0 的源 NLL 小优势消失。[交叉项与错配](short_common_20261220/TABLES.md)限制推理机制归因，未训练单侧控制。重开需有新证据解释如何保住长支动作排序并让正确伙伴提供可重复的额外判别，不能靠调剂量、重选或剩余 seed 救援。

**[五次重复的分差分解](shared_context_review_20261217/OFFSET_REPORT.md)** 显示，B0 和双速率同一人同一划分跨会话的逐类分数偏移内积中，84% 左右由各真类共有的平移贡献。B0 换真类的内积中约七成沿双手对脚舌轴。去掉温度尺度和换 seed 后仍可见，可能来自人、固定分区或交互，不能换算成可纠错比例。只追问单条试次内能否减少对这种分差的依赖。

**将偏移剔除后，动作排序对空间核的要求仍因人而异。** 已选 001 原生核的[交叉熵](conditional_origin_20261222/source_or_trial/GRADIENT_RESULT.md)和[去固定类偏移的会话内排序导数](conditional_origin_20261222/source_or_trial/RANK_RESULT.md)可见同一人的跨日方向有重复。后一项的每组面外拟合同人余弦 .273 / .320，错配 −.043 / −.057，源两人之差 .419 / .290，16/18 正。只变行增益的方向重复得更好，能量小。源差沿拟合人子空间保留的跨日内积有限。故值得检验能否在拟合时容纳分歧、推理时保留配套空间响应。不能推出新人需要哪个方向，也不能据此认定跨导或个体化有效。只用作候选取舍。

**在训练时分担个人差异，推理时等权合并，不能保证对新人的动作判别。** [五套空间核](source_banks_20261223/RESULT_ANALYSIS.md)在拟合数据偏向本人比均匀高 1.72 pp，错轮比本人低 5.19 pp。源选模人用相同权重，非线性后再合并比只用共同核高 .280 pp、比提前合并高 .217。保持各组对同一人的对应相对四序错配只高 .098，拟合侧重算两处 BN 后仅 +.029 且种子反向。001 对实际原生 −1.514 pp（−.849 / −2.180），净失 157 条，组内占 116，左右手排序下降，NLL 更高。[登记关闭](dsainet-source-banks-r1_decision.yaml)。不同人的空间需求可重复、条件拟合有效、多种响应有用都不保证来源对应有独立效用。重开需要无身份取用及区分同容量非来源替代的证据，不调偏移量或显示频率。

**时间均值的人间偏移可以被估计，减少它仍未解决输出偏向。** [跨轮复核](conditional_origin_20261222/research_brief.md)覆盖联合回读。[原生 38 个选点](conditional_origin_20261222/RESULT.md)用拟合类差的正交补估人均偏移，改两支压缩后的共同输入，保留各格相对差和拟合类均值差。同一批源选模人，001 / PN 中间偏移的平方范数仅余 .351 / .357，四分数的均值偏向却达到原来的 1.088 / 1.057，ACC −.603 / −.050 pp，六对排序均降。停止此固定校正，不改剂量。先区分人间响应方向与普通增益，不能把减少中间层的人间距离作为解码增量的充分依据。

**最近三项正式负判已完成[跨轮复核](regional_span_review_20261217/research_brief.md)。** 在中线及左右各自相对中线的时间子空间上，两个节律带的跨人四类方向强于简单逐导相对能量，却和整体移位只差 .00064。[咨询及反证](regional_span_review_20261217/ROUTE_DECISION.md)表明，只用另四人参考，P 对两份 B0 拟合残差的跨会话四类方向均负且低于错位。停止这项新前端及寻址解释，不把静态类别方向换算成解码增量。

**让持续水平只以一阶响应进入双尺度网络，原配方几乎没有学起来。** [整法九折](level_tangent_network_20261217/RESULT_ANALYSIS.md)的 18 格训练末段仅 25.10%–30.04%，[采样梯度](level_tangent_network_20261217/GRADIENT_HEALTH.txt)在全部格都有超过 50 的记录，B0 峰值 11.53。未见人 ACC 由 52.324% 降至 28.858%，九人均损失超过 10 pp。[关闭当前实例](dsainet-level-tangent-network-r1_decision.yaml)，不能把共同配方下的拟合障碍概括为持续水平无效或条件仿射的表达上限。与前两项正式负判共同触发跨轮选题复核。

**单状态保留了部分排序能力，仍有两处较大回撤。** [远段消息读取本格协方差](remote_context_memory_20261217/RESULT_ANALYSIS.md)，早段训练领先 8.58 pp，末段源 ACC 低 .29 pp，审计 −1.350 pp。A03 的类对 AUC .945→.947，预测频率更偏，ACC −10.417 pp。A06 的类对 AUC .824→.732，ACC −7.465 pp。单纯偏向不能解释两处损失，且受固定拟合分区混杂。[关闭本实例](dsainet-remote-context-memory-r1_decision.yaml)，不推断必须保留两套分支。

**抑制共同水平后，部分偏向减小，类别排序也变弱。** [长支读余弦偏离，短支读正弦差](trial_distribution_split_20261217/RESULT_ANALYSIS.md)在最后压缩处消去试次各神经通道的恒定平移。末十轮训练 ACC 在 18 格全部提高，源 ACC 却低 1.60 pp。开发审计两次分别 −5.189／−5.459 pp，均值 −5.324 pp，四人回撤至少 5 pp。[原分数复算](trial_distribution_split_20261217/BIAS_OBSERVATIONS.json)显示预测频率 TV .270→.256，六对类别 AUC .858→.794，七人下降，不能通过降低偏向就推断判别改善。未区分丢失绝对水平、单频周期映射和分支组织的作用。[关闭该实例](dsainet-trial-distribution-split-r1_decision.yaml)，不调频救援。

**同一人的四类预测方向在换会话和训练重复后仍常相似。** [十二轮封存复查](bias_direction_review_20261217/research_brief.md)的原生 B0 只计一份相同预测，另列 seed 2–4。两组同人 T/E 余弦 .85／.93，异人 −.03／−.04。每个人也总绑定同一划分，不能分开人和拟合来源。高偏向会话仍有排序线索，同时排序也较弱，不拿两种指标相减估计可追回的准确率。[提前复核](bias_direction_review_20261217/ROUTE_DECISION.md)覆盖谐波寻址和类别回写两轮。外围频带参照在五名拟合人的总波动上付出很大代价，暂停空间白化，转问能否只在单条内部阻断神经特征的共同偏移。

**用最终类别方向绑定跨支交互，并没有把拟合线索变成未见人收益。** [两个尺度互传四类分差](class_pair_exchange_20261217/RESULT_ANALYSIS.md)删除 inter 的自由注意力，以接收者的六对权重分配供体四类均值，整段回写。封存点源 ACC +0.40 pp，审计两枚 seed −1.640 / −0.598 pp，合并 −1.119 pp，逐人留一都为负。A05 seed 1 的两类偏置比原生更重，没有确认病因。[关闭实例](dsainet-class-pair-exchange-r1_decision.yaml)，不追扫方向或按人选接线。证据没有分开三维信息限制、分类方向回写、删掉逐格交换和容量变化。

**改变短支的寻址依据能加快早期拟合，未带来稳定的解码增量。** [格内谐波寻址](harmonic_key_attention_20261217/RESULT_ANALYSIS.md)用均值池化丢掉的第一对正余弦决定短支读取哪些格，保留原生波形和实值路径。11–20 轮训练 ACC 高 5.02 pp、源 ACC 16/18 格领先，末期优势缩小；审计改对 1,112 条、改错 1,113 条，−0.010 pp，两 seed 方向相反。九人平均 NLL 低 0.0284，主要在同错试次，第二枚种子和部分留一结果反向。[NO_SIGNAL](dsainet-harmonic-key-attention-r1_decision.yaml)关闭本组合。保留[压缩前信息规模](paired_change_tokens_20261217/DISPOSITION.md)与下游用途的区分，不把早期加速、相近均值或同一批 B0 错误的重复纠正当作结构增益。

**跨人可复现的成对关系还不能保证联合学习有用。** [同源成对编码](mirror_pair_encoding_20261217/RESULT_ANALYSIS.md)从波形方向构造消除自乘和行效应的二次关系，交换左右后取不变和反号两部分。[五人源侧](mirror_pair_encoding_20261217/research_brief.md)的类对比可复现，近区错配大多接近。实测训练末十轮 P 在 18 格都领先，源 ACC 平均却低 4.15 pp，九折低 5.864 pp，九人均降。[同一份审计分数](mirror_pair_encoding_20261217/PAIR_INTERPRETATION.json)只比左右手时净减 105 条，只比脚舌时净减 520 条。关闭[本实例](dsainet-mirror-pair-encoding-r1_decision.yaml)。保留可否在既有解码线索之外带来增量的问题，暂不继续调整同源表。

**同一批原生错误会在不同结构上反复贡献增益。** [时差关系分解](lag_relation_split_20261216/RESULT_ANALYSIS.md)在 11–20 轮训练和源准确率均领先，末段源优势消失。九折 P−B0 为 +0.839 pp，两个 seed 都为正且风险过门，仍未达到 +1 pp。[判决](dsainet-lag-relation-split-r1_decision.yaml)关闭本实例。总净增 87 条，A08 净增 91 条。该人与双速率初筛[共同改对 112 条、共同改错 35 条](lag_relation_split_20261216/SHARED_ERRORS.json)，共同净增 77 条，来自同一批原生预测。其余的纠错并不相同，现有比较仍不能识别时差分解或分层匹配的专属作用。首批部分复用只把 12 格原生引用合入本轮，另 6 格实跑。相同参照不增加重复数。

**第一项结构创新仍待确立。**[双速率分层注意力](nested_rate_attention_20261214/RESULT_ANALYSIS.md)保留了拟合能力，但九折仅 +0.694 pp，两次方向相反，去掉 A08 后净增为零。[三臂扩大复核](nested_rate_replication_20261215/RESULT_ANALYSIS.md)只判新 seed 2、3、4，P−B0 为 −0.720 pp，仅 seed 3 正向，逐次留出一人仍为负。A08 从原净增 72 条变为净减 17 条。P−C 虽为 +1.215 pp，但普通双网格 C 在 A01 的 seed 2 出现极端采样梯度与源验证损失尖峰。去掉 A01 后 P−C 为 −0.412 pp。关闭本实例，不将弱对照上的优势归因于分层。若另查稳定性，先用源侧证据区分归一化方式和训练异常。

共享波动条件投影和[双视图交叉配对](crossed_view_pairing_20261214/RESULT_ANALYSIS.md)都未过九折整法门。两轮均只和原生 B0 比较，不能据此判断简单相加或同配的相对价值。[独立功率图](shell_path_contrast_20261214/RESULT_ANALYSIS.md)在训练与源验证阶段已经落后，优先查明保留了哪些可学信息，再考虑更早的编码替换。同人跨日按另一种信息条件选题。[当前待区分的问题](#当前待区分的问题) · [F 条件式路线](../../../_work/integrated_research_strategy_20261213/REPORT.md#s6)

[2026-12-13 专题 A–F](../../../_work/integrated_research_strategy_20261213/REPORT.md#s1) 与候选稿共用历史记录。事后复算和代数反例帮助选择对照，不增加独立实验次数。选题随新证据调整，不构成实验排期。[G 的用途核查](../../../_work/independent_confirmation_strategy_20261213/EXPOSURE.md)将 OpenBMI 原预留 18 人列为待核实对象，按[共享保护边界](../../../references/CONFIRMATION_COHORTS.md)隔离。运行与判决分别查 [State](STATE.yaml) 和 [Evidence Index](EVIDENCE_INDEX.yaml)。

## 基模设计先验

**分清投影前后的可用信息。** [双速率专题 §2、§5、§9](../../../NESTED_RATE_ARCHITECTURE_REASSESSMENT.md)说明，保留两个半格可以恢复该接口上的整格均值，却不能让同组时间处理取回此前两条空间投影已同时丢弃的方向。两轮共五次 P−B0 为 −0.154 pp，只作已暴露九人的描述，未证非劣；普通双网格的单格异常不支持给 P 改配方。若再讨论反差分配，先给出不靠事后获益人分组的定位与取值反预测。转向空间时，区分在原两条投影上做滞后加工和让时间差直接访问行空间外的输入。[试次抵消](trial_spatial_canceller_20261212/research_brief.md)及[投影后轨迹](composed_spatial_trajectory_20261205/research_brief.md)未单独解决后一问题；[固定平面时延](electrode_delay_projection_20261118/QUALIFICATION_REPORT.md)不支持预设一个共同传导方向。

原论文的 Fine／Coarse 分支从同一输入构建不同时间感受野，intra 后的 inter 执行跨注意力交互。尺度差异不能直接赋予生理功能。论文的双向交互、共享评分与回注标量的必要性尚未由单项消融分别识别。本地实现、窗口、规范宿主及实际读出须按具体合同核对。论文陈述、解读、本地行为和实验效用各自保留边界。[作者论文](../../../../refs/paper-cards/dsainet/DSAINet-paper.md) · [X-Ray](../../../../refs/paper-cards/dsainet/DSAINet-paper-xray.md) · [综合笔记](../../../../refs/paper-cards/dsainet/DSAINet-note.md)

**先共享、再分化是可检验的解释。** 本地 1000 点输入经 Avg4 和 Avg8 后只剩 31 格，内部相邻两格在原信号上仍重叠 123 点。粗细两支首次进入各自 intra 前，初始化时都得到两倍的同一输入。表征相似、固定权重下可替换、从头训练可删支是三个问题。改变分工时要辨明是否连共享直通也一起删掉。MVCNet 的辅助支只参加训练，其删支结果无法说明这里能否删掉一条推理支路。[原生实现](../../../../refs/models/DSAINet-main/DSAINet-main/model/DSAINet.py) · [A 原生结构](../../../_work/dsainet_scientific_retrospective_20261213/REPORT.md#native) · [B 辅助训练复盘](../../../_work/mvcnet_scientific_retrospective_20261213/REPORT.md)

## 宿主与数据边界

规范原生 DSAINet 为 B0。BNCI2014001 cue4 同类九折每折五人拟合、两人源选模、一人开发审计、一人排除。训满 100 轮，现行选择窗为第 15–100 轮，取两名源人等权 raw NLL 最低点，并列取早。旧 P0、旧选窗与当前 B0 分开解释。九人均已用于开发，新 seed 只能增加训练重复。下文 P 指候选，C 指当轮控制，pp 为准确率等指标的百分点差。[L3](../PROJECT_PROMPT_v4.7.md) · [九折协议](development_protocol_20261208/PROTOCOL.md)

## 主要认识与反例

### 结构初筛中哪些优势值得复核

共用空间组合投影曾在 seed 0/1 通过九折开发门，对 B0 为 +2.56 pp，对同初值独立更新的控制为 +2.91 pp。去掉 A08 后对 B0 仅 +0.11 pp。三个新 seed 上对 B0 为 −0.334 pp。保留原初筛通过和复验失败两个判断。这样可以区分首轮是否值得复核，与该结构是否已有稳定效用。[首轮逐人结果](serial_screen_v42_20261201c/repair_c0/analysis/SUBJECT_RESULTS.md) · [复验报告](spatial_projection_replication_20261202/analysis/REPORT.md)

粗支交互前直达读出相对对称细支控制在两轮中均占优（+3.13、+1.56 pp），相对 B0 却从 +2.97 变为 −1.59 pp，复验中 A08 平均回撤 13.31 pp。分散组间接线相对集中控制也两轮均值占优，但对 B0 的方向未跨 seed 复现。因此要同时看原生净效用、机制差异和逐人风险。[粗支首轮](serial_screen_v42_20261204c/analysis/REPORT.md) · [粗支复验](intra_direct_readout_replication_20261204/analysis/REPORT.md) · [组间接线复验](group_route_replication_20261204/analysis/REPORT.md)

### 粗细表征与交互

**保留持续水平对读数的作用，暂缓用轨迹限制全程选时。** [原位首段波形](conditional_evidence_20261222/RESULT.md)以固定单位方向补入原生分数，001 源验证 +1.852 pp，PN −.005。提示混杂未排除。[真实池化位置](conditional_evidence_20261222/PATCH_RESULT.md)的格间变化 T 在 001 仍 +1.577 pp，PN +.191、重复反向。格内剩余不能说明必须学全局时间旋转。[同权交叉复核](signal_and_address_20261222/RESULT.md)只将去均值轨迹用于全部选时，保留完整内容 N，001 / PN 为 +.275 / −.234 pp。反过来只让 T 提供值与直通，−6.829 / −2.286。只在 inter 用 T 选时小幅同向，NLL 均变差。旧点定向干预，均无重训或新审计。保留完整内容的学习机会，停止 T 控制所有寻址。

**保住全局均值不足以支持迁移局部时序预测器。** [跨尺度时间预测器](context_transfer_20261222/RESULT_ANALYSIS.md)在原生 inter 位置用供体两邻格到中点的岭映射读另一支，九折 −0.820 pp（−1.485 / −0.154），[登记 NO_SIGNAL](dsainet-context-transfer-r1_decision.yaml)。末十轮源 ACC 两次较好，原单选点源 ACC 与开发审计两次均低。A01 在 s0、s1 为 −22.049 / +3.819 pp，九人有六人跨次反号。保留单点与训练轨迹的区别，关闭当前实例。没有证明逐点交互无用，也无证据支持按审计结果改选点。

**同一已选模型的 intra 和 inter 对供体选择的依赖很不同。** 38 份 B0 [源验证对照](inter_evidence_20261222/RESULT.md)中，双向 inter 全换成供体 V 的均值，001 / PN 四类 ACC +.039 / +.016 pp，NLL 均升约 .016。只切掉两条跨支消息，ACC −1.317 / −.915 pp，两库两次组内排序均降，NLL 却均好。相比之下，[intra 换均匀](event_or_query_20261220/SOURCE_RESULT.md)两库均损失超过 12 pp。保留分支独立的地址选择和 inter 全局值，暂缓更复杂的逐点派发。用共同查询的供体联合票调整 inter，排序未稳定胜错配。保留训练中可利用个别消息和动作的可能，固定点干预不说明平均重训足够。

**混用摘要的线索比固定分工强。** 旧源侧比较中，激活均值与能量各给一支，较两支同用一种的平均优势在有、无 inter 时分别为 +1.369、+1.034 pp。九人中无人跨两个后端和两个 seed 都支持固定由粗支接能量。两组比较共用数据和原生参照，适中用量也可能解释差异，不能据此认定跨支交互必要。[A 池化复盘](../../../_work/dsainet_scientific_retrospective_20261213/REPORT.md#pooling) · [F 逐人复算](../../../_work/integrated_research_strategy_20261213/EVIDENCE.md#d-old)

**改变信息来源未必带来原生净收益。** 跨支 FFN 门控对等剂量自门控两 seed 均正，平均 +0.96 pp，对 B0 却为 −0.85 pp。同刻共波动读出没有稳定超过 B0 和错时读出。供体消息减同刻参照对 B0 和等范数错时参照仅 +0.28、+0.17 pp，均跨 seed 反向。三种固定接线均登记 NO_SIGNAL，不能合并推断双支无用。

- FFN 门控见[设计](inter_ffn_cross_gate_20261209/research_brief.md)、[分析](inter_ffn_cross_gate_20261209/analysis_verified/ANALYSIS.json)和[判决](dsainet-inter-ffn-cross-gate-r1_decision.yaml)。共波动读出见[分析](coscale_readout_20261208/analysis_verified/ANALYSIS.json)与[判决](dsainet-coscale-readout-r1_decision.yaml)。
- 同刻参照见[设计](inter_value_reference_20261208/research_brief.md)、[完整性核验](inter_value_reference_20261208_torch113_repair1/analysis_verified/RECOVERY_INTEGRITY.json)、[分析](inter_value_reference_20261208_torch113_repair1/analysis_verified/ANALYSIS.json)和[判决](dsainet-inter-value-reference-r1_decision.yaml)。

**两支对同一组时空信息的依赖不同。** 两库原生 38 个选点仅在各自源人上，第二次池化后去掉拟合人三维时变类差，001／PN 首位下降 12.30／18.63 pp。[直接头和两支分开解释](trial_reference_20261223/locked_component/RESULT.md)、[局部斜率](trial_reference_20261223/locked_component/SLOPE_RESULT.md)都不足以恢复原效用。[仅删长支](trial_reference_20261223/locked_component/BRANCH_RESULT.md)下降 8.07／12.24 pp，仅删短支下降 1.78／.58。短支已删时，保留长支相应回传两库均高约 2.87 pp。叠加同样直接头后，删短支却仍比两支完整低 .84／.12 pp，四次均负。[独立质疑和处置](trial_reference_20261223/locked_component/review/DISPOSITION.md)要求的同头同参数比较现已在 001 完成。[联合学习后](delayed_contrast_20261223/RESULT_ANALYSIS.md)，原选模人上 P 恢复短支完整访问的变化约 −0.04 pp，去直接项 −20.79，单看直接项 −5.11。错位、改换分支和指定回传也未显示稳定优势。两库原生探针和本轮可学习方向并非同一投影，不能推出普遍回传无效。收束本次延后限制，只有出现超出强 C 的可复验效用和针对性使用证据才重审。时刻与视觉提示仍未分离。

**原生对时间顺序敏感，不能推出应再加入局部先后关系。** [选题复核](trial_reference_20261223/FIRST.md)覆盖多相与相交方向。原生旧点只在原选模人上读数。同时去掉两支 ConvTime 栈在序列翻转共轭和位置相加前内容反号下均变号的量，001 / PN 首位 −.51 / −1.04 pp（[初算](trial_reference_20261223/ORDER_RESULT.md)）。[相对两种背景的复核](trial_reference_20261223/COOP_RESULT.md)说明对长支而言单格响应相加已经保留大部分首位。[受限邻域的等级顺序](trial_reference_20261223/order_mechanism/LOCAL_RESULT.md)不能稳定区别普通时间趋势，停该读法。

### 事件时间与共同学习

**先对齐事件，再解释尺度。** 001 的 DSAINet cue4 从提示起取 [0,4) 秒，MVCNet 旧四秒窗相对提示为 [−2,2) 秒，提示后首半秒落在其第 5 个均值格。PN 按任务标记截取，不能据此确定屏幕亮起或本人开始想象的时刻。[时间原点核查](../../../_work/mvcnet_time_coordinate_20261223/REPORT.md) · [PN 预处理](../../../../scripts/prepare_physionet_mi_for_dsainet.py)。按协议截窗时，提示附近的 EEG 可以为指令式任务提供有效预测信息。提示与动作类别绑定时，跨人收益仍不足以区分视觉、眼动、注意、动作准备及想象活动。[眼电与试次复核](../../../_work/mvcnet_time_iso_interpretation_20261223/REPORT.md)

[原生前端](../../../../refs/models/DSAINet-main/DSAINet-main/model/DSAINet.py)把 1000 点变为 31 格。步长 32 点，内部单格理论感受野 155 点，在 001 和 PN 的 250 Hz 输入上分别为 128 和 620 ms，在 [Zhou 的 200 Hz 输入](../../../../refs/models/DSAINet-main/DSAINet-main/preprocess/Zhou2016.py)上为 160 和 775 ms。位置表按输入序号取值。对各自独立训练的固定窗口，序号与相对标记的毫秒数一一对应。单改单位没有增加信息，物理尺度是否需要统一取决于判别规律能否跨协议复用。[MVCNet 的 Zhou 复核](../../mvcnet/research/zhou_clock_20261223/CLOSEOUT.md)将标记后 [1,6) 改为 [0,5) 秒，M4、A 分别提高 5.129、5.922 pp，同窗 A 仍低 1.841 pp。换窗同时改变首尾覆盖，不能单独归因于首秒，也不能当成 DSAINet 的结构收益。

**观察多长、依赖哪个时刻、是否保留局部先后和正负变化，要分开判断。** 对 38 份已选 B0，在参与选模的源被试上只交换前 8 格相邻位置向量，001／PN 的 ACC 分别变化 −4.731／−2.192 pp，只交换后段则为 −0.289／+0.054 pp。[内容与位置一起移动](spatiotemporal_access_20261220/CLOCK.md)比只移动一方损失小。后段对这组交换不敏感，尚未证明对真实波形时移不变。长支也可能依赖精确时刻，短支也可能跨位置识别局部模式。

[另一项干预](spatiotemporal_access_20261220/localize.py)在首次 Avg4 后，对每个通道抹平一段有符号响应，用该试次全程均值替代。该响应取自 ELU 的奇分量，即正、反号输入的输出之差的一半。O1 改前 64 点，O2 改余下 186 点，O0 同时改两段。这里与位置表干预处在不同层，卷积支持也跨过分界。下表由[原始汇总](spatiotemporal_access_20261220/LOCATION.md)作差，单位为 ACC 百分点。

| 源验证 | 仅改前段 O1 | 仅改后段 O2 | 两段同改 O0 | 已改前段后再改后段 O0−O1 |
|---|---:|---:|---:|---:|
| 001 | −13.194 | −1.876 | −17.462 | −4.268 |
| PN | −25.248 | −1.606 | −23.537 | +1.711 |

前段完整时，抹平后段使两库 ACC 都下降。前段已被抹平时，再抹平后段对 001 损害更大，PN 的 ACC 却回升。固定权重下的分布变化也可造成这种现象，不能据此删除 PN 后段或硬切早晚两支。同一批源人上，[用首秒模板补入完整 B0](conditional_evidence_20261222/RESULT.md)，001／PN 的 ACC 变化为 +1.852／−0.005 pp。移除损失衡量已有依赖，不能代替新增效用。

**试次内出现得早、持续得短、训练中学得快是三种性质。** [PN 四臂](access_pn_20261223/RESULT_ANALYSIS.md#训练健康分析)第 1–10、41–60、91–100 轮的平均源 ACC，P−B0 从 +6.26 降至 −2.53、−3.74 pp，P−D 却从 +0.01 升至 +1.75、+1.98 pp。随训练推进，联合模型相对直接头的优势增大，B0 却反超了联合模型。没有该直接头的 [L/R 和 M/M](lag_physionet_20261219/RESULT_ANALYSIS.md)也都前期领先，末段各有 19/20 格源 NLL 落后 B0。共享前端学到了什么、深层路径是否受抑制、分数尺度如何变化，仍是竞争解释。未证实提示诱发了优化捷径或梯度饥饿，PN 四臂数值沿用[设备风险限制](access_pn_20261223/RECOVERY_CLOSEOUT.md)。

**判别互补要看纠正和损失发生在哪里。** [MVCNet 001 的 S 与普通细分 F](../../mvcnet/research/signed_detail_001_20261222/CLOSEOUT.md)在提示后首半秒分别贡献附加项真类平均分差的 75.2% 和 70.8%。S 比 F 净多对 147 次，来自跨组少错 158 次、组内多错 11 次。S 对 M4 仍因手报脚舌增加 2.758 pp 而停止。DSAINet 两库 P、C、D 的[模板权重能量](access_four_20261223/TWO_DATASET_RESULTS.md)也都约有一半集中在前 8 格。权重能量、分差贡献、净改对数衡量不同性质。MVCNet 此轮按[每名源被试内部划分](../../mvcnet/research/mvcnet-signed-detail-001-v1.yaml)，DSAINet 四臂整人选模，两边只借鉴解释，不合并成绩。

### 时间尺度与训练

**两路能复原输入仍不足以保证增量。** [二 A 的共同误差改案](time_mode_competition_20261216/research_brief.md)在合成脉冲和模式混合里，按分配范数匹配后不及独立收缩，未训练。[时间点与全段模式分配](time_mode_allocation_20261216/RESULT_ANALYSIS.md)在原生 31 格独立收缩后对称重分配，拟合接近 B0，新人两次方向相反、逐次留一均负。[关闭这一组合](dsainet-time-mode-allocation-r1_decision.yaml)，未判定共享误差的所有可能实现。后续若再分配，应先说明它能利用哪种原本不可达或容易被遮蔽的判别关系。

**在已压缩的 token 上重组时间，不能直接回答压缩前缺什么。** 两种完整后端对同期 B0 均为双 seed 下降。[有序三段切分与汇聚](dsainet-ordered-segment-evidence-r1_decision.yaml)平均 −1.56 pp，个体风险门通过。[多分辨率金字塔](dsainet-token-pyramid-r1_decision.yaml)平均 −2.71 pp，A09 回撤 11.46 pp。两项 NO_SIGNAL 只关闭原组合，各部分贡献未单独识别。

原生共享直通输入经 intra 可以恢复局部线索，但在粗支跳连上固定低通对 B0 两 seed 均负，平均 −0.91 pp，对等量细支放置平均 −1.05 pp 且方向反转。关闭该算子在此处的固定用法。[设计](coarse_skip_bandwidth_20261208/research_brief.md) · [分析](coarse_skip_bandwidth_20261208/analysis_verified/ANALYSIS.json) · [判决](dsainet-coarse-skip-bandwidth-r1_decision.yaml)

粗支逐 token 局部跨度 P−B0 两 seed 为 +5.57／+2.62 pp。P−C 方向和个体风险未过冻结门。固定已训权重后，换成试次均值可保留效用。结果削弱推理时逐位置调度必要性的解释。固定比例双跨度从头训练在三个新 seed 均劣于 B0，不能据此断定先前收益来源。[原筛查](coarse_local_span_20261206/analysis/REPORT.md) · [同权重诊断](coarse_local_span_replication_20261206/CPU_DIAGNOSTIC_REPORT.md) · [静态双跨度](coarse_static_span_20261206/analysis/REPORT.md)

### 早期编码与二阶线索

**波形支保留原生编码也可能学到难以迁移的组合。** [最近五项的复盘与定向咨询](sensor_power_wave_20261216/research_brief.md)之后，放开共用时间核、先压成两条空间波形及双向交互，在长支同时学习逐导局部能量的空间反差与空间投影能量，和独立波形支晚融合。逐导条件残差在五名拟合人间有弱同类方向，但[九折结果](sensor_power_wave_20261216/RESULT_ANALYSIS.md)九人均值全降，末段训练 17/18 格更好而源 ACC 没有一格更好。[关闭该组合](dsainet-sensor-power-wave-r1_decision.yaml)。与固定功率图连训练也落后的情形有别，不能共推能量线索不可用。下一项需说明会保留哪些有利于迁移的共享结构，并区分模型容易拟合和新人的收益。

**跨人同类重合的比率不等于跨人解码增益。** [五名拟合人的源侧分解](cross_ratio_bank_20261216/DISPOSITION.md)显示去滤组共同增益后，单位波动中的同类对比更一致，但共同幅度也承载了大量未归一化类别内积。[双支增益分离](gain_split_stem_20261216/RESULT_ANALYSIS.md)保留细支原波形、粗支去增益，末十轮训练 16/18 格更好，封存点源 T/E 及审计平均反而更差。两 seed 为 +0.251、−2.488 pp，A01 两次均受损，均值 −10.677 pp。[NO_SIGNAL](dsainet-gain-split-stem-r1_decision.yaml)关闭这项分配，未辨识反向分配或独有分工。近期五轮共用逐值一致的原生预测，反复出现的早选和回撤需按同一批人理解，不能以此挑人、另选点或认定更晚更好。

**同人跨会话可重复的空间反差，仍须说明它给跨人解码增加了什么。** [滤波组间空间反差](filter_covariance_contrast_20261216/RESULT_ANALYSIS.md)在原生空间压缩前保留波形，按本组相对其余时间核的协方差反差做双侧加权。指定折五名拟合人的类别方向可重复，异人相似度却低于仅逐导的替代。已暴露九折中，P 末段拟合接近同期 B0，两个 seed 审计均下降，A01、A09 均触及 5 pp 损害线。[关闭此组合](dsainet-filter-covariance-contrast-r1_decision.yaml)，未训练逐导对照，跨导的独有作用仍未知。[四轮同参照核验](filter_covariance_contrast_20261216/FOCUS_REVIEW.txt)显示本轮与空间轴延迟、跨半段预测、时间模式分配的 B0 逐行相同。A01 seed 0 的回撤均伴随 P 早选，A09 seed 1 的重复回撤在选点接近时也出现。共享人员与基线，不能据此认定统一选点故障。再考虑相近结构时，优先区分能跨人保留的判别增量和仅在同人内稳定的变化。

**跨段可预测的空间成分可能仍含判别信息。** [跨半段空间预测](cross_half_spatial_20261216/RESULT_ANALYSIS.md)保留每组两行，在其正交补上用对侧半段估计校正。初值可预测方差大，同人错试次也近似。相同新人九折中末段训练 ACC 18/18 更高，选点源 ACC 均值却更低，审计两次均负，逐次留一不能逆转。[关闭此实例](dsainet-cross-half-spatial-r1_decision.yaml)。共模、有效信号误扣、源依赖仍未区分。与下项共享人群及 B0。再做分离，应解释保留哪部分判别线索，或给出可在源侧区分干扰与有用成分的预测。

**新增空间方向在源侧可用，不保证新人效用。** [空间轴延迟投影](spatial_axis_delay_20261215/RESULT_ANALYSIS.md)在保留后端与原配方的九折比较中，P 的选点双源 ACC 平均略高 1.00 pp，审计两次分别 −0.347、−0.772 pp，A01 两次均降且平均 −9.983 pp。[原判决](dsainet-spatial-axis-delay-r1_decision.yaml)关闭每组一个方向固定延后四点的实例，不以延训或换时延追救。A08 seed 1 的旧参照分叉在同 GPU 编号也出现，设备编号单独不足以解释，保持原值隔离。若再利用空间对以外的变化，需要可区分的条件预测，不能只凭可达性。

**合成保真和胜过弱控制都不足以证明结构有用。** [试次内正交空间参照抵消](dsainet-trial-spatial-canceller-r1_decision.yaml)在合成输入上保留主方向，对同期 B0 却为 −1.85 pp。[持续空间槽](dsainet-persistent-spatial-slots-r1_decision.yaml)平均 −9.98 pp，九人同降，五人回撤至少 10 pp。两项 NO_SIGNAL 限于整套实现，未拆分空间投影、时间编码和交换各自的作用。

同滤波组有符号差分对 B0 为 −0.45 pp，对等剂量错组为 +1.68 pp，两项均跨 seed 反转，A04 对两参照回撤都超过 10 pp。关闭固定接线。[判决](dsainet-tokenizer-pair-differential-r1_decision.yaml) · [分析](tokenizer_pair_differential_20261209/analysis_verified/ANALYSIS.json)

**同刻乘积的历史参照有冲突。** 原 0.25 实例对 B0 平均 +2.87 pp，对总功率 C 仅 +0.13 pp，均跨 seed 反向，且两人回撤至少 5 pp。A 复盘 N150 的 A07、seed 1 中，B0 与其他记录的选中权重摘要、源轨迹及审计行一致，576 条分数却整组恒定，正确数为 144 对 306。差额足以改变 C−B0 的单 seed 方向，不影响 P−C。根因未明，原数和原判决保留，暂不据此提升总功率路线。复用需分别核对预测、拟合和权重身份。[原报告](tokenizer_pair_coactivation_20261207/analysis_capacity2g/REPORT.md) · [A 冲突定位](../../../_work/dsainet_scientific_retrospective_20261213/REPORT.md#anomaly) · [复用边界](../baseline_reuse/README.md)

### 选模与效用判读

**统一换成双源 ACC 选点会提高这批人的分类准确率，也会改变候选相对原生模型的差距。** [双 checkpoint 专项](dual_selector_20261224/RESULT_ANALYSIS.md)在同一轨迹比较 R0（双源 raw NLL 最低）和 R1（双源 ACC 最高）。九人、seed 2/3、54 次新拟合含完整同期 B0。R1 三臂平均 +2.784 pp，两 seed 和九次留一均正，但三臂 NLL 各增加 0.197–0.477 nat。D170−B0 由 −0.858 变为 +0.849 pp，位移跨 seed 反号。D158−B0 由 −1.495 变为 −3.443 pp，下降至少 5 pp 的人从 A05 换成 A01。[配对图表](dual_selector_20261224/PAIRED.html) · [KEEP_R0 判决](dsainet-dual-checkpoint-fairness-r1_decision.yaml)。两例是按旧源人代理挑出的极端，未达到预设强交互。今后比较仍统一用 R0，解释微小结构差距时同时看学习阶段和个体风险。只有未用于挑极端的方法及独立人群再验证，才能把这种敏感性推广到其他架构。

**同一批训练换选点可以翻转增量方向。** 旧 1–100 轮窗中，去重 B0 的 45 个 seed×折有 10 个在前三轮选中。[源侧核查](../../../_work/research_knowledge_20261208/SELECTION_CHECK.md)促成[新窗口](development_protocol_20261208/PROTOCOL.md)。跨头共识的两次比较有 54 对相同源轨迹，17 个选点改变。P−B0 从 +3.675 变为 −0.212 pp，P−等熵 C 从 +2.508 变为 −0.367 pp。旧轮对等熵 C 的增量在两 seed 上方向相反，两轮均 NO_SIGNAL。此例支持选模敏感性，不能当作两批独立训练。[原筛](inter_head_consensus_20261207/analysis/REPORT.md) · [复核](inter_head_consensus_recheck_20261208/capacity_repair2/analysis_verified/REPORT.md) · [复核判决](dsainet-inter-head-consensus-recheck-v1_decision.yaml) · [A 轨迹配对](../../../_work/dsainet_scientific_retrospective_20261213/REPORT.md#nine)

**两 seed 能揭示明显退化，近零时难分小增益。** [九折专项](../../../_work/dsainet_ninefold_reliability_20261213/REPORT.md)覆盖当前窗 12 轮，均未达到原宿主均值门，也没有一轮双 seed 均涨。最佳 D153 +0.280 pp，去掉最大贡献人后 −0.206。源验证与开发审计增量的相关性受极端退化主导。W3 虽会更换 173/216 个 P 的选点，没有替代点目标预测。保留原选点，通过训练记录判断是否值得有限适配。[配对复算](../../../_work/workflow_second_batch_20261213/RECHECK.json)

**重复基线不等于重复证据。** 216 格 B0 的 18 个坐标对应 21 种预测。D161 对 D155 的 A04 出现训练分叉，A07 seed 1 同登记权重却异输出。D161 相对 D160 的 T/E 各 9 行分数变化，集中于批内第 27 条，仅 1 次分类改变。即使仅让该格 B0 在全部可能正确数间变化，整轮增量上界仍为 +0.772 pp。保留原判决并隔离冲突身份，不拿多数结果替换。历史 D149 同坐标曾出现整组常数，根因仍待核。[逐会话核查](../../../_work/dsainet_ninefold_reliability_20261213/A07.csv) · [参考范围](../../../_work/workflow_second_batch_20261213/RECHECK.json)

八轮回放中，全九折双 seed 下按第 15–30 轮与第 15–100 轮选点，P 对 B0 的源侧平均差方向都一致。缩到三折单 seed 后，每轮 168 个组合中有 97–161 个同向。短训练或冻结探针阴性不能普遍否决需重学表征的结构。若合法源轨迹显示训练障碍，再考虑有界配方适配。[回放](../../../_work/architecture_maturation_20261210/HISTORICAL_REPLAY.json) · [配方入口](../development_recipe/README.md) · [75 轮截断的证据边界](../../../_work/integrated_research_strategy_20261213/EVIDENCE.md#d-cut)

### 旧 P0 与分支必要性

旧 P0 的结构相关观察与不同窗口及配方的多轮复核不能直接作为当前 B0 的增量，更不能单独证明双支必要性。匹配读出后的对照仍存在风险迁移，原因可能包括训练、选模或被试差异。原条件及历史关闭边界见[累计复评](p0-cumulative-review/research_brief.md)。

## 当前待区分的问题

**共同学习留下了哪些独有的正确判断？** [同头三臂](delayed_contrast_20261223/RESULT_ANALYSIS.md)提出的简单对照已在[两库四臂复核](access_four_20261223/TWO_DATASET_RESULTS.md)中完成。D 仅保留同一构造的可训练前端和时空直接头，从头训练。001 的深层增量对 A08 敏感，PN 主要追回 B0 已会的试次，双拳与双脚之间未见增量。保留完整合法输入，分开看两路是否各有独有信息、联合训练后是否仍能利用、最终决策能否在新人和不同动作上净纠错。若普通完整访问或简单读出已解释收益，不能仅靠早段权重集中或两支响应不同认定功能分工。只有出现超出这些解释、保住已有判别且能跨人重复的增量，才提高按位置敏感性分化的优先级。

**原生压缩和交互应保留到哪一步？** [跨半段预测](cross_half_spatial_20261216/RESULT_ANALYSIS.md)、[时间模式分配](time_mode_allocation_20261216/RESULT_ANALYSIS.md)与[滤组空间反差](filter_covariance_contrast_20261216/RESULT_ANALYSIS.md)检验了不同预测，却都沿用原生可训练参数、双支交互和读出。三项未见九折净收益，尚未比较让网络学习不同的压缩或交换方式能否保留跨人判别信息。[独立功率图](shell_path_contrast_20261214/RESULT_ANALYSIS.md)连拟合也落后，不能分开固定谱窗、容量、训练条件与路径的影响。再比较两类设计时，应指出简单变换不能利用的具体信息，及学习它需要的输入和公平训练机会。错配或逐导替代已能解释局部信号时，单凭可测差异不足以优先投入。

**粗支衰减记忆已按 NO_SIGNAL 收束。** [补跑后完整分析](coarse_decay_memory_20261212/RESULT_ANALYSIS.md)与[判决](dsainet-coarse-decay-memory-r1_decision.yaml)显示，P−B0 平均 −1.736 pp，两个 seed 分别 −0.193、−3.279 pp。A01、A07 回撤超过 5 pp。36 项拟合、36 项审计齐全。关闭当前两层粗支替换组合，不触发依赖整法阳性的平窗对照。无机制臂，不能据此排除一般长时记忆。

### 压缩前该保留什么

**在各核只有两个空间读数之前，需要读取其它核的部分重合方向吗？** [两库已选点](rotation_evidence_20261223/RESULT.md)的旋转朝向在给定功率及无方向量之后没有一致的判别增量，[相似内容协调](rotation_evidence_20261223/interaction_options/RESULT.md)不胜错配。转到第一次空间测量。[固定空间削弱](rotation_evidence_20261223/common_components/review/DISPOSITION.md)会让方向偏离的纯源只剩约四分之一，所以不预先决定共同成分的去留。[两份旧原生点的无标签输入](rotation_evidence_20261223/common_components/ANGULAR_RESULT.md)中，其余组方向在本组切空间的响应有原信号约三分之一，静态联合重构不足，普通幅度二阶矩仍能近似大部。[原生 001 开发](angular_read_20261223/RESULT_ANALYSIS.md)保留原测量并多学两行，读取对单一空间源为零的成分。两次左右手排序均改善，但手部试次组内净多对 40、跨组净少对 120，整体 −0.521 pp（+0.193 / −1.235），[关闭本实例](dsainet-angular-read-r1_decision.yaml)。在选点源侧，切除有损，匹配普通二阶矩几乎追平。今后要区分通路被使用、超出等量证据的独有价值和首位决策改善，不能把排序直接写成四类解码收益。

**固定格内的全部值是否应该保留到两支各自选完内容？** [软边界专项](variable_partition_20261223/RESULT.md)对两库原生已选权重只作源侧替换。响应定界对均匀软边和镜像在 001 低 .005/.019 pp，PN 高 .051/.045，对 PN 原生也只约 +.007。降低这项分段方案，仍不能排除较细的观测对后续取用有用。[本次跨轮复核](competing_interpretations_20261223/FIRST.md)覆盖五套空间核，原首选动作条件路径的跳转解释出现翻号，且有一阶局部替代。[独立复算和外审处置](competing_interpretations_20261223/review/DISPOSITION.md)改选[同一采样偏移的跨格轨迹](phase_tracks_20261223/research_brief.md)。[整法结果](phase_tracks_20261223/RESULT_ANALYSIS.md)在 001 为 −1.244 pp（−.675 / −1.813），只有 A02 两次正，组间少 154、组内多 25，左右手排序仍降，[登记关闭](dsainet-phase-tracks-r1_decision.yaml)。在 P 的选模人上提前均池损失 3.390 pp，共用注意矩阵而各读本相也低 1.032，说明各相取用已起作用。与四种逐格重排相比只高 .188 pp，排序差 +.010 pp 且种子异向，没有达到跨格连续性预期。两臂都学得起来，P 早期较快但选点源和开发均低。保留原生有符号均值和内容选择优先，降低无直接格均值的多次编码。重开须解释跨格对应何以超过同格无序的多次读取。

**沿用原生时间值，重新考虑何时决定空间测量。** [跨轮复核](ordered_or_static_20261222/research_brief.md)覆盖近期三项闭案中尚未复核的单删支持。38 个旧点源侧，扣除水平、趋势和共同轨迹后，真实[顺序余量](ordered_or_static_20261222/RESULT.md)比乱序可读，但向原生固定叠加仍 −.965 / −.566 pp（001 / PN）。把原生空间核和两条类时间方向都投掉后，[双轴余量](ordered_or_static_20261222/flexible_learning/axis/RESULT.md)虽然与整例余弦 .959 / .954，却只保留拟合类差范数 .518 / .356，源侧固定叠加仍负。两项不派发，不据此否决其他学习方式。原生两固定核先把导联压缩、后形成两种上下文，这一先后关系值得放开。[联合空间回读](joint_waveform_read_20261222/research_brief.md)保留原路与原 inter，在原生首 BN 后留存两种上下文可重新测量的值。其主要对手是相同路径、各支单独求解的动态读数。[九折闭案](joint_waveform_read_20261222/RESULT_ANALYSIS.md)与[判决](dsainet-joint-waveform-read-r1_decision.yaml)改变了这项取舍。保持输入和原路径也可能学出很强的替代依赖。已选源侧关门损 9.983 pp，联合解对同向量直接投影却只多 1/20736，对等幅独立解的净 32 条有 29 来自一人。末段拟合高 5.04 pp，开发效用 −4.697 pp，两枚皆退。关闭本实例和门量微调。与下述单删约束共同提示，后续须区分更强的读出、可迁移的判别增量和跨人适配，不能把干预敏感直接当作独有功能。

**降低过度确信不保证保住动作差异。** [逐一省略单导的支持响应](electrode_support_20261222/RESULT_ANALYSIS.md)保留短支全量，长支读相对全零点在所有单删中都成立的同向部分。001 普通九折两次 −.791/−2.141 pp，均差 −1.466，A01、A03 两次均退，均值 −10.590/−9.028，逐一去人仍负，[NO_SIGNAL](dsainet-electrode-support-r1_decision.yaml)。所选点源 ACC 接近，源 NLL 与审计 NLL 下降，高置信错误少 140 条，但 Brier 略高，六对 AUC 下降。左右手 AUC 两次均降，足舌均升，四类净正确 −215/−227/+112/+178。中、后期所有格拟合 ACC 都低于 B0。身份错配和逐行缩放在[技术阶段](electrode_support_20261222/SELECTED_CHECK.json)可辨，不能归因为真实电极分工。本实例及调弱省略停。下一结构应避免对局部强判别方向施加普遍抑制，保留两手与非手取舍的反证。

**不再优先只在格内改变取时。** 两库已选原生点的[前端源人对照](reopen_A_20261222/DIRECTION.md)未支持优先给同一滤组配独立时间核。不同组时间任取的[原型](subspace_timing_20261222/DIAGNOSTIC.md)在无训练状态难与二阶近似区分，技术止步。允许同刻相加和反射参照竞争的[长支选时](opponent_pool_20261222/RESULT_ANALYSIS.md)已登记 [NO_SIGNAL](dsainet-opponent-pool-r1_decision.yaml)，九折 +0.521 / −1.119 pp，均值 −0.299。A02、03、04、08 两次正，A01、07 两次负且平均退 6.684、8.681。两次六对排序都降，末段拟合优势没有稳定转到源人。与[行独立取时](filter_time_coupling_20261217/RESULT_ANALYSIS.md)对相遇关系的处理相反，但排序风险相同。优先保留原生有符号波形，再找能跨人保住类别差异的尺度关系。两臂结果未否定反射本身，不重试原取样规则。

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
