# DSAINet 九折准确率开发协议修订（2026-12-08）

本修订适用于新冻结的 DSAINet BNCI2014001 cue4 同类九折准确率开发比较。沿用[原多人协议](../development_protocol_20261130/PROTOCOL.md)的数据、被试角色、训练与比较定义，checkpoint 候选窗口按下述修订执行。原协议及其判决继续按原合同追溯。

各臂、各折训满 100 epoch，保留第 1–100 轮每名源选模人的 T/E raw NLL 和准确率轨迹。只允许第 **15–100** 轮的 checkpoint 参与选择，仍取两名源选模人等权 T/E raw NLL 最低者，精确并列取最早。拟合、标准化和选模不读取开发审计人；全量拟合封存后才启用审计。seed 计划、科学主指标、对照和风险门由当轮 brief 及合同事前绑定。原方案相同的研究设计复核保留原门。

依据是[源侧轨迹核查](../../../../_work/research_knowledge_20261208/SELECTION_CHECK.md)。不同源人交换选择和评价角色时，原生 B0 去重后的九折结果在 5 个 seed 上均平均改善，同时部分臂间差变号。这支持缩短候选窗口进行前瞻复核；公开结论仍以新轮审计证据为依据。九人开发池已暴露，换 seed 或选点规则不产生独立被试证据。

新合同须绑定 `source_screen.checkpoint_selection`（`method=equal_person_t_e_raw_nll`、`eligible_epoch_min=15`、`eligible_epoch_max=100`、`tie_break=earliest`）及本协议的路径和 SHA-256。预检、正式拟合、封存屏障、回收分析、控制器判决使用同一绑定。拟合回执及完整选模轨迹携带该字段；封存及本地分析核对字段和实际最小值。可复用实现见 [checkpoint_selection.py](checkpoint_selection.py)，实际完整接线见[跨头共识复核](../inter_head_consensus_recheck_20261208/README.md)。
