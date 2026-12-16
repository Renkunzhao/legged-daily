[English](../../notes/dynamimic.md) | **中文**
# 阅读笔记：DynaMimic

- 论文：[DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking](https://arxiv.org/abs/2611.32944v2)
- 作者：Chaoyue Xing、Linyi Huang、Yiting He、Yixuan Yin、Siqi Hou、Yi Zhang、Liyuan Pan、Miaomiao Liu、Daqi Liu
- 状态：arXiv 预印本，v2 发布于 2026-12-13
- 资料：[项目主页](https://xccyue.github.io/DynaMimic-site/) · [代码](../repos.md#dynamimic) · [A3 数据与许可](../datasets.md#dynamimic-a3) · [论文总表](../papers.md#dynamimic-a-physics-informed-world-model-for-humanoid-motion-tracking)
- 阅读进度：已对照 A3 代码版本 `635a385` 核对第 3–4 节及附录 A–C。

## 网络究竟学什么？

在论文的 A3 对照实验中，[SuperMimic](supermimic.md) 预测 35 个广义速度增量。**DynaMimic 预测力，再用刚体正向动力学算出运动。** 当机器人切换支撑时，网络能直接从仿真标签学习负载如何在各连杆之间转移。部署到 A3 真机时只运行跟踪策略。作者演示了倒地起身、侧手翻和撑箱腾越。

[图 2 和第 3 节](https://arxiv.org/pdf/2611.32944v2#page=4) 将训练分为三个阶段。

1. **采集数据。** MuJoCo Warp 在 2,048 个并行环境中记录状态、动作和接触标签。每个 20 ms 控制周期包含四个 5 ms 仿真子步。
2. **拟合世界模型。** 从回放缓冲区中的一个状态出发，按记录的动作连续预测七步。每一步都对预测状态、接触力和力矩施加监督。
3. **训练策略。** 冻结世界模型权重，让策略在模型内自主选择动作，连续推演 32 步（0.64 s）。回报梯度沿积分器和力预测网络传回动作，Critic 估计剩余回报。

## 接触力标签从哪里来？

[仿真记录器](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/tasks/phys_contacts.py) 分别采集 15 个候选连杆受到的地面合力与合力矩，覆盖手腕、膝盖和躯干等部位。每组标签包含三维力和三维力矩。比较预测值与标签之前，先把力矩的参考点从接触点 $c$ 移到连杆原点 $p_b$。未接触的连杆以零为目标。

$$
n_b^\star=n_c^\star+(c-p_b)\times F^\star,\qquad
\mathcal L_{\rm WM}=\mathcal L_{\rm state}+\mathcal L_{\rm wrench}+10^{-3}\mathcal L_{\rm res}.
$$

[损失函数](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/learners/phys_learner.py#L50-L74) 包含状态误差、接触力与力矩的直接监督，以及残差广义力正则项。力和力矩误差分别用 $mg$ 和 $0.1\,\mathrm{m}\cdot mg$ 归一化。35 维残差没有单独的真值标签，正则项把各分量除以 5 后取平方均值。

网络一次输出 $4\times15\times6+35=395$ 个数。四组接触力与力矩可以在同一控制周期内变化，残差保持不变。[式 (3)](https://arxiv.org/pdf/2611.32944v2#page=4) 保证竖直分力非负，水平合力大小不超过 $\mu F_z$。这里的竖直方向取世界坐标系的竖直轴，分析斜坡接触时要注意这一点。

## GPU 如何并行推进数千条轨迹？

浮动基座加上 29 个驱动关节，每个样本需要求解一个 $35\times35$ 的线性系统。[训练脚本](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/train.sh#L36-L40) 为世界模型和策略分别设置了 1,024 和 2,048 的批量大小。不同轨迹并行计算，同一轨迹的下一步仍依赖上一步的状态。

- [刚体动力学项](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/phys_backend/dynamics.py#L202-L330)。前向运动学按树的深度分层，同层连杆一起计算。对子树求和可以得到复合惯量、偏置力和接触力对应的广义力。[Triton 树形求和算子](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/phys_backend/tree_ops.py) 在前向时从子节点向父节点累加，反向时从父节点向子节点传递梯度。
- [积分器](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/phys_backend/model.py#L259-L316)。先把力矩换算到同一参考点，再分别对第 1–2 组和第 3–4 组接触力与力矩取平均。每组均值用于一次步长 $\Delta=10$ ms 的半隐式欧拉更新。按代码的写法，式 (5) 可写成下式。

$$
A=M+\Delta B,\qquad
b=\tau_{\rm act}+\tau_{\rm pass}+\sum_j J_j^\top\bar\lambda_j+\tau_{\rm res}-h,\qquad
Ax=b.
$$

质量矩阵 $M$ 描述基座与关节之间的耦合。$J_j^\top$ 把连杆 $j$ 上的平均接触力和力矩 $\bar\lambda_j$ 映射为广义力。偏置项 $h$ 包含重力和与速度相关的力，$B$ 包含被动阻尼以及未饱和驱动器的速度反馈项。先用求得的加速度 $x$ 更新速度 $v^+=v+\Delta x$，再用新速度 $v^+$ 更新位姿和关节角。

**两个子步共用一次矩阵分解。** [附录 B.2](https://arxiv.org/pdf/2611.32944v2#page=12) 说明，第二个子步用新状态重算驱动器力，但沿用周期起点的运动学量、$M$、$h$、雅可比矩阵和驱动器饱和掩码。因此两次求解可以共用 $A$ 的 Cholesky 因子。姿态快速变化或驱动器切换饱和状态时，值得检查这一近似的误差。

## 为什么调用 `A.detach()` 后仍有梯度？

[积分器](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/phys_backend/model.py#L296-L311) 用脱离计算图的矩阵副本做 Cholesky 分解，得到 $A=LL^\top$ 中的 $L$，同时把原始 $A$ 传给自定义求导算子。对 $Ax=b$ 求微分可得 $A\,dx=db-(dA)x$。给定上游梯度 $g=\nabla_x\mathcal L$，反向传播只需解一次伴随方程，再返回对称矩阵梯度。

$$
A^\top u=g,\qquad
\nabla_b\mathcal L=u,\qquad
\nabla_A\mathcal L=-\tfrac12(ux^\top+xu^\top).
$$

由于 $A$ 对称正定，伴随求解可以复用 $L$。算子返回的 $A$ 的梯度沿 $M(q)$ 传回机器人构型。推导可对照 [PyTorch 实现](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/phys_backend/spd_solve.py)。[CUDA FP32 专用实现](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/phys_backend/fixed_spd.py) 让每个 Triton 程序处理一个 35 维系统，将伴随求解和矩阵梯度计算合并。Cholesky 分解由 PyTorch 完成。

## 训练多花了多少时间，效果改善了多少？

[附录 C.3](https://arxiv.org/pdf/2611.32944v2#page=13) 估计，在单张 H800 上用 LAFAN1 训练 40,000 轮，**DynaMimic 约需 5 小时，SuperMimic 约需 4 小时**。折合每轮约 450 和 360 ms，总耗时增加约 25%。两者的世界模型参数量分别为 2.755M 和 8.745M。这是整个训练流程的耗时估计，无法据此分离求解器的开销，也无法比较达到相同精度所需的时间。

| 评测口径 | SuperMimic | DynaMimic |
| --- | ---: | ---: |
| [表 1](https://arxiv.org/pdf/2611.32944v2#page=7)，60 段完整 LAFAN1 动作的全局 MPJPE | 1,284.42 mm | 1,045.39 mm |
| 同一批动作，以骨盆为原点的 MPJPE | 41.52 mm | 39.62 mm |
| [表 S5](https://arxiv.org/pdf/2611.32944v2#page=14)，完整动作的全局 MPJPE，三个随机种子的均值 ± 样本标准差 | 1,263.62 ± 102.67 mm | 1,149.00 ± 49.34 mm |
| 表 S4，相同 A3 SONIC 动作序列下第 32 步的预测误差 | 70.70 mm | 33.57 mm |

- **指标与样本选择。** 摘要所说的 18.6% 降幅来自表 1。按三个种子的均值计算，降幅约为 9.1%。全局 MPJPE 对 14 个跟踪连杆统计位置误差，包含累积的路径漂移。减去骨盆位置后，两种方法的差距缩小。用于预测接触的 15 个候选连杆另有用途。
- **预测误差与跟踪误差。** 表 S4 在 SONIC 完成的 920 个窗口中固定动作序列，比较世界模型预测与仿真器输出。预测误差较小本身无法证明策略梯度准确。
- **[消融与地形实验](https://arxiv.org/pdf/2611.32944v2#page=8)。** 在 LAFAN1 短片段上，完整模型的 MPJPE 为 240.63 mm，移除接触监督后升至 248.64 mm，移除正向动力学后升至 277.50 mm。给两种方法相同的局部高度图，DynaMimic 在 A3 Parkour 和 GRAIL 上分别降低了 14.9% 和 10.8% 的 MPJPE。两项评测均使用训练时的参考动作库。
