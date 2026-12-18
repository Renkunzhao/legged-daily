[English](../../notes/stablemimic.md) | **中文**
# 阅读笔记：StableMimic

- 论文：[StableMimic: Smooth Human-Like Recovery for Humanoid Motion Tracking - Learning Beyond the Tracking Distribution for Structured Post-Fall Behavior](https://arxiv.org/abs/2608.02385)
- 作者：Weihao Wu, Ming Huang, Ruofei Liu, Jinglei Nie, Shuxiang Guo, Chunying Li（南方科技大学）
- 状态：arXiv 预印本，2026-08-03。已核对 v1 第 III–IV 节及表 II–V。

## 跌倒时，舞蹈指令怎么办？

指令时钟持续推进。两个专家都能看到实时指令和四帧观测历史。门控只读取本体感觉与历史动作，连续融合两个专家输出的关节目标均值。即使身体位置很低，只要符合舞蹈指令，训练时仍给出跟踪标签。

[表 II 和式 (2)](https://arxiv.org/pdf/2608.02385#page=3) 解释了策略怎样在收不到显式起身指令的情况下学会起身。

1. 等概率采样跟踪与恢复两类重置。沿人类起身示范选取俯卧、仰卧及中间姿态，施加扰动。
2. 恢复期间，比较执行动作后的仿真状态与隐藏起身参考的下一帧。实时指令依然可见，但该阶段的指令跟踪奖励为零。Critic 可以读取当前参考，Actor 的起身参考输入始终置零。
3. 接近起身末态时，在 1.5 秒内逐步引入指令跟踪奖励。PPO 训练期间门控接受辅助监督。部署时把参考的水平位置重新对齐到机器人起身后的位置，保留指令的航向和相位。

## 怎样才算恢复成功？

[第 IV 节](https://arxiv.org/pdf/2608.02385#page=5)要求机器人起身并重新跟上指令，全程不重置策略或指令。每种方法在 MuJoCo 中接受相同的 100 次躯干水平推力扰动，四个方向各 25 次，推力为 525–575 N，每次持续 0.2 秒。每次试验时长 20 秒。运动与负载取跌倒后的前三秒统计，骨盆位移则计至恢复或试验结束。

- **跟踪。** 在重定向后的完整 LAFAN1 舞蹈子集上，双专家策略的平均刚体位置误差为 28.53 mm，加宽的单 MLP 为 32.66 mm。该指标排除了全局平移与航向漂移。
- **恢复。** [表 IV](https://arxiv.org/pdf/2608.02385#page=7) 中，StableMimic 与 KungFuAthlete 均为 100/100，单 MLP 为 98/100。七项运动与负载指标中，StableMimic 有六项最低，关节目标变化率最低的是 BFM-Zero。
- **真机。** [图 8](https://arxiv.org/pdf/2608.02385#page=8) 展示了分别训练的舞蹈策略与站立策略在 G1 上的表现。定性演示无法给出真机成功率，也不构成安全认证。

## 相关代码

[SuperReMimic](../repos.md#superremimic) 在门控输入中加入参考跟踪误差。社区实现包括[附带权重的 mjlab 复现](../repos.md#lessonllabstablemimic)、[使用 SuperMimic 世界模型的改编](../repos.md#toonasinensisstablemimic-supermimic)和 [Isaac Lab 复现](../repos.md#1231lisettestablemimic_replicate)。比较结果前先核对指令接口、施加推力的时刻和恢复跟踪的判据。
