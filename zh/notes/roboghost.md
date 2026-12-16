[English](../../notes/roboghost.md) | **中文**
# From Language to Locomotion: Retargeting-free Humanoid Control via Motion Latent Guidance

Zhe Li, Cheng Chi, Yangyang Wei, Boan Zhu, Yibo Peng, Tao Huang, Pengwei Wang, Zhongyuan Wang, Shanghang Zhang, Chang Xu

[arXiv](https://arxiv.org/abs/2510.14952) · 2025-10-16

**阅读进度**　已核对 [arXiv v2 图 2](https://arxiv.org/pdf/2510.14952v2#page=4) 和[第 3.3 节](https://arxiv.org/pdf/2510.14952v2#page=5)。上方作者顺序按 arXiv 版本列出。

## 把同一张图读两遍

**先读部署过程。** 动作生成器把文字变成一个表示运动的向量。学生策略接收这个向量、本体感觉和近期观测，通过去噪得到控制动作，跳过解码完整人体动作序列的步骤。这样既省去在线转换，也能根据机器人当前状态作出响应。

**再读训练过程。** 图 2 中有重定向数据集。教师策略用 PPO 学习跟踪参考动作，还能读取仿真器额外提供的信息。多个专家各自给出动作，再由门控网络组合。学生在仿真中实际走到某些状态后，由教师在这些状态上给出目标动作。这样即使学生偏离了示范路径，也能获得相应的监督。

## 实验能说明什么

论文报告了部署延迟的降低，也在真机上演示了语言条件运动。学生推理时不需要显式关节参考，仍然可以从教师那里继承这些监督信息。比较不同方法的成本时，需要分开计算教师训练成本和在线计算开销。

**读后自测**　把图 2 每个输入标成“教师可见”“学生可见”或“两者都可见”。再对照 [Workhorse](workhorse.md)，看全身姿态怎样通过奖励与重置过程发挥作用。
