[English](../../notes/dynamics-vs-kinematic-retargeting.md) | **中文**
# 阅读笔记：动力学感知与运动学动作重定向跨论文对比

- 范围：综合对比 20 篇 arXiv 论文与 1 个开源复现仓库（`blinkReactor`），梳理动力学感知（dynamics-aware）动作重定向在人形、四足与灵巧手跟踪中相对运动学重定向的实际增益与证据边界。
- 状态：2026-12-18 根据公开 arXiv PDF 与 `blinkReactor` README 整理。文中数值与引号内语句均取自原文献；跨论文归类、换算与方法学注意事项如属读者综合判断而非作者原话，均以 **[推断]** 明确标注。

## 约定

- **自身参考（own reference）**：指策略的跟踪误差对照各重定向方法自己生成的参考轨迹计算，而非对照原始人体动作或同一共享参考轨迹。
- 文献中常作为基线的**运动学重定向器**：GMR、PHC、OmniRetarget、PhySINK、SoMa-RT 及 Unitree 的 LAFAN1 重定向。

## 1. 文献总览（21 项来源）

| 来源 | 方法类型 | 机器人 / 仿真器 | 核心报告结果 | 主要阅读注意 |
| --- | --- | --- | --- | --- |
| [DDR](https://arxiv.org/abs/2605.23762) | 任务空间 CEM-MPC | H1-2、G1、R1 / MuJoCo（Hydrax）、Isaac Lab | 接触不匹配率相对 GR 由 17.9% 降至 8.1%（表 III）；ACCAD 骨盆 <10 cm 比例 55.8% vs. IDR-J 31.1%（表 II） | 主对比是两种动力学方法；G1 功夫动作上 GR 策略误差低于 DDR（63.7 vs. 75.4 mm，表 IV）；未报告成功率/跌倒率或力矩统计 |
| [DTMR](https://arxiv.org/abs/2609.38617) | 稠密 MPPI + 逐帧时间缩放 | G1、R1、H1-2、T1、Go1 / MuJoCo Warp | 四款人形相对 SoMa-RT 中位跟踪误差 −13.4%（表 III）；比 STMR 快约 19 倍 | 在训练片段上按自身参考评测；缺少不改时序的动力学消融 **[推断]**；RTX 4090 上耗时为动作时长的 80–100 倍 |
| [ReActor](https://arxiv.org/abs/2605.06593) | 双层 RL + 刚体目标偏移 | G1、Lima、ANYmal D / Isaac Sim | 自穿模与地面穿模均为 0.00；G1 下游 RL 成功率 97.45% vs. GMR 89.93%（表 4）；单 GPU 约 6.5 h | 重定向阶段允许根部残差外力；表 4 按自身参考评测且无贴近人体指标 |
| [SMR](https://arxiv.org/abs/2610.29169) | RL 物理专家 → 因果 Transformer | G1 / mjlab（评测） | 400 条动作闭环成功率 97.0% vs. GMR 90.0%（表 3）；E-MPJPE 0.080 vs. 0.115 m | 同在 GMR 目标下，物理阶段约贡献 1.5–3 个百分点 **[推断]**；400 条测试动作均在专家训练池内；蒸馏后自碰撞回升至 1.79% |
| [NMR](https://arxiv.org/abs/2603.22201) | 聚类 RL 专家 → CNN–Transformer | G1 / MuJoCo（碰撞）、BeyondMimic | 关节跳变 >0.5 rad 为 0 帧（GMR 56 帧）；自碰撞 0.87% vs. 1.91%（表 III）；短片段成功率更高（表 IV） | 未用 RL 物理数据时跳变已由 56 降至 2 **[推断]**；表 IV 缺 `NMR w/o RL` 消融；正文称测试集 82 条，表 IV 与附录合计 92 条 |
| [RoboForge](https://arxiv.org/abs/2603.17927) | 人体扩散修补 + 运动学修复 + 退火采样 PD | G1 / 物理仿真器（未具名） | 冻结 BeyondMimic 成功率 89.51% → 90.14% → 93.75%（运动学）→ 96.20%（+ 动力学）（表 3） | 运动学修复后动力学再增 2.45 个百分点；按自身参考评测；未报告相对原人体动作的偏离量与采样耗时 |
| [SPARK](https://arxiv.org/abs/2603.11480) | 骨架标定 + KTO/ID/KDTO | G1（IK 含另 4 款人形） / Isaac Lab | G1 上 IK 误差相对 GMR 从 9.37 降至 1.60 cm（表 I）；编辑跳跃与侧空翻收敛更快（图 7–8） | 动力学阶段仅展示 1 款机器人 2 条动作的学习曲线，无表格、随机种子或求解耗时；空翻基线为 KTO |
| [OmniTrack](https://arxiv.org/abs/2602.23832) | 特权 RL 轨迹 → 可部署跟踪器 | G1 / Isaac Lab、MuJoCo | 穿模 20.3%/67.7% → 0.0%（表 I）；40 条 LAFAN1 受推扰成功率 88.18% → 92.57%（对照原始参考，表 A.8）；真机连续 17 次侧空翻 | 第二阶段额外引入基于 rollout 数据的接触与平滑奖励 **[推断]**；未见 KIT 动作增幅很小（96.88% vs. 96.52–96.56%，表 II） |
| [TrackBack](https://arxiv.org/abs/2612.16392) | 经冻结跟踪器与世界模型反传 | G1 / MuJoCo（评测） | EMDB G-MPJPE 由 344.40（纯几何对照）降至 316.85 mm（−27.54 mm，表 1）；2.17 ms/片段 | 仅仿真评测；完成窗口数变化微弱（EMDB 492 → 500/541；LaFAN1 1,942 → 1,944/2,232）；20–30 s 长回放中收益衰减 |
| [STMR](https://arxiv.org/abs/2404.11557) | 约束空间优化 + 贝叶斯分段时序优化 | A1、Go1、Go2、AlienGo、B2 / MuJoCo、Isaac Gym | DTW 跟踪误差 48.7 mm vs. 无时序缩放 88.4 mm、仅空间阶段 154.2 mm（图 6）；使 B2 完成过顶后空翻 | 评测前先将原动作拉长 2 倍；足滑由运动学阶段消除（73.92 → 0.34 mm，表 IV）；最多 3 个时间段 |
| [HuMBLE](https://arxiv.org/abs/2610.10489) | 运动学重定向 + Froude 时间缩放 + RL 教师 | Atlas R1/D1、G1 / Isaac Lab、MuJoCo | 仅用运动学重定向与 `1/sqrt(scale)` 帧率缩放，在 3 款人形上部署可控速度行走策略 | 重定向未独立评测；未对时间缩放做消融实验 |
| [Dexify](https://arxiv.org/abs/2611.41056) | 可微世界模型策略 | XHAND、Sharpa Wave（灵巧手） / MuJoCo Warp | 15.3 GPU-h 达 69.4% 训练 / 51.0% 零样本转换率（SPIDER 111 GPU-h 为 49.4%，表 2） | 非腿足平台；主结果放宽手指力矩上限至 4 倍；真实力矩上限下零样本降至 31.0%（SPIDER 为 42.4%，表 17） |
| [blinkReactor](https://github.com/RoboticsResearchHubVN/blinkReactor) | ReActor + 可微世界模型 | G1 / mjlab、MuJoCo Warp | 单张 RTX 5090 约 8.5 h 处理 11,296 条 AMASS（42 h）；加入摩擦与自碰撞后自穿模 26.8% → 0.6% | 结果表无运动学基线；导出轨迹保留根部残差外力（去除会导致训练崩溃）；仅仿真 |
| [GMR](https://arxiv.org/abs/2510.02252) | 运动学（Mink IK） | G1 / Isaac Sim、MuJoCo | 21 条 LAFAN1 中 14 条在所有运动学方法下成功率均 >98%；Unitree ≥99.83%，GMR 在 19/21 上 ≥98.63%（表 I） | 仅比较运动学方法；单动作策略、单机器人、单数据集 |
| [PHUMA](https://arxiv.org/abs/2510.26236) | 物理筛选 + PhySINK（约束 IK） | G1、H1-2 / Isaac Sim（真机） | PHUMA Test 成功率：IK 52.8%、GMR 61.7%、SINK 76.2%、PhySINK 79.5%（表 3）；Humanoid-X 筛选 50.6% → 87.0%（表 2） | 体型自适应 IK 贡献了主要增幅（61.7% → 76.2%），物理项为 76.2% → 79.5% **[推断]**；仍存在残留物理伪影 |
| [OmniRetarget](https://arxiv.org/abs/2509.26633) | 运动学交互网格（Drake） | G1（含 H1、T1 重定向） / Drake + RL | 机器人-物体成功率 82.20% vs. GMR 50.83%；地形 94.73% vs. 78.94%；LAFAN1 上 Unitree 与 OmniRetarget 均 100%（表 II） | 纯运动学，动力学交由 RL 解决（蹬墙翻需将终止阈值放宽至 0.5 m） |
| [SuperMimic](https://arxiv.org/abs/2610.28480) | 可微世界模型跟踪器 | G1 / MuJoCo Warp | 在 G1 版 BONES-SEED 129,514 条训练动作上，单卡 3 h 仅 25 条失败、双卡 9.8 h 零失败（表 A.8） | 测的是训练集覆盖率且无域随机化/噪声、无末端终止判据；论文未说明该 G1 重定向如何生成 |
| [DynaRetarget](https://arxiv.org/abs/2602.06827) | 递增时域采样式 TO | G1 + 物体 / MuJoCo、mjlab | 285 条动作修正成功率 76.8% vs. SPIDER 37.9%（表 III）；8 条动作下游 RL 97.09% vs. OmniRetarget 79.41%（表 V） | 身体关键点误差基本不变（3.67 vs. 3.57 cm），增益主要在物体跟踪 **[推断]**；112 核 CPU 上每秒动作耗时约 20 s |
| [SPIDER](https://arxiv.org/abs/2511.09484) | 物理在环采样式优化 | 9 种本体（灵巧手 + 人形） / Isaac Gym、Genesis、MuJoCo Warp | 人形开环 AMASS 关节误差相对 GMR 由 6.2° 降至 0.75°（表 2）；使人形搬箱学会抓取（图 7） | 人形定量对比为开环回放误差（自身参考 **[推断]**）；真机演示仅限机械臂-灵巧手 |
| [KDMR](https://arxiv.org/abs/2603.09956) | 多接触全身轨迹优化（CasADi/Pinocchio） | G1 / MJLab（BeyondMimic） | 100 次 rollout 相对 GMR 全局身体误差降 38.1%（行走）与 46.8%（扭转）（表 I） | 仅两条测力台动作；按自身参考评测；800 帧耗时 88.6–282.4 s（GMR 7–10 s）；摘要提及 GRF 精度但结果未对比力 |
| [IKMR](https://arxiv.org/abs/2509.15443) | 图卷积双自编码器 + RL 微调 | G1 / 物理仿真器（未具名） | 吞吐约 5,000 fps（表 I）；物理微调将关节加速度 30.20 → 29.15 rad/s²、加加速度 456.60 → 435.37 rad/s³（表 II） | 平滑指标仅改善 −3.5% / −4.6% **[推断]**；提及的物理伪影未量化；无预训练 vs. 微调下游跟踪对比 |

## 2. 动力学感知重定向声称的十类收益

收益归类与最强证据选取为读者综合解读 **[推断]**；所有数字与图表索引均来自对应原文献。

| # | 声称收益 | 主张来源 | 查到的最强证据 | 主要限制与注意点 |
| --- | --- | --- | --- | --- |
| 1 | 消除运动学伪影（穿模、悬空、足滑、自碰撞、关节跳变） | ReActor、OmniTrack、SMR、NMR、DDR、STMR、RoboForge、KDMR、IKMR、blinkReactor | ReActor 表 4：自穿模 0.07 / 0.12 → 0.00，足滑 1.25 / 2.00 → 0.17 cm/s。OmniTrack 表 I：穿模 20.3% / 67.7% → 0.0%。SMR 表 2：物理专家自碰撞 3.53% → 0.01%。DDR 表 III：接触不匹配 17.9% → 8.1%。 | 源自刚体接触仿真本身，且只覆盖模型里建出来的约束（`blinkReactor` 加入自碰撞盒前自穿模高达 26.8%）。带约束的运动学方法也可达到相近效果（OmniRetarget 表 II；STMR 表 IV：73.92 → 0.34 mm）。蒸馏后伪影会回弹（SMR 学生 1.79%），足滑仍非零（ReActor；`blinkReactor` 6.5 cm/s）。 |
| 2 | 动力学可行性（力矩、接触力、动量、腾空时长） | SPARK、KDMR、STMR、DTMR、RoboForge、OmniTrack、DDR、HuMBLE | STMR：B2 后空翻时长由 1.48 s 调整为 2.18 s；单位质量峰值功率低 48.4% 的 AlienGo 仿真跳低 2.95%、真机跳低 3.77%。DTMR：跑步拉伸 1.13–1.42×，跳跃 0.96–1.03×。`blinkReactor`：残差外力占自重 0.42%，加入关节摩擦后最高跳从 40 cm 降至 25 cm。 | **[推断]** 几乎没有文献在结果表中给出关节力矩、接触力、功率或动量统计。可行性多默认由“它是仿真 rollout”推断，但部分方法依赖根部残差外力（ReActor、`blinkReactor`）、4 倍力矩上限（Dexify）或关闭域随机化（OmniTrack 第一阶段、ReActor）。 |
| 3 | 更高的下游跟踪成功率或更低跟踪误差 | 全部动力学感知来源 | OmniTrack 表 A.8（40 条片段，对照原始参考）：88.18% → 92.57%，51.02 → 44.64 mm。RoboForge 表 3：动力学阶段 93.75% → 96.20%。SMR 表 3：90.0% → 93.0% → 97.0%。ReActor 表 4：89.93% / 95.51% → 97.45%。DTMR 表 III：中位 −13.4%。 | 误差常按各方法自身参考测算（DTMR、ReActor、RoboForge、KDMR 明示；STMR、SPARK **[推断]** 亦然），常在训练集上测且缺多种子。孤立出动力学步骤时增量较有限：RoboForge +2.45 个百分点、SMR **[推断]** +1.5 至 3 个百分点、OmniTrack 未见动作 +0.3 个百分点（表 II）。 |
| 4 | 加速下游策略训练 | SPARK、NMR、RoboForge、KDMR、DynaRetarget、DTMR、OmniTrack | SPARK 图 8：侧空翻上 KTO 基线平台期约 500 轮。KDMR 图 5：3 次运行曲线。DTMR 第 VI-F 节：两段舞蹈最终回报 40.8 → 42.5 与 38.9 → 41.7。 | 多数仅给曲线、缺少数值与多种子。回报按各自参考计算（DDR 明确指出此类回报“跨方法不可比”）。SMR 自身训练曲线并未单边偏向某一方法。 |
| 5 | 真机可执行性 | DDR、DTMR、ReActor、SMR、RoboForge、SPARK、OmniTrack、STMR、KDMR、DynaRetarget、IKMR | STMR：三款四足真机关键点误差 28.0–42.2 mm。OmniTrack：G1 连续 17 次侧空翻。DDR：H1-2 行走接触不匹配仿真 3.7%、真机 9.4%。 | **[推断]** 尚无文献报告运动学参考与动力学参考之间的受控、量化真机对照。使用运动学参考的工作同样展示了高难度真机杂技（SuperMimic 空翻、OmniRetarget 蹬墙翻）。 |
| 6 | 最终执行动作更贴近人体 | DDR、TrackBack、SMR | TrackBack 表 1：345.12 → 316.85 mm（−27.54 mm，95% 区间 [−34.34, −20.23]），对照同架构纯几何基线。DDR 表 IV：H1-2 策略误差较 GR 降约四分之一。SMR 表 3：0.115 → 0.080 m。 | 执行前运动学参考反而更接近人体（DDR 表 I：52.0 vs. 76.9 mm）。执行后 G1 上结果分化（DDR 表 IV 功夫：63.7 vs. 75.4 mm），TrackBack 仅仿真，SMR 疑似按自身关键点目标评测 **[推断]**。 |
| 7 | 适配腾空与机身尺度/功率差异的时序缩放 | STMR、DTMR、HuMBLE、SPARK | STMR 图 6：48.7 mm vs. 无时序缩放的动力学优化 88.4 mm。DTMR 表 V：动态动作相对分段缩放的 STMR 降 55.1%。 | STMR 事先将测试片段时长拉长 2 倍；DTMR 未报告“只做动力学不改时序”的消融 **[推断]**；HuMBLE 未给定量数据。 |
| 8 | 仿真 rollout 提供额外监督（接触掩码、力矩参考） | OmniTrack、SPARK、DynaRetarget、SPIDER | SPARK 图 8：在 KDTO 基础上加入力矩跟踪奖励收敛最快。 | **[推断]** OmniTrack 与 DynaRetarget 未将这些附加项与参考轨迹本身分开消融。 |
| 9 | 对含噪输入（如单目视频）的鲁棒性 | DDR、NMR、OmniTrack、RoboForge、IKMR、TrackBack、STMR | RoboForge 表 4：损坏输入成功率由 62.46% 提至 94.32%。DDR 图 7：跟踪劣化参考会继承至少 0.6 倍的新增误差。 | 很大一部分增益来自学习先验、平滑或人体空间修补（NMR 第 IV-D 节、RoboForge 第一阶段）。采样式动力学阶段在未见视频上的开环完成率仅 4.6%–10.7%（PHUMA 表 11）。 |
| 10 | 可接受成本下的大规模处理 | ReActor、blinkReactor、Dexify、DTMR、DDR | ReActor：单 GPU 约 6.5 h 处理 AMASS。`blinkReactor`：单张 RTX 5090 约 8.5 h 处理 42 h AMASS。Dexify：15.3 GPU-h。TrackBack：推理 2.17 ms/片段。 | 逐片段优化仍偏慢：DDR 每秒动作 45 s–3 min，DTMR 80–100× 片段时长，KDMR 88.6–282.4 s（GMR 7–10 s）。覆盖率不完整：SMR 接收 89,686/145,933，DynaRetarget 修正 76.8%，Dexify 转换 69.4% / 51.0%。 |

## 3. 能够孤立出“动力学步骤”的实验设计 [推断]

在全部 21 项来源中，固定下游跟踪器或对照共享/人体参考评测的设计只有五处：**OmniTrack 表 A.8**、**RoboForge 表 3**、**SMR 表 3**、**DDR 表 IV** 与 **TrackBack 表 1**（其中 RoboForge 仍按修正后的自身参考算误差）。没有一篇文献对同一跳跃动作的运动学与动力学重定向直接对比腾空时长、离地速度或冲量；最接近的证据是 STMR 跨机型的跳跃高度/时长、DTMR 的时序缩放比、`blinkReactor` 加入摩擦后 40 → 25 cm 的跳高变化，以及 SPARK 的编辑跳跃曲线。

## 4. 证据薄弱或缺失的主张 [推断]

1. **只称“动力学可行”却无动力学物理量**：DDR、DTMR、RoboForge、OmniTrack、NMR、SMR、IKMR、DynaRetarget 均未制表报告力矩、接触力、功率或动量；SPARK 输出力矩但未制表统计。
2. **KDMR 的地面反作用力**：摘要列为评测维度，但结果章节未出现力对比。
3. **IKMR 的平滑性**：所谓“显著缓解”对应加速度 30.20 → 29.15 rad/s²（−3.5%）与加加速度 456.60 → 435.37 rad/s³（−4.6%，表 II），所列举的足滑、穿模与悬空均未测量。
4. **HuMBLE 的时间缩放**：声称不缩放会损害含腾空阶段动作的跟踪，但无消融实验。
5. **收敛加速**：NMR（图 4）、RoboForge（图 5）、SPARK（图 7–8）、DynaRetarget（图 7）、OmniTrack（图 4）多为单次运行或无种子的曲线；DTMR 仅测两段舞；SMR（图 7）里 SMR 回合最长而 NMR 平均回报最高。
6. **NMR 的物理归因**：关节跳变在引入物理数据前已由 56 降至 2（表 III）；表 IV 缺 `NMR w/o RL` 行；正文称测试集 82 条，表 IV 与附录合计 92 条。
7. **SPARK 的动力学阶段**：1 款机器人、2 条动作、仅学习曲线，且空翻基线为 KTO 而非普通 IK。
8. **真机优势**：KDMR、SMR、NMR、RoboForge 的真机对比均为定性描述，无试验次数统计。
9. **OmniTrack 表述与数据**：基线力矩饱和未测量；正文称物理参考成功率“稳定在约 92.6%”，而表 A.8 随片段数增加依次为 98.11%、94.09%、92.57%。
10. **ReActor 外力与保真度**：物理合理性借助根部残差外力获得（幅度仅见图 8）；表 4 未报告与人体动作的贴近度。
11. **TrackBack 机理**：称修正重塑了地面接触与全身动量，但未给出接触或动量测量。
12. **`blinkReactor` 开篇论断**：README 批评纯运动学重定向，但结果表只对比了物理感知变体。
13. **STMR 时序评测**：后空翻消融仅 1 例，基准动作事先被拉长 2 倍。
14. **RoboForge 表 1**：未点名所用跟踪器，GMR 基线（70.2%）与表 2–3（89.51%）不一致，且未定义“±”含义。

## 5. 表明运动学重定向在不少场景已够用的陈述与结果

条目筛选属读者综合 **[推断]**；引号内原话与数值均引自对应文献。

1. **SuperMimic**：在 G1 版 BONES-SEED 的 129,514 条训练动作上，单卡 3 h 仅 25 条失败、双卡 9.8 h 零失败；几何可行性过滤仅剔除 153 条（0.11%，表 A.7–A.8；注意为训练集评测，无域随机化/噪声且不因末端误差终止）。
2. **GMR**：21 条 LAFAN1 中有 14 条在全部运动学方法下成功率均 >98%，Unitree 重定向加域随机化后全部 ≥99.83%（表 I）。作者提出假设：通过足够的奖励工程与域随机化，重定向伪影大多可被缓解或消除。
3. **OmniRetarget**：明确分工“用 RL 弥合动力学差距”；LAFAN1 上 Unitree 与 OmniRetarget 两种运动学方案下游成功率均达 100%（表 II），作者称“违规很小，可由 RL 高效修正”。
4. **DDR**：指出“GR 因忽略动力学而误差最低”、“策略训练可补偿部分动力学不可行性”；在 G1 功夫动作上 GR 策略误差低于 DDR（63.7 vs. 75.4 mm，表 IV）。
5. **SPARK**：在跳跃中加入站立阶段时，“三种变体达到相近的最终跟踪误差”（图 7）。
6. **KDMR**：承认“运动动力学重定向未必对所有类型动作都必要”，且 GMR 与 KDMR 策略均可免微调迁移到真机。
7. **DTMR**：简单四分位（Q25）平均仅改善 −1.8%，且在 R1 和 H1-2 上运动学 SoMa-RT 略微领先（表 III）。
8. **OmniTrack**：未见 KIT 动作上成功率为 96.88% vs. 96.52–96.56%（表 II）。
9. **RoboForge**：运动学修复带来更大跃升（90.14% → 93.75%），动力学阶段再增至 96.20%（表 3）。
10. **SMR**：在 GMR 目标上叠加物理仅将成功率从 90.0%/91.5% 提至 93.0%（表 3），且跟踪 GMR 的专家接收数与语义目标专家基本持平（106,019 vs. 105,634，附录 A.4）。
11. **STMR**：足滑在运动学阶段即被消除（表 IV），并指出 AMP“可部分绕过对动力学可行参考动作的需求”。
12. **DynaRetarget**：指出 RL“已被证明是从运动学重定向轨迹生成动力学可行动作的稳健有效方法”；表 V 中身体关键点误差几乎无差（3.67 vs. 3.57 cm）。
13. **HuMBLE**：采用运动学重定向 + Froude 时间缩放 + RL 教师，在三款人形机器人上成功部署。
14. **TrackBack**：在 GMR 重定向的 LaFAN1 上，完成窗口数仅从 1,942 增至 1,944（共 2,232，表 3）。
15. **`blinkReactor`**：即使在完全物理可行的机器人到机器人数据上仍存在约 30 cm 根部漂移，“来自跟踪策略而非重定向本身”。
16. **PHUMA**：SPIDER 的采样式动力学阶段在未见视频上开环完成率仅 4.6%（从 GMR 出发）至 10.7%（从 PhySINK 出发，表 11），且仍依赖运动学初值。

## 6. 核实与边界说明

- 原文 PDF 未印出或未核实的信息包括：SMR、NMR、RoboForge、IKMR 物理阶段所用仿真器名称；DTMR 与 OmniRetarget 下游 RL 所用仿真器；SPARK 的轨迹优化求解器；ReActor 图 8 中的具体力数值；RoboForge 中“±”的定义；DDR 表 IV 与 DTMR 表 III–IV 的随机种子数；以及 SuperMimic 所用 G1 版 BONES-SEED 重定向的具体生成方式。
- STMR、HuMBLE、PHUMA、OmniRetarget、SPIDER 及 Dexify 附录仅按重定向相关章节与主表精读，未核查项目主页视频。
- `blinkReactor` 数据取自 2026-12-18 读取的 `main` 分支 README（未记录具体 commit）。

## 相关笔记

- [SuperMimic 阅读笔记](supermimic.md)
- [DynaMimic 阅读笔记](dynamimic.md)
- [人形动作重定向待读清单](README.md#人形动作重定向待读清单)
