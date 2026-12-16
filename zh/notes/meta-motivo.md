[English](../../notes/meta-motivo.md) | **中文**
# Zero-Shot Whole-Body Humanoid Control via Behavioral Foundation Models

Andrea Tirinzoni, Ahmed Touati, Jesse Farebrother, Mateusz Guzek, Anssi Kanervisto, Yingchen Xu, Alessandro Lazaric, Matteo Pirotta

[ICLR 2025](https://arxiv.org/abs/2504.11054) · 2025-04-15 · [代码](https://github.com/facebookresearch/metamotivo)

**阅读进度**　已核对[原文](https://arxiv.org/html/2504.11054v1)的方法、图 2 与评测设置。

## 示范到底教了什么

如果奖励只规定前进速度，迈多大的步、躯干如何摆、手臂怎么配合，都有许多得分相近的解。Meta Motivo 用未标注的动作片段让策略偏向人类常用的运动方式。要从这些可能的行为中选出一种，还得告诉控制器这次要做什么。

## 分三步读图 2

1. **前向与后向表示（FB）**。设想此刻选一个动作，之后一直按某种行为行动。前向映射 $F$ 帮助描述长期会去哪些状态，后向映射 $B$ 给候选状态编码。两者的内积近似表示这些状态相对于采样分布的折扣访问密度。越远的未来通常权重越小。数学来源见 [FB 原论文](https://arxiv.org/abs/2103.07945)。
2. **行为向量 $z$**。策略同时看当前观测和一个表示行为的向量。编码一个期望姿态、汇总一段滑动窗口内的姿态、按奖励给状态加权，都能用来告诉策略要做什么。
3. **条件策略正则化（CPR）**。先从示范提取行为向量。判别器同时看状态和对应的向量，比较示范与策略执行结果。这样策略需要做出符合当前指令的运动。若只看状态，要求跑步时自然地走路也可能得到不错的分数。

## 实验回答了什么

作者报告同一模型可以做奖励优化、到达目标姿态和动作跟踪，无须每换一项任务就重新训练。实验对象是使用 SMPL 骨架的仿真角色，AMASS 提供动作示范。这里验证了同一个角色跨任务复用的能力。换成关节构造不同的机器人后，仍需处理人体与机器人的姿态对应。

**读后自测**　动作很像人，有没有可能没听指令？有。这就是图 2 中条件变量的意义。接着读 [BFM-Zero](bfm-zero.md)，看作者把这一思路带到真机时改了什么。
