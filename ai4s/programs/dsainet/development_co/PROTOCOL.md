# DSAINet BNCI2014001 固定会话开发比较 v1

当新候选主张同一被试跨日稳定性时，本协议可作为主要开发比较。使用已经暴露的 BNCI2014001 cue 后 0–4 秒、22 导、250 Hz、四类资产。每位被试的 T 会话按 seed 分层拆为拟合与验证，固定 E 会话只做开发审计。输入、任务、配对和统计单位在结果可见前确定。该证据支持固定会话跨日开发判断，跨被试迁移另按九折和相应证据评估。

同 seed 和被试的各臂共用训练、验证、审计行指纹。标准化只在拟合行上计算。先训练各臂、全局封存所有验证最佳权重，再将 E 交给独立审计任务。选点按验证准确数最大、平均 raw NLL 最小、轮次最早依次处理，不接受 `test_best`。输出绑定拟合/选模轨迹、权重、审计试次身份与标签、逐试次 logits。精简回传保留复算所需产物；checkpoint 由原 Run 保管。

开发比较使用 B0 和 P，决定去留需要直接机制参照时增加 C_H。每轮明确指定 1–5 个 seed，与既有累计授权共同生效。同一被试的 seed 属于重复测量。建议默认原生 B0 采用现有 [模型配置](../../../../experiments/configs/dsainet/dsainet_bnci2014001_loso_local.yaml) 的 `model` 节，配方为 FP32、Adam、100 轮、batch 32、lr 0.001、weight decay 0.0001、无类别拼接增强与预热。此为 cue4 开发 profile，正式 UEP 对比按各自冻结的训练和评价约定。P 和适用控制可有依据地采用不同 epoch、batch、学习率、weight decay、预热；在合法验证数据内给出公平训练机会、投入说明与上限。配置在本次完整审计前冻结。配方不同的结果支持完整方法比较，进一步归因须有区分配方与结构的比较。

## 准备、执行与分析

冻结时间上限时按共享预算规则计入恢复余量。CO 预检报告实测拟合和审计估算，加上合同列出的收尾时间，供核对实际能否在时限内完成。同类余量已经计入时只补差额。[共享预算规则](../../../prompts/TRANSACTION_RUNTIME.md)

1. 从最终实验 brief 提取一个新的 CO JSON 规格。[`prepare.py`](prepare.py) 的 `build` 明确接收的键。核心内容为 research/round/campaign/Run/Bundle/Transaction 身份、research identity、原始依据的授权转换、两或三臂 model/training profiles、数据资产路径和四文件哈希、seeds、效果与逐人风险门、容量估计与预算，以及训练机会的依据。`model` 形式见上面的原生配置和共享 runner 的 `DSAINetAI4S` 入口。候选和控制的 Model Class、配置、额外源依赖都要与 brief 一致。配方和效果边界采用该轮事前数值。
2. 提供相同 cue4 数据资产的 `metadata.csv`，由准备器和科学 worker 使用同一个拆分入口和元数据计算指纹。在仓库根目录运行 `python -B ai4s/programs/dsainet/development_co/prepare.py SPEC.json metadata.csv PREVIEW.yaml`，再以共享 `transaction.py validate-new` 核对。准备器只写草案。后续由研究会话依共享规则绑定实际研究简报和授权，冻结合同，在标准 staging 路径使用共享 `prepare_transaction_bundle.py` 组包。
3. 使用原工作流校验实际 Bundle argv、授权和资源策略。生产 GPU smoke 逐臂执行真实拟合批次及训练会话内验证，核对有限梯度、实际 shape、完整进程显存与所有拟合、审计和收尾的估算成本；实际门成功后由 Transaction 执行精确任务闭集。审计保留完整进程遥测，并通过共享审计回执提前释放。部署和恢复由具体活动链、同 Run 证据和授权约束。
4. 完整回收走共享 analysis_v1 验证。对于已验证的 intake，使用 `python -B ai4s/programs/dsainet/development_co/analyze.py CONTRACT INTAKE_DIR RUN_ID REPORT.json` 查看分析；正式 apply 仅接收 round/Run/Transaction/stage/metric 身份并独立复算。主体、seed、边际、方向和个体风险都由合同绑定的证据和阈值判定。通过表示保留开发信号、值得复核，附带的机制比较只按其预先指定范围解释。

可复用的历史 B0 依协议验证。现行九折 B0 的拟合对象和选择器均不同，本 CO 路线使用同期固定会话 B0。生产 CO 候选由研究会话选定；离线工程夹具及本协议发布都不生成研究候选或新 Run。
