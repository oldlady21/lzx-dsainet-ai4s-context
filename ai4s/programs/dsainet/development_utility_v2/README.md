# DSAINet 九折完整方法效用 v2

收尾按 [L2 训练健康分析](../../../prompts/LEVEL2_EXECUTION_v4.5.md#每轮收尾的训练健康分析)读判决中的 `round_result.development_review.training_health`。源侧验证按两人各 T/E 汇总，训练指标按更新前批次计算，梯度仅采样。异常按任务 ID、seed、零基审计人定位，选模人另查对应的 select_trace。分析缺项不改变冻结门。

新立 BNCI2014001 cue4 两臂完整方法比较使用本目录。九折 5/2/1/1、同期 B0/P、每折 100 轮与 B32 FP32、15–100 轮双源等权 raw NLL 最早最低 checkpoint、拟合封存后审计均沿用。每臂每人每 seed 各一项拟合及审计。只有完整方法效用得到检验，需要机制判断时采用适用的同期对照入口。

## 准备与回放

沿用 [上一版草案字段](../development_utility/README.md)，包括可选的经验证源侧配方绑定。准备器为新工作绑定当前活动链，并将 stage 固定为 `DSAINET_NINE_FOLD_UTILITY_V2`。正式排期、资源、冻结、组包与回收按现有授权和控制器执行。

```powershell
python -B ai4s/programs/dsainet/development_utility_v2/prepare_screen.py <draft.yaml> <new-contract.yaml>
python -B scripts/ai4s/transaction.py validate-new --contract <new-contract.yaml> --bundle-root .
```

- 拟合保存已有批序指纹、选点轨迹与最优权重。训练记录追加每轮更新前 CE、正确数、分母、学习率、有限性与约每 100 步采样的梯度 L2 范数。CE 和 ACC 取每批更新前的值，记录与双源验证分开。
- 拟合和审计分开计算选中与实际加载后完整张量状态的摘要，覆盖参数、BN 缓冲与状态张量名称、类型和形状。审计在评分前核对摘要，并记录各会话传入设备前的标准化数组、实际批边界及数值环境。任务发布和已验收回放都会核对批配置、两臂输入摘要和载入状态。模型文件哈希继续由原拟合屏障核对。
- 初始重合参数按名称、形状和类型统计，记录重合范围及两臂实际指纹。结构不同会产生合理差异，解释时以简报中声明的共享部分为准。模型或结构对照如需记录特定门值、分支差量或类别分差，应在匹配的候选入口按假设加入源侧记录。
- 计时覆盖输入、拟合、选模、保存及审计加载和评分的分段耗时，显存为 worker 的峰值分配。完整进程显存、设备并发和资源等待仍由原 Lab10 telemetry 及原调度记录解释。新增字段保存在既有记录 JSON。精简回收闭集、选点、门槛和审计数量照原合同绑定。
- 控制器从已验收的精简回收复算，先检查实际执行凭据，再沿同一组效用和个体风险门。初始化重合统计不作科学门。独立的跨 Run 预测检查照 L2 记录复核和复用覆盖。

`DSAINET_NINE_FOLD_UTILITY` 的合同继续调用原目录。既有三臂研究继续按冻结入口收尾。GPU 记录开销随下一次正式任务测量。离线回放从仓库根运行 `python -B ai4s/tests/check_dsainet_nine_fold_utility_v2.py`。
