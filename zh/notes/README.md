[English](../../notes/README.md) | **中文**
# 阅读笔记

精选论文的详细阅读笔记：内容概括、关键概念、论文报告的结果，以及阅读时要注意的地方。每篇论文在 [papers.md](../papers.md) 里另有一条简短条目，这里放更长的讨论。

> 笔记记录论文本身的说法和我们的解读。除非特别说明，文中数字都是作者自己报告的结果。

## 人形全身跟踪与可微学习

| 笔记 | 论文 | 进度 |
| --- | --- | --- |
| [deepmimic.md](deepmimic.md) | DeepMimic: Example-Guided Deep Reinforcement Learning of Physics-Based Character Skills（SIGGRAPH 2018） | 已读第 3–11 节，奖励函数已与官方代码对照 |
| [imitating-animals.md](imitating-animals.md) | Learning Agile Robotic Locomotion Skills by Imitating Animals（RSS 2020） | 已读第 IV–VIII 节及附录表格 |
| [supermimic.md](supermimic.md) | SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model（CoRL 2026） | 正文已读完 |
| [stablemimic.md](stablemimic.md) | StableMimic: Smooth Human-Like Recovery for Humanoid Motion Tracking（arXiv 2026） | 已核对门控输入、恢复奖励与评测口径 |
| [dynamimic.md](dynamimic.md) | DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking（arXiv 2026） | 已核对接触监督、GPU 并行求导与训练耗时 |
| [morphmimic.md](morphmimic.md) | MorphMimic: Morphology-Conditioned World Model and Policy Sharing Across Humanoids（技术报告草稿） | 已读至第 III 节，已核对数据与真机实验 |
| [canonmimic.md](canonmimic.md) | CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids（arXiv 2026） | 已核对方法、数据与消融实验 |
| [nablamimic.md](nablamimic.md) | ∇Mimic: Ultra-Efficient Humanoid Control with Differentiable Simulation（arXiv 2026） | 仿真器和主要结果已读 |

## 从人体示范到机器人控制

前两篇先看数据怎么流动，后两篇再读数学原理。每篇笔记末尾都留了一道自测题。

| 顺序 | 笔记 | 重点位置 | 带着什么问题读 |
| --- | --- | --- | --- |
| 1 | [Workhorse](workhorse.md) | 第 IV-C.1 节 | 指令只有五个位姿，为什么风格奖励却涉及 14 个刚体？ |
| 2 | [RoboGhost](roboghost.md) | 图 2 与第 3.3 节 | 哪些参考动作只有教师能看见，部署后的学生接收不到？ |
| 3 | [Meta Motivo](meta-motivo.md) | 图 2 | 判别器怎么区分“动作自然”和“动作自然且符合当前指令”？ |
| 4 | [BFM-Zero](bfm-zero.md) | 第 2–3 节与图 3 | 同一策略怎样接收姿态、动作或奖励？G1 的状态示范从哪里来？ |

需要补基础时，先读 [AMP](https://arxiv.org/abs/2104.02180) 的风格奖励，再看 [ASE](https://arxiv.org/abs/2205.01906) 怎样选择技能，最后读 [FB 原论文](https://arxiv.org/abs/2103.07945) 的折扣状态访问分布。横向对照可看 [CanonMimic](canonmimic.md) 的在线 IK、[SuperMimic](supermimic.md) 的动力学预测与 [TrackBack](https://arxiv.org/abs/2612.16392) 的参考修正。

**撤回提示**　[Beyond Retargeting](https://arxiv.org/abs/2610.07891) 已于 2026-11-09 由作者撤回，原因涉及尚待完成的数据使用许可与内部开源合规审查。总表仅保留历史记录。

## 跨论文专题笔记

| 笔记 | 范围 | 进度 |
| --- | --- | --- |
| [dynamics-vs-kinematic-retargeting.md](dynamics-vs-kinematic-retargeting.md) | 动力学感知与运动学动作重定向对比（20 篇 arXiv 论文 + `blinkReactor`） | 已整理对照证据、薄弱主张与可孤立实验 |

## 人形动作重定向待读清单

可先回顾 [SuperMimic 笔记](supermimic.md)与[动力学与运动学重定向对比笔记](dynamics-vs-kinematic-retargeting.md)。前四篇为必读论文，后两篇用于对照轨迹优化方法。

1. [TrackBack](https://arxiv.org/abs/2612.16392) — 读式 (4)–(5) 和表 S5。哪些监督目标保持不变？执行误差下降是否带来更高的完成率？
2. [Trust What Repeats](https://arxiv.org/abs/2611.27648) — 按梯度大小对照世界模型预测的回报变化与仿真器实测值。
3. [NMR](https://arxiv.org/abs/2603.22201) — 分开核算聚类专家的训练成本和学生网络的推理成本。
4. [SMR](https://arxiv.org/abs/2610.29169) — 从人体关键点追到实际执行的训练样本，核对因果模型能看到哪些帧。
5. [SPARK](https://arxiv.org/abs/2603.11480) — 对照三阶段优化，查明动力学和关节力矩在哪一步引入。
6. [DynaRetarget](https://arxiv.org/abs/2602.06827) — 看采样优化如何在长时交互中推进求解时域。

整轨迹运动学基线见 [Roto](../repos.md#roto)，作者、项目与代码链接见[论文总表](../papers.md#trackback-improving-humanoid-motion-executability-via-closed-loop-execution-feedback)。

## 约定

- 每篇论文一个文件，用简短的小写名命名（`notes/<slug>.md`），中文镜像放在 `zh/notes/<slug>.md`。
- 开头写论文信息（标题、作者、链接、会议或状态、项目主页、阅读进度），然后依次是概括、关键概念、结果、注意事项和相关笔记。
- 区分已核实的事实和个人解读，未核实的地方明确标出。
