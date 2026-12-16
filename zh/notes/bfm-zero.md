[English](../../notes/bfm-zero.md) | **中文**
# BFM-Zero: A Promptable Behavioral Foundation Model for Humanoid Control Using Unsupervised Reinforcement Learning

Yitang Li, Zhengyi Luo, Tonghe Zhang, Cunxi Dai, Anssi Kanervisto, Andrea Tirinzoni, Haoyang Weng, Kris Kitani, Mateusz Guzek, Ahmed Touati, Alessandro Lazaric, Matteo Pirotta, Guanya Shi

[ICLR 2026](https://arxiv.org/abs/2511.04131) · 2025-11-06 · [项目](https://lecar-lab.github.io/BFM-Zero/) · [代码](https://github.com/LeCAR-Lab/BFM-Zero)

**阅读进度**　已核对 [v2 第 2–3 节与图 3](https://arxiv.org/html/2511.04131v2)。前向与后向表示（FB）的直觉可先看 [Meta Motivo](meta-motivo.md)。

## 一套策略，三种提示方式

以举手为例。目标姿态只描述最后手在哪里。动作提示还要描述举起的过程。奖励函数则可以给所有举得高的姿态打高分。策略接收传感器历史和向量 $z$。三种方式的主要区别在于怎样得到 $z$。

| 输入 | 第 2 节的简化推断式 | 读公式时注意什么 |
| --- | --- | --- |
| 目标状态 | $z_g=B(s_g)$ | 目标必须能用后向映射接受的状态特征表示。 |
| 动作片段 | $z_t=\sum_{k=0}^{H} B(s_{t+k})$ | 窗口不断向前滑动。单个窗口内只做求和会丢失顺序。 |
| 奖励函数 | $z_r=\mathbb{E}_{s\sim\rho}[r(s)B(s)]$ | 论文用经验库里的采样状态估算，状态覆盖范围会影响结果。 |

这里略去了额外的观测输入。$B$ 把状态转换为向量，$H$ 是向前看的步数，$\rho$ 是采样分布。动作提示要用未来参考状态，做实时控制时需要考虑由此带来的延迟。

## 策略靠什么学习

策略目标包含三类信号。FB 价值项衡量当前动作对完成提示任务有多大帮助。第二个价值网络估计风格回报，信号来自知道行为条件的判别器。第三个价值网络处理机器人不希望出现的行为所对应的惩罚。训练时价值网络能用额外的仿真状态，部署时执行策略依靠传感器历史与提示向量。

## 怎样看实验结果

- 第 3 节用的是已经重定向到宇树 G1 的 40 条 LAFAN1 动作。仿真频率 200 Hz，策略频率 50 Hz。作者也在 G1 真机上演示了控制能力。
- 图 3 中跟踪误差在整段动作上取平均，目标到达误差在整个回合上取平均。若直到最后才举对手，即使末帧准确，平均误差仍可能很大。
- 额外适应阶段会反复调用仿真器搜索提示向量，例如用交叉熵方法优化单个姿态。即使网络权重未变，推理开销也增加了。应把这类结果和直接零样本推断分开读。

**读后自测**　“零样本”针对指定新任务的方式，不能据此推断训练使用了原始人体骨架。可以对照 [SuperMimic](supermimic.md) 的短时想象展开，区分逐步预测和 FB 描述的长期状态访问规律。
