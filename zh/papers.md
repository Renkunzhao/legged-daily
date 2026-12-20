[English](../papers.md) | **中文**
# 论文

> 腿足机器人长期 curated 论文列表。

---

<details>
<summary><strong>基础资料</strong></summary>

### Learning One Representation to Optimize All Rewards
- Link: https://arxiv.org/abs/2103.07945
- Source: arXiv
- Date: 2021-03-14
- Authors: Ahmed Touati, Yann Ollivier
- Topics: 无监督强化学习 / 前向与后向表示 / 零样本控制
- Summary: 将未来状态的折扣访问分布分解成两个学习得到的映射。训练结束后，可以用后向映射将新奖励转换为策略的任务向量。
- Notes: 最优性结论依赖精确表示。[Meta Motivo 笔记](notes/meta-motivo.md)介绍如何在此基础上引入动作先验。

### Rigid Body Dynamics Algorithms
- Link: resources/books/Rigid%20Body%20Dynamics%20Algorithms.pdf
- Source: book
- Topics: dynamics / rigid body dynamics / fundamentals
- Summary: 刚体动力学算法的基础资料。

### 仿人机器人
- Link: resources/books/仿人机器人.pdf
- Source: book
- Topics: humanoid / fundamentals
- Summary: 仿人机器人方向的中文书籍资源。

### Robot Dynamics Lecture Notes - ETH
- Link: https://ethz.ch/content/dam/ethz/special-interest/mavt/robotics-n-intelligent-systems/rsl-dam/documents/RobotDynamics2017/RD_HS2017script.pdf
- Source: lecture notes
- Topics: robot dynamics / fundamentals
- Summary: ETH 机器人动力学课程讲义。

</details>

<details>
<summary><strong>基于学习的仿真</strong></summary>

### A review of learning-based dynamics models for robotic manipulation
- Link: https://www.science.org/doi/epdf/10.1126/scirobotics.adt1497
- Source: Science Robotics
- Topics: learning-based simulation / dynamics models / manipulation
- Summary: 面向机器人操作的 learning-based dynamics models 综述。

### Robotic World Model: A Neural Network Simulator for Robust Policy Optimization in Robotics
- Link: https://sites.google.com/view/roboticworldmodel
- Source: project page
- Topics: world model / simulation / policy optimization
- Summary: 用于机器人鲁棒策略优化的神经网络仿真器。
- Notes: Code: https://github.com/leggedrobotics/robotic_world_model.git。

### Uncertainty-Aware Robotic World Model Makes Offline Model-Based Reinforcement Learning Work on Real Robots
- Link: https://sites.google.com/view/uncertainty-aware-rwm
- Source: project page
- Topics: world model / offline RL / model-based reinforcement learning
- Summary: 面向真实机器人 offline model-based RL 的 uncertainty-aware robotic world model。

### Neural Robot Dynamics
- Link: https://neural-robot-dynamics.github.io/
- Source: project page
- Topics: robot dynamics / learned dynamics
- Summary: 聚焦 neural robot dynamics 的项目。

### Batched Differentiable Rigid Body Dynamics in PyTorch for GPU-Accelerated Robot Learning
- Link: https://arxiv.org/abs/2605.31481
- Source: arXiv
- Date: 2026-05-29
- Authors: Yue Wang, Yanran Xu, Wenbo Wu, Chuanhang Qiu, Zhaoxing Li
- Topics: 机器人动力学 / 可微仿真 / PyTorch / GPU 加速 / 强化学习 / 四足机器人
- Summary: 提出 BARD，一个 PyTorch 原生的批量可微刚体动力学库，支持 GPU 与 autograd；论文报告其数值上匹配 Pinocchio，并在 FK/Jacobian 吞吐上有大幅提升，还集成到 Isaac Lab AMP 的 11 自由度带脊柱四足训练流水线中。
- Notes: 仓库：https://github.com/YueWang996/bard-pytorch-dynamics。


### UniLab: A Heterogeneous Architecture for Robot RL Beyond GPU-Dominant Paradigms
- Link: https://arxiv.org/abs/2605.30313
- Source: arXiv / project page / GitHub
- Date: 2026-05-28; v3 on 2026-06-02
- Authors: Yufei Jia, Zhanxiang Cao, Mingrui Yu, Heng Zhang, Shenyu Chen, Dixuan Jiang, Meng Li, Xiaofan Li, Yiyang Liu, Junzhe Wu, Zheng Li, XiLin Fang, Ting-Yu Tsui, Shengcheng Fu, Haoyang Li, Anqi Wang, Zifan Wang, Dongjie Zhu, Chenyu Cao, Zhenbiao Huang, Ziang Zheng, Jie Lu, Xin Ma, Zhengyang Wei, Xiang Zhao, Tianyue Zhan, Ye He, Yuxiang Chen, Yizhou Jiang, Yue Li, Haizhou Ge, Yuhang Dong, Fan Jia, Ziheng Zhang, Meng Zhang, Xiwa Deng, Zhixing Chen, Hanyang Shao, Chenxin Dong, Yixuan Li, Yizhi Chen, Bokui Chen, Kaifeng Zhang, Hanqing Cui, Yusen Qin, Ruqi Huang, Lei Han, Tiancai Wang, Xiang Li, Yue Gao, Guyue Zhou
- Topics: robot RL / simulation infrastructure / heterogeneous CPU-GPU training / MuJoCoUni / MotrixSim / cross-platform training / quadruped / humanoid / wheeled-legged / loco-manipulation
- Summary: 提出 UniLab，一个面向机器人 RL 的异构 CPU-simulation / GPU-learning 架构；它通过共享内存缓冲与同步机制，将 CPU 并行物理 rollout 与 GPU 策略更新解耦，并使用 MuJoCoUni 和 MotrixSim 后端；论文报告在代表性机器人控制任务上取得 3-10× 端到端训练效率提升，同时支持 CUDA、Apple Silicon、AMD ROCm 和 Intel XPU。
- Notes: 项目页：https://unilabsim.github.io/。官方代码：https://github.com/unilabsim/UniLab。对腿足机器人相关，因为已发布任务覆盖 Go1/Go2 四足、Unitree G1 walking / motion tracking / whole-body skills、Go2W 轮足运动，以及 Go2+arm 移动操作。
</details>

<details>
<summary><strong>物理角色动画</strong></summary>

### DeepMimic: Example-Guided Deep Reinforcement Learning of Physics-Based Character Skills
- Link: https://arxiv.org/abs/1804.02717
- Source: ACM TOG
- Date: 2018-04-08
- Authors: Xue Bin Peng, Pieter Abbeel, Sergey Levine, Michiel van de Panne
- Code: https://github.com/xbpeng/DeepMimic
- Project: https://xbpeng.github.io/projects/DeepMimic/index.html
- Topics: 角色动画 / 动作模仿 / 强化学习
- Summary: 以相位为条件的 PPO 策略输出 PD 目标，奖励衡量其与动捕片段在关节旋转、速度、末端和质心上的接近程度。参考状态初始化和提前终止使空翻、旋踢等动作得以学会，还可以叠加任务奖励。
- Notes: SIGGRAPH 2018。开源代码中各奖励项的权重与论文不同。Atlas 重定向先把串联关节合并为球关节，再直接复制局部关节旋转。[阅读笔记](notes/deepmimic.md)。

### AMP: Adversarial Motion Priors for Stylized Physics-Based Character Control
- Link: https://arxiv.org/abs/2104.02180
- Source: arXiv
- Date: 2021-04-05
- Authors: Xue Bin Peng, Ze Ma, Pieter Abbeel, Sergey Levine, Angjoo Kanazawa
- Topics: 角色动画 / 对抗模仿 / 动作先验
- Summary: AMP 让判别器区分动捕片段和仿真角色的相邻状态变化，将判别器提供的风格奖励与任务奖励结合。
- Notes: 角色在完成任务时可以选择动作。仅凭风格得分无法确定角色复现了哪条示范或哪一帧。

### ASE: Large-Scale Reusable Adversarial Skill Embeddings for Physically Simulated Characters
- Link: https://arxiv.org/abs/2205.01906
- Source: arXiv
- Date: 2022-05-04
- Authors: Xue Bin Peng, Yunrong Guo, Lina Halper, Sergey Levine, Sanja Fidler
- Code: https://github.com/nv-tlabs/ASE
- Topics: 角色动画 / 对抗模仿 / 技能嵌入
- Summary: ASE 结合对抗模仿与无监督强化学习，在未按技能分段的动作库上预训练控制器。下游策略通过选择隐向量来调用技能。
- Notes: 对照 AMP 的风格奖励，关注 ASE 的高层策略如何主动选择行为。

### Zero-Shot Whole-Body Humanoid Control via Behavioral Foundation Models
- Link: https://arxiv.org/abs/2504.11054
- Source: ICLR 2025
- Date: 2025-04-15
- Authors: Andrea Tirinzoni, Ahmed Touati, Jesse Farebrother, Mateusz Guzek, Anssi Kanervisto, Yingchen Xu, Alessandro Lazaric, Matteo Pirotta
- Code: https://github.com/facebookresearch/metamotivo
- Topics: 行为基础模型 / FB-CPR / 动作先验
- Summary: Meta Motivo 把前向与后向表示同以行为向量为条件的模仿学习结合起来。仿真中的 SMPL 人形角色可接收动作、目标和奖励三类提示。
- Notes: AMASS 提供动作先验，实验对象为虚拟角色。[阅读笔记](notes/meta-motivo.md)

### Neural probabilistic motor primitives for humanoid control
- 链接： https://arxiv.org/abs/1811.11711
- 来源： ICLR 2019
- 日期： 2018-11-28
- 作者： Josh Merel, Leonard Hasenclever, Alexandre Galashov, Arun Ahuja, Vu Pham, Greg Wayne, Yee Whye Teh, Nicolas Heess
- 主题： 物理人形控制 / 运动基元 / 技能潜空间 / 策略蒸馏
- 摘要： 把上千个专家策略离线压缩进一个带潜变量瓶颈的逆模型，得到运动基元空间，可一次性模仿未见过的全身轨迹，并复用于下游任务。
- 备注： DeepMind，常称 NPMP。提出线性反馈策略克隆，用于经验高效的离线蒸馏。是“把大量跟踪器蒸馏成一个潜变量控制器”这一思路的早期代表。

### Residual Force Control for Agile Human Behavior Imitation and Extended Motion Synthesis
- 链接： https://arxiv.org/abs/2006.07364
- 来源： NeurIPS 2020
- 日期： 2020-06-12
- 作者： Ye Yuan, Kris Kitani
- 主题： 物理角色动画 / 动作模仿 / 残余力 / 动力学失配
- 摘要： 在人形策略的动作空间中加入外部残余力，补偿仿真人形与真实人体动作之间的动力学失配，实现芭蕾等敏捷动作模仿，并用运动学策略与 RFC 策略配合生成长时程动作。
- 备注： 代码：https://github.com/Khrylx/RFC。项目：https://www.ye-yuan.com/rfc。参考动作所需的残余力大小可以自然地衡量其物理不可行程度，可作为考虑动力学的 retarget 的评测指标。

### SuperTrack: Motion Tracking for Physically Simulated Characters using Supervised Learning
- 链接： https://doi.org/10.1145/3478513.3480527
- 来源： ACM TOG（SIGGRAPH Asia 2021）
- 作者： Levi Fussell, Kevin Bergamin, Daniel Holden
- 主题： 物理角色动画 / 学习的世界模型 / 可微动力学 / 动作跟踪
- 摘要： 训练一个近似仿真器部分状态转移的世界模型，再把跟踪误差穿过它反向传播来优化跟踪策略，用监督学习取代 PPO。
- 备注： Ubisoft La Forge。论文报告相比 PPO 用更短训练时间取得更高的控制质量，且对数据集规模和分布更不敏感。是 SuperMimic 学习动力学训练方式的直接前作。PDF：https://www.theorangeduck.com/media/uploads/other_stuff/SuperTrack.pdf。

### Physics-based Character Controllers Using Conditional VAEs
- 链接： https://doi.org/10.1145/3528223.3530067
- 来源： ACM TOG（SIGGRAPH 2022）
- 作者： Jungdam Won, Deepak Gopinath, Jessica Hodgins
- 主题： 物理角色动画 / 条件 VAE / 学习的动力学 / 下游任务
- 摘要： 学习条件 VAE 控制器，复现动捕数据集中的行为，并把它们作为运动技能复用于下游任务。
- 备注： Meta。常被称为 PhysicsVAE；SuperMimic 的对比表将其训练方式描述为行为克隆，加上一个穿过冻结学习动力学模型的单步状态一致性项。

### ControlVAE: Model-Based Learning of Generative Controllers for Physics-Based Characters
- 链接： https://arxiv.org/abs/2210.06063
- 来源： ACM TOG（SIGGRAPH Asia 2022）
- 日期： 2022-10-12
- 作者： Heyuan Yao, Zhenhua Song, Baoquan Chen, Libin Liu
- 主题： 物理角色动画 / 基于模型的学习 / 可学习世界模型 / 技能潜空间
- 摘要： 从无组织的动作数据中学习技能潜空间和技能条件化的生成式控制策略，用可学习的世界模型直接监督两者，并高效训练下游任务。
- 备注： 北京大学（刘利斌组）。DOI：https://doi.org/10.1145/3550454.3555434。

### MoConVQ: Unified Physics-Based Motion Control via Scalable Discrete Representations
- 链接： https://arxiv.org/abs/2310.10198
- 来源： ACM TOG（SIGGRAPH 2024）
- 日期： 2023-10-16
- 作者： Heyuan Yao, Zhenhua Song, Yuyang Zhou, Tenglong Ao, Baoquan Chen, Libin Liu
- 主题： 物理角色动画 / VQ-VAE / 基于模型的强化学习 / 通用跟踪
- 摘要： 结合 VQ-VAE 与基于模型的强化学习，从几十小时无结构动作数据中学习离散动作表示，支持通用跟踪、交互控制、文本生成动作和接入大语言模型。
- 备注： 北京大学（刘利斌组）。DOI：https://doi.org/10.1145/3658137。项目：https://moconvq.github.io/。

### Universal Humanoid Motion Representations for Physics-Based Control
- 链接： https://arxiv.org/abs/2310.04582
- 来源： ICLR 2024（Spotlight）
- 日期： 2023-10-06
- 作者： Zhengyi Luo, Jinkun Cao, Josh Merel, Alexander Winkler, Jing Huang, Kris Kitani, Weipeng Xu
- 主题： 物理人形控制 / 通用动作表示 / 变分信息瓶颈 / 分层强化学习
- 摘要： 先学一个能模仿大规模无结构动作数据的模仿器，再用带变分信息瓶颈的编码器-解码器和以本体感知为条件的先验把它蒸馏成潜空间，并用于生成式任务的分层强化学习和 VR 手柄动作跟踪。
- 备注： 常称 PULSE。项目：https://zhengyiluo.github.io/PULSE/。

### Scalable Humanoid Whole-Body Control via Differentiable Neural Network Dynamics
- 链接： https://openreview.net/forum?id=FPgKt7bA8w
- 来源： ICLR 2025 世界模型 Workshop
- 作者： Yu Lei, Zhengyi Luo, Tairan He, Jinkun Cao, Guanya Shi, Kris Kitani
- 主题： 人形机器人 / 可微神经动力学 / 世界模型 / 动作跟踪
- 摘要： 学习神经动力学模型，结合监督学习与强化学习训练人形控制器；论文报告样本效率更高、跟踪误差更低，并可扩展到上万条动作片段。
- 备注： SuperMimic 的相关工作中称其为 SuperDyno，并把它归入仿真角色控制方法。

</details>

<details>
<summary><strong>人体动作重建与先验</strong></summary>

### Trajectory Optimization for Physics-Based Reconstruction of 3d Human Pose from Monocular Video
- 链接： https://arxiv.org/abs/2205.12292
- 来源： CVPR 2022
- 日期： 2022-05-24
- 作者： Erik Gärtner, Mykhaylo Andriluka, Hongyi Xu, Cristian Sminchisescu
- 主题： 人体动作重建 / 单目视频 / 物理引擎 / 轨迹优化
- 摘要： 从非受控视频中估计地面位置和人体尺寸，再用完整物理引擎做轨迹优化，恢复物理上合理的动作，支持自接触以及身体与场景的接触。
- 备注： 在 Human3.6M 上与已有物理方法相当，无需重训即可用于 AIST 舞蹈动作和网络视频。与下面的 DiffPhy 是同组姊妹工作。

### Differentiable Dynamics for Articulated 3d Human Motion Reconstruction
- 链接： https://arxiv.org/abs/2205.12256
- 来源： CVPR 2022
- 日期： 2022-05-24
- 作者： Erik Gärtner, Mykhaylo Andriluka, Erwin Coumans, Cristian Sminchisescu
- 主题： 人体动作重建 / 可微物理 / 单目视频 / 全身接触
- 摘要： 结合带解剖学关节限位的物理人体模型、可微物理仿真器和鲁棒优化，并与图像损失端到端连接，从单目视频中用梯度优化重建物理上合理的动作。
- 备注： 常称 DiffPhy。未找到论文本身的代码；共同作者 Erwin Coumans 维护开源的 Tiny Differentiable Simulator（https://github.com/erwincoumans/tiny-differentiable-simulator）。

### World Motion Models: Flexible Sequence Modeling of SE(3) Trajectories
- 链接： https://arxiv.org/abs/2610.01742
- 来源： NeurIPS 2026（Spotlight）
- 日期： 2026-10-01
- 作者： Jiahui Lei, Qianqian Wang, Trevor Darrell, Angjoo Kanazawa
- 主题： 生成式运动先验 / SE(3) 轨迹 / flow matching / 跨形态 retarget
- 摘要： 把人体、物体、相机以及机器人状态和动作统一表示为稀疏刚体 SE(3) 轨迹，用逐 token 噪声的 flow matching 建模联合分布，使预测、补全、MPC、逆运动学、跨形态 retarget 和策略学习都变成同一网络上的不同掩码。
- 备注： 项目：https://jiahuilei.com/projects/wmm/。从数据学习联合分布，不显式施加物理约束；摘要未说明其 retarget 结果是否满足机器人动力学。

</details>

<details>
<summary><strong>人形机器人运动</strong></summary>

### BFM-Zero: A Promptable Behavioral Foundation Model for Humanoid Control Using Unsupervised Reinforcement Learning
- Link: https://arxiv.org/abs/2511.04131
- Source: ICLR 2026
- Date: 2025-11-06
- Authors: Yitang Li, Zhengyi Luo, Tonghe Zhang, Cunxi Dai, Anssi Kanervisto, Andrea Tirinzoni, Haoyang Weng, Kris Kitani, Mateusz Guzek, Ahmed Touati, Alessandro Lazaric, Matteo Pirotta, Guanya Shi
- Code: https://github.com/LeCAR-Lab/BFM-Zero
- Project: https://lecar-lab.github.io/BFM-Zero/
- Topics: 人形机器人 / 行为基础模型 / 零样本控制
- Summary: 将前向与后向表示学习、条件风格判别器和辅助惩罚结合起来。一套策略在宇树 G1 上接收动作跟踪、目标到达和奖励优化三类提示。
- Notes: 第 3 节使用已重定向到 G1 的 40 条 LAFAN1 动作。论文区分零样本推断和借助仿真额外优化提示向量的结果。[阅读笔记](notes/bfm-zero.md)

### From Language to Locomotion: Retargeting-free Humanoid Control via Motion Latent Guidance
- Link: https://arxiv.org/abs/2510.14952
- Source: arXiv
- Date: 2025-10-16
- Authors: Zhe Li, Cheng Chi, Yangyang Wei, Boan Zhu, Yibo Peng, Tao Huang, Pengwei Wang, Zhongyuan Wang, Shanghang Zhang, Chang Xu
- Topics: 人形机器人 / 语言条件控制 / 策略蒸馏
- Summary: RoboGhost 将文本转换为动作隐向量。部署时，扩散学生策略结合隐向量和观测历史生成机器人指令，省去在线重定向。
- Notes: arXiv v2 的图 2 和第 3.3 节显示，训练阶段使用了重定向数据和学习跟踪参考动作的教师策略。[阅读笔记](notes/roboghost.md)

### [已撤回] Beyond Retargeting: Low-Latency and Robust Humanoid Whole-Body Teleoperation with Learned Atomic Motion Primitives
- Link: https://arxiv.org/abs/2610.07891
- Source: arXiv
- Date: 2026-10-06
- Authors: Xiayan Xu, Jiyu Yu, Xingzhou Chen, Siyi Qian, Zongyu Ma, Lilu Liu, Ling Shi, Haodong Zhang
- Topics: 人形机器人 / 遥操作 / 策略蒸馏
- Summary: **作者已于 2026-11-09 撤回。** 初版描述了直接从人体观测生成控制动作的学生策略，教师策略使用重定向片段训练。
- Notes: arXiv 撤回说明提及数据使用许可与内部开源合规审查尚待完成。仅保留为历史背景，性能结果不纳入比较。

### TrackBack: Improving Humanoid Motion Executability via Closed-Loop Execution Feedback
- Link: https://arxiv.org/abs/2612.16392
- Source: arXiv
- Date: 2026-12-10
- Authors: Tianyu Xiong, Yi Lu, Qingrui Zhao, Xiao-Xiao Long, Qiu Shen, Xun Cao
- Project: https://bear-ty.github.io/Trackback_web/
- Topics: 人形机器人 / 动作修正 / 可微世界模型
- Summary: 固定根轨迹，将执行误差通过冻结的跟踪器和学习得到的世界模型反传，修正关节参考。训练后的网络通过一次前向推理完成修正。
- Notes: [表 S5](https://arxiv.org/pdf/2612.16392#page=16) 中，仅用残差模块时，LAFAN1 S5 平均刚体位置误差从 177.58 降至 167.56 mm。2,232 个窗口中，完成数仅从 1,942 增至 1,944。评测使用 MuJoCo 中的 G1 仿真模型。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### Trust What Repeats: Capped World-Model Policy Gradients for Humanoid Motion Tracking
- Link: https://arxiv.org/abs/2611.27648
- Source: arXiv
- Date: 2026-11-20
- Authors: Xuzhe Dang, Stefan Edelkamp
- Code: https://github.com/XZDang13/trustmimic
- Topics: 人形机器人 / 动作跟踪 / 世界模型梯度
- Summary: 在 G1 上检验想象轨迹的梯度能否预测动作变化在仿真器中的实际效果。以批次中位数的倍数为上限，裁剪每条轨迹的动作梯度范数，并调整采样。
- Notes: 论文检验了 SuperMimic 跟踪器的动作梯度。对参考轨迹求导时的梯度可靠性仍需单独验证。

### Make Tracking Easy: Neural Motion Retargeting for Humanoid Whole-body Control
- Link: https://arxiv.org/abs/2603.22201
- Source: arXiv
- Date: 2026-03-23
- Authors: Qingrui Zhao, Kaiyue Yang, Xiyu Wang, Shiqi Zhao, Yi Lu, Xinfang Zhang, Qiu Shen, Xiao-Xiao Long, Xun Cao
- Code: https://github.com/NJU3DV-HumanoidGroup/MakeTrackingEasy
- Project: https://nju3dv-humanoidgroup.github.io/nmr.github.io/
- Topics: 人形机器人 / 神经网络重定向 / 物理监督
- Summary: NMR 将人体动作聚类，用强化学习专家修复含噪示范，再用所得轨迹监督 CNN–Transformer 对整段动作进行重定向。
- Notes: 可与 SMR 对照训练标签的生成方式以及推理时是否需要未来帧。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### SMR: Learning Streaming Motion Retargeting from Human Motion Semantics
- Link: https://arxiv.org/abs/2610.29169
- Source: arXiv
- Date: 2026-10-21
- Authors: Chun Gu, Juntong Zhang, Jingyu Li, Li Zhang
- Project: https://logosintelligencelab.github.io/SMR/
- Topics: 人形机器人 / 流式重定向 / 模仿学习
- Summary: 物理仿真中的专家跟踪人体关键点、朝向和速度。因果 Transformer 从筛选后的成功执行轨迹中学习，仅依靠当前帧与历史帧完成流式重定向。
- Notes: 注意区分专家接收的任务空间目标和学生生成的机器人关节参考。论文使用同一个下游控制器评测不同方法的输出。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### SPARK: Skeleton-Parameter Aligned Retargeting on Humanoid Robots with Kinodynamic Trajectory Optimization
- Link: https://arxiv.org/abs/2603.11480
- Source: arXiv
- Date: 2026-03-12
- Authors: Hanwen Wang, Qiayuan Liao, Bike Zhang, Kunzhao Ren, Koushil Sreenath, Xiaobin Xiong
- Topics: 人形机器人 / 骨架对齐 / 运动学与动力学联合轨迹优化
- Summary: 先将人体骨架标定到目标机器人尺寸，再通过运动学优化和逆动力学逐步构造初值，最后联合优化机器人运动和关节力矩。
- Notes: 该方法同时输出状态轨迹与力矩曲线。可对照 Roto，逐阶段检查引入了哪些约束。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### DynaRetarget: Dynamically-Feasible Retargeting using Sampling-Based Trajectory Optimization
- Link: https://arxiv.org/abs/2602.06827
- Source: arXiv
- Date: 2026-02-06
- Authors: Victor Dhédin, Ilyass Taouil, Shafeef Omar, Dian Yu, Kun Tao, Angela Dai, Majid Khadiv
- Topics: 人形机器人 / 移动操作 / 基于采样的轨迹优化
- Summary: 在仿真中采样候选控制序列，逐步推进优化时域，修正长时人形机器人与物体交互中的运动学参考轨迹。
- Notes: 作者评测了数百条示范，并在相同跟踪目标下改变物体质量、尺寸与几何形状。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### Direct Dynamic Retargeting for Humanoid Imitation Learning from Videos
- Link: https://arxiv.org/abs/2605.23762
- Source: arXiv
- Date: 2026-05-22
- Authors: Constant Roux, Ludovic De Matteïs, Mathias Gatineau, Armand Jordana, Valentin Guillet, Nicolas Mansard, Olivier Stasse, Philippe Souères
- Project: https://gepetto.github.io/robot-motion/ddr/
- Topics: 人形机器人 / 动力学重定向 / 采样式 MPC / 视频模仿学习
- Summary: 在 MuJoCo（Hydrax）中通过任务空间交叉熵采样式 MPC 直接跟踪单目视频与 AMASS ACCAD 的人体关键点，仅将几何重定向用作热启动且无需接触标注；RL 策略零样本迁移至 Unitree H1-2 和 R1。
- Notes: v2（2026-11-17）列出 8 位作者（第三位新增 Mathias Gatineau）。论文报告接触不匹配率低于几何重定向（Monocular-Video 上 8.1% vs. 17.9%），ACCAD 骨盆 10 cm 内成功率高于关节空间动力学基线（55.8% vs. 31.1%），单张 H100 上每秒动作耗时约 45 秒至 3 分钟。仅限平地；PDF 承诺开源代码与 AMASS 参考数据但未印出仓库链接。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### Dense Temporal Motion Retargeting for Legged Robots
- Link: https://arxiv.org/abs/2609.38617
- Source: arXiv
- Date: 2026-09-29
- Authors: Jaeryeong Kim, Taerim Yoon, Jin Cheng, Sungjoon Choi, Stelian Coros
- Project: https://jaeryeongnicolekim.com/Dense-Temporal-Motion-Retargeting-For-Legged-Robots/
- Topics: 腿足机器人 / 时序重定向 / 采样式 MPC / 动力学可行性
- Summary: 从运动学重定向（SoMa-RT）出发，在 MuJoCo Warp 中用 MPPI 联合优化控制输入与每步时间缩放，覆盖 999 条 BONES-SEED 片段及 Unitree G1、R1、H1-2、Booster T1（另含两条 Go1 片段），并在 G1 真机验证。
- Notes: 报告在四款人形上相对 SoMa-RT 中位下游跟踪误差降低 13.4%（Q25 降 1.8%，Q75 降 14.9%），求解速度约为 STMR 的 19 倍（RTX 4090 上约为动作时长的 80–100 倍）。跟踪误差是在训练片段上对照各方法自身生成的参考轨迹计算。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### ReActor: Reinforcement Learning for Physics-Aware Motion Retargeting
- Link: https://arxiv.org/abs/2605.06593
- Source: ACM TOG / SIGGRAPH 2026 / arXiv
- Date: 2026-05-07
- Authors: David Müller, Agon Serifi, Sammy Christen, Ruben Grandia, Espen Knoop, Moritz Bächer
- Topics: 人形机器人 / 物理感知重定向 / 双层优化 / 强化学习
- Summary: 在 Isaac Sim 中将动作重定向建模为双层优化：下层为允许残差根部外力的 RL 跟踪策略，上层优化各刚体目标偏移；评测涵盖 Unitree G1、Lima（含真机）与 ANYmal D。
- Notes: 发表于 ACM Trans. Graph. 45(4), Art. 97（2026 年 7 月）。报告在过滤后的 AMASS 上自穿模与地面穿模均为 0.00，下游无残差外力 G1 跟踪成功率 97.45%（GMR 89.93%、OmniRetarget 95.51%），单 GPU 约 6.5 小时。下游误差按各方法自身参考计算。社区复现见 [blinkReactor](repos.md#blinkreactor)。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### RoboForge: Cross-space Motion Refinement for Physically Executable Humanoid Whole-body Tracking
- Link: https://arxiv.org/abs/2603.17927
- Source: arXiv
- Date: 2026-03-18
- Authors: Xichen Yuan, Zhe Li, Zhenzhe Zhang, Yangyang Wei, Xinying Guo, Shanghang Zhang, Jianfei Yang
- Topics: 人形机器人 / 参考轨迹修正 / 采样式优化 / 动作跟踪
- Summary: 面向 Unitree G1 的三阶段参考修正框架，依次结合扩散模型人体空间修补、运动学接触与自碰撞修复，以及物理仿真中的退火采样式 PD 控制优化，并在真机上演示 30 余条动作。
- Notes: v3 发布于 2026-11-19。在 GMR 与冻结 BeyondMimic 跟踪器下，报告分阶段成功率由 89.51% → 90.14%（人体修补）→ 93.75%（运动学修复）→ 96.20%（退火动力学）。误差对照修正后的参考轨迹测得；未报告计算耗时与相对原始人体动作的偏离量。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### OmniTrack: General Motion Tracking via Physics-Consistent Reference
- Link: https://arxiv.org/abs/2602.23832
- Source: arXiv
- Date: 2026-02-27
- Authors: Yuhan Li, Peiyuan Zhi, Yunshen Wang, Tengyu Liu, Sixu Yan, Wenyu Liu, Xinggang Wang, Baoxiong Jia, Siyuan Huang
- Project: https://omnitrack-humanoid.github.io/
- Topics: 人形机器人 / 通用动作跟踪 / 物理一致参考 / 遥操作
- Summary: 面向 Unitree G1 的两阶段框架：先由 Isaac Lab 中的特权通用策略将运动学重定向转换为物理一致的仿真轨迹，再用这些轨迹训练可部署的部分观测跟踪器，并在真机实现长达一小时的连续跟踪及连续 17 次侧空翻。
- Notes: 报告消除参考中的穿模与悬空，40 条 LAFAN1 受推扰成功率从 88.18% 提至 92.57%（对照原始参考评测），24 条高难子集达 84.81%（BeyondMimic 70.04%），未见 KIT 动作上为 96.88% vs. 96.52–96.56%。第二阶段还额外引入基于 rollout 数据的接触与平滑奖励。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### HuMBLE: Human Motion-Driven Behavior Learning for Embodied Locomotion
- Link: https://arxiv.org/abs/2610.10489
- Source: arXiv
- Date: 2026-10-07
- Authors: Mike Zhang, Dongho Kang, Kevin Bergamin, Nicola Burger, Robin Deits, Jonathan Foster, Bilal Hammoud, Katie Hughes, Francesco Iacobelli, Twan Koolen, M. Eva Mungai, Zach Nobles, Shane Rozen-Levy, Jean Pierre Sleiman, Fangzhou Yu, Yunbo Zhang, Alfred Rizzi, Jessica Hodgins, Scott Kuindersma, Yeuhi Abe, Sylvain Bertrand, Farbod Farshidian
- Topics: 人形机器人 / 运动控制 / 教师-学生蒸馏 / 人体动作先验
- Summary: 利用约 3 小时自采动捕数据在 Isaac Lab 中训练参考条件化教师策略，蒸馏为仅需本体感觉与平面速度指令的行走策略并经多任务 RL 微调，在 Atlas R1、Atlas D1 与 Unitree G1 上验证。
- Notes: 采用两阶段运动学重定向并按 `1/sqrt(scale)` 缩放帧率以维持名义重力，动力学可行性交由 RL 解决。未单独消融时间缩放；论文承诺释放人体与 G1 数据集但未印出链接。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### Retargeting Matters: General Motion Retargeting for Humanoid Motion Tracking
- Link: https://arxiv.org/abs/2510.02252
- Source: arXiv
- Date: 2025-10-02
- Authors: João Pedro Araújo, Yanjie Ze, Pei Xu, Jiajun Wu, C. Karen Liu
- Code: https://github.com/YanjieZe/GMR
- Project: https://jaraujo98.github.io/retargeting_matters
- Topics: 人形机器人 / 运动学重定向 / 动作跟踪 / 评测
- Summary: 在 21 条 LAFAN1 序列上系统比较 PHC、ProtoMotions、基于 Mink 的 GMR 与 Unitree 重定向对 Unitree G1 单动作 BeyondMimic RL 跟踪策略的影响（Isaac Sim 与 MuJoCo）。
- Notes: 报告 21 条序列中有 14 条在所有重定向方法下成功率均超过 98%，并将失败归因于地面穿模、自穿模与关节突变等运动学伪影。配套仓库见 [GMR](repos.md#gmr)。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### Kinodynamic Motion Retargeting for Humanoid Locomotion via Multi-Contact Whole-Body Trajectory Optimization
- Link: https://arxiv.org/abs/2603.09956
- Source: arXiv
- Date: 2026-03-10
- Authors: Xiaoyu Zhang, Steven Haener, Varun Madabushi, Maegan Tucker
- Topics: 人形机器人 / 运动学与动力学重定向 / 轨迹优化 / 地面反作用力
- Summary: 将人形行走重定向（KDMR）建模为多接触全身轨迹优化（CasADi/Pinocchio），结合刚体动力学、力矩约束以及由实测人体地面反作用力提取的脚跟/脚尖接触时序，随后在 Unitree G1 真机部署 BeyondMimic 跟踪策略。
- Notes: v2 发布于 2026-07-30。在 100 次 rollout 中报告相对 GMR 全局刚体跟踪误差降低 38.1%（行走）和 46.8%（扭转），均对照各自训练参考评测；800 帧求解耗时 88.6–282.4 秒（GMR 为 7–10 秒）。仅评测两条带测力台数据的动作；PDF 仅印出匿名代码链接。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### A Scalable Whole-body Motion Transfer via Implicit Kinodynamic Motion Retargeting
- Link: https://arxiv.org/abs/2509.15443
- Source: arXiv / RSS 2026 Workshop
- Date: 2025-09-18
- Authors: Xingyu Chen, Hanyu Wu, Sikai Wu, Mingliang Zhou, Diyun Xiang, Haodong Zhang, Yangchen Zhou, Yukang Gao, Yi Gu, Renjing Xu
- Project: https://cybercal.github.io/webpage.ikmr
- Topics: 人形机器人 / 神经网络重定向 / 物理先验微调
- Summary: 提出基于图卷积双自编码器的隐式运动动力学重定向（IKMR），在 2,200 对 AMASS 人体-G1 动作上预训练并用物理仿真中 440 条 RL 策略轨迹微调，报告约 5,000 fps 吞吐及真机部署。
- Notes: v2 发布于 2026-06-30。物理微调在 2,400 条片段上将平均关节加速度由 30.20 降至 29.15 rad/s²、加加速度由 456.60 降至 435.37 rad/s³；未报告预训练与微调模型的下游跟踪对比。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### StableMimic: Smooth Human-Like Recovery for Humanoid Motion Tracking - Learning Beyond the Tracking Distribution for Structured Post-Fall Behavior
- Link: https://arxiv.org/abs/2608.02385
- Source: arXiv
- Date: 2026-08-03
- Authors: Weihao Wu, Ming Huang, Ruofei Liu, Jinglei Nie, Shuxiang Guo, Chunying Li
- Topics: 人形机器人 / 动作跟踪 / 跌倒恢复 / 混合专家
- Summary: 门控网络根据本体感觉历史融合跟踪与恢复专家的输出。训练时用隐藏的起身参考引导恢复，原动作指令始终向前推进。
- Notes: 作者报告，在 MuJoCo 的 100 次配对推倒试验中全部恢复成功。G1 真机仅作定性演示。[阅读笔记](notes/stablemimic.md)。

### DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking
- Link: https://arxiv.org/abs/2611.32944
- Source: arXiv
- Date: 2026-11-24
- Authors: Chaoyue Xing, Linyi Huang, Yiting He, Yixuan Yin, Siqi Hou, Yi Zhang, Liyuan Pan, Miaomiao Liu, Daqi Liu
- Code: https://github.com/AgibotTech/Dynamimic
- Project: https://xccyue.github.io/DynaMimic-site/
- Dataset: https://github.com/AgibotTech/Dynamimic/releases/tag/v1.0.0
- Topics: 人形机器人 / 可微世界模型 / 接触动力学 / 动作跟踪
- Summary: 网络预测候选支撑连杆上的接触力与力矩，以及残差广义力。世界模型将预测结果代入拉格朗日正动力学方程，推进机器人状态。
- Notes: 作者报告，在 60 段完整的 LAFAN1 动作上，平均关节位置误差比 SuperMimic 低 18.6%。智元 A3 真机演示包括倒地起身、侧手翻和撑箱腾越。[阅读笔记](notes/dynamimic.md)。

### Super Visual Mimic: Learning Perceptive Humanoid Control in Hours
- Link: https://supervisualmimic.github.io/SuperVisualMimic.pdf
- Source: 项目预印本
- Date: 2026-12-15
- Authors: Yilang Liu, Haoxiang You, Xihang Yu, Eric Yang Yu, Yandong Ji, Songyuan Zhang, Chuchu Fan, Ian Abraham
- Code: https://github.com/SuperVisualMimic/SuperVisualMimic
- Project: https://supervisualmimic.github.io/
- Dataset: https://github.com/SuperVisualMimic/SuperVisualMimic/blob/main/docs/DATA.md
- Topics: 人形机器人 / 深度视觉 / 跑酷 / 地形感知世界模型
- Summary: 利用地形感知的可微世界模型，在同一阶段联合训练使用特权信息的动作跟踪器和深度视觉策略。两者共享运动解码器，并对齐隐空间指令。
- Notes: 日期取自项目 PDF 元数据。论文报告从 MuJoCo Warp 迁移到 MuJoCo、Genesis 与 Isaac Sim 的结果。作者将 G1 真机结果列为待发布。

### CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids
- Link: https://arxiv.org/abs/2612.17317
- Source: arXiv
- Date: 2026-12-10
- Authors: Gaoxiang Zhao, Geng Chen, Lingjie Liu
- Project: https://canonmimic.github.io/
- Dataset: https://huggingface.co/datasets/bones-studio/seed
- Topics: 人形机器人 / 跨形态 / 动作跟踪 / 在线重定向
- Summary: 统一不同人形机器人的动作尺度、观测坐标系、关节零位和本体描述。训练时通过 GPU 在线逆运动学（IK）为 15 个模板本体和 285 个生成本体提供参考动作。
- Notes: 表 II 报告训练 3,000 次更新后，16 个未参与训练的仿真机器人平均成功率为 94.4%。其中 8 个测试机器人的平均成功率为 92.3%。[阅读笔记](notes/canonmimic.md)。

### Learning Whole-Body Humanoid Locomotion via Motion Generation and Motion Tracking
- Link: https://arxiv.org/abs/2604.17335
- Source: IEEE Robotics and Automation Letters (RA-L), 2026, 11(9), 10194–10201
- Date: 2026-04-19
- Authors: Zewei Zhang, Kehan Wen, Michael Xu, Junzhe He, Chenhao Li, Takahiro Miki, Clemens Schwarke, Chong Zhang, Xue Bin Peng, Marco Hutter
- Topics: humanoid / locomotion / whole-body control / robot learning / perception / sim-to-real
- Summary: 面向 Unitree G1 的 terrain-aware 全身人形运动框架，结合 diffusion-based motion generation 与 RL motion tracking，并展示硬件越障结果。
- Notes: 已发表于 IEEE RA-L 2026，DOI：https://doi.org/10.1109/LRA.2026.3710365；项目：https://wholebodylocomotion.github.io/。

### SoftMimic: Learning Compliant Whole-body Control from Examples
- Link: https://arxiv.org/abs/2510.17792
- Source: arXiv
- Date: 2025-10-20
- Authors: Gabriel B. Margolis, Michelle Wang, Nolan Fey, Pulkit Agrawal
- Topics: humanoid / whole-body control / imitation learning / compliance / reinforcement learning / sim-to-real / Unitree G1
- Summary: 从示例动作学习人形机器人柔顺全身控制的方法：先用 inverse kinematics 生成可行的柔顺动作增强数据，再训练 RL policy 在跟踪参考动作的同时吸收外界扰动，而不是刚性纠偏。
- Notes: 项目页: https://gmargo11.github.io/softmimic/；代码: https://github.com/Improbable-AI/softmimic。论文标注机构为 MIT Improbable AI Lab，通讯作者为 Gabriel B. Margolis 和 Michelle Wang。

### BeyondMimic: From Motion Tracking to Versatile Humanoid Control via Guided Diffusion
- Link: https://arxiv.org/abs/2508.08241
- Source: arXiv
- Date: 2025-08-11
- Authors: Qiayuan Liao, Takara E. Truong, Xiaoyu Huang, Yuman Gao, Guy Tevet, Koushil Sreenath, C. Karen Liu
- Topics: humanoid / motion tracking / guided diffusion / whole-body control / versatile control
- Summary: 用 guided diffusion 将 motion-tracking 式人形控制扩展到更通用的行为生成与适配。
- Notes: 适合与 residual learning、skill blending 等“超越纯 tracking”的路线对照。

### SONIC: Supersizing Motion Tracking for Natural Humanoid Whole-Body Control
- Link: https://arxiv.org/abs/2511.07820
- Source: Science Robotics / arXiv
- Date: 2025-11-11
- Authors: Zhengyi Luo, Ye Yuan, Tingwu Wang, Chenran Li, Fernando Castañeda, Sirui Chen, Zi-Ang Cao, Jiefeng Li, David Minor, Qingwei Ben, Jinhyung Park, David Sami, Zi Wang, Xingye Da, Runyu Ding, Cyrus Hogg, Lina Song, Edy Lim, Eugene Jeong, Tairan He, Haoru Xue, Wenli Xiao, Simon Yuen, Jan Kautz, Yan Chang, Umar Iqbal, Linxi "Jim" Fan, Yuke Zhu
- Topics: humanoid / whole-body control / motion tracking / large-scale training / natural motion / GEAR
- Summary: NVIDIA GEAR 方向的大规模人形全身 motion tracking 工作，目标是在广泛人类动作数据上学习自然的全身控制。
- Notes: 后续跟踪代码、actuator modeling、部署和数据规模化细节时，应与现有 SONIC/GEAR 仓库条目关联。

### HoloMotion-1 Technical Report
- Link: https://arxiv.org/abs/2605.15336
- Source: arXiv technical report
- Date: 2026-05-14
- Authors: Maiyue Chen, Kaihui Wang, Bo Zhang, Xihan Ma, Zhiyuan Yang, Yi Ren, Qijun Huang, Zihao Zhu, Yucheng Wang, Zhizhong Su
- Topics: humanoid / motion learning / whole-body control / technical report
- Summary: HoloMotion-1 相关技术报告，可作为近期人形动作学习和全身技能生成方向的参考。
- Notes: 后续重点核查项目资产、数据/代码可用性，以及它和 SONIC、BeyondMimic 式 tracking pipeline 的差异。

</details>

<details>
<summary><strong>四足运动</strong></summary>

### Learning quadrupedal locomotion on deformable terrain
- Link: https://www.science.org/doi/pdf/10.1126/scirobotics.ade2256
- Source: Science Robotics
- Topics: quadruped / deformable terrain / locomotion / adaptation
- Summary: 面向可变形地形的学习式四足运动，强调成功迁移。

### Learning Agile Robotic Locomotion Skills by Imitating Animals
- Link: https://arxiv.org/abs/2004.00784
- Source: RSS
- Date: 2020-04-02
- Authors: Xue Bin Peng, Erwin Coumans, Tingnan Zhang, Tsang-Wei Edward Lee, Jie Tan, Sergey Levine
- Code: https://github.com/erwincoumans/motion_imitation
- Project: https://xbpeng.github.io/projects/Robotic_Imitation/index.html
- Dataset: https://starke-consult.de/AI4Animation/SIGGRAPH_2018/MotionCapture.zip
- Topics: 四足 / 动作模仿 / 动作重定向 / 仿真到真机 / 域适应
- Summary: 用关键点 IK 把狗的动捕重定向到宇树 Laikago，在 PyBullet 中随机化动力学，训练以未来参考帧为条件的 DeepMimic 式跟踪器；上真机时用 advantage-weighted regression 搜索带信息瓶颈的动力学隐变量。
- Notes: RSS 2020 最佳论文。每个技能约用 50 次真机试验完成适应。适应后在 10 个技能中的 7 个上取得最高真机回报，简单踏步类技能只靠随机化即可。未能实现大跳跃和快速奔跑。[阅读笔记](notes/imitating-animals.md)。

### RMA: Rapid Motor Adaptation for Legged Robots
- Link: https://arxiv.org/pdf/2107.04034
- Source: arXiv
- Topics: locomotion / adaptation / legged robots
- Summary: 腿足机器人的快速运动适应方法。

### Extreme Parkour with Legged Robots
- Link: https://extreme-parkour.github.io/
- Source: project page / arXiv
- Date: 2023
- Authors: Xuxin Cheng, Kexin Shi, Ananye Agarwal, Deepak Pathak
- Topics: quadruped / parkour / vision-based locomotion / reinforcement learning / sim-to-real / depth camera
- Summary: 在仿真中训练单个端到端神经网络策略，让低成本四足机器人直接基于前向深度图执行动态 parkour，展示高跳、跳远、倒立、倾斜坡道通过，并能泛化到新障碍路线。
- Notes: Isaaclab_Parkour 仓库引用的基础工作；适合作为视觉敏捷运动和 parkour 式腿足 RL 的锚点论文。

### Robot Parkour Learning
- Link: https://robot-parkour.github.io/
- Source: CoRL 2023 / project page
- Date: 2023
- Authors: Ziwen Zhuang, Zipeng Fu, Jianren Wang, Christopher G. Atkeson, Sören Schwertfeger, Chelsea Finn, Hang Zhao
- Topics: quadruped / parkour / vision-based locomotion / reinforcement learning / distillation / sim-to-real / depth camera
- Summary: 先用强化学习获得多种四足 parkour 技能，再蒸馏成单个基于自我中心深度图的视觉策略，使机器人能在真实环境中自主选择并执行越高障碍、跨大间隙、钻低障碍、穿窄缝和奔跑等技能。
- Notes: CoRL 2023 Oral，Best Systems Paper Award Finalist；官方代码：https://github.com/ZiwenZhuang/parkour。

### Evaluation of an Actuated Spine in Agile Quadruped Locomotion
- Link: https://arxiv.org/abs/2605.07988
- Source: arXiv
- Date: 2026-05-08
- Authors: Nico Bohlinger, Piotr Kicki, Davide Tateo, Krzysztof Walas, Jan Peters
- Topics: quadruped / locomotion / morphology / agile locomotion / simulation
- Summary: 研究 1-DOF 主动脊柱在高速奔跑、楼梯、坡面、跨栏和爬行等四足敏捷任务中的作用。
- Notes: 是 morphology-aware locomotion design 的有用参考，而不仅是控制器比较。

### Learning to Balance Motor Thermal Safety and Quadrupedal Locomotion Performance with Residual Policy
- Link: https://arxiv.org/abs/2605.27046
- Source: arXiv
- Date: 2026-05-26
- Authors: Yuhang Wan, Weixian Lin, Letian Qian, Yiqi Zou, Weiwei Wu, Shengwei Wu, Chuanlin Zhao, Xin Luo
- Topics: quadruped / reinforcement learning / motor thermal safety / residual policy / sim-to-real / Unitree A1
- Summary: 将全身电机热模型集成进四足强化学习，在名义地形运动策略之上训练残差策略，让机器人在轨迹跟踪性能与电机过热风险之间权衡。
- Notes: Unitree A1 真机实验报告在 3 kg 负载下可在多种地形稳定行走超过 13 分钟，而名义策略约 5 分钟后出现电机过热。

### Discovery of skill-switching criteria for learning agile quadruped locomotion
- Link: https://arxiv.org/abs/2502.06676
- Source: Frontiers in Robotics and AI / arXiv
- Date: 2025-02-10
- Authors: Wanming Yu, Fernando Acero, Vassil Atanassov, Chuanyu Yang, Ioannis Havoutis, Dimitrios Kanoulas, Zhibin Li
- Topics: quadruped / agile locomotion / skill switching / reinforcement learning / hierarchical control
- Summary: 研究如何发现 locomotion skills 之间的切换判据，使四足机器人能更稳定地执行敏捷运动。
- Notes: 适合与 mixture-of-experts routing 和统一多技能策略中的技能选择机制对照。Best Paper: no confirmed。

### MoE-Loco: Mixture of Experts for Multitask Locomotion
- Link: https://arxiv.org/abs/2503.08564
- Source: IROS 2025 / arXiv
- Date: 2025-03-11
- Authors: Runhan Huang, Shaoting Zhu, Yilun Du, Hang Zhao
- Topics: locomotion / multitask learning / mixture of experts / reinforcement learning / expert routing
- Summary: 将 mixture-of-experts 架构用于多任务 locomotion，强调不同专家在运动任务中的专门化和路由。
- Notes: 是腿足控制中 MoE-style policy decomposition 的有用锚点。Best Paper: no confirmed。

### Learning Multi-Skill Legged Locomotion Using Conditional Adversarial Motion Priors
- Link: https://arxiv.org/abs/2509.21810
- Source: arXiv
- Date: 2025-09-26
- Authors: Ning Huang, Zhentao Xie, Qinchuan Li
- Topics: legged locomotion / multi-skill learning / conditional adversarial motion priors / imitation learning / reinforcement learning
- Summary: 使用 conditional adversarial motion priors 学习多技能腿足运动，把 AMP 式模仿目标和 skill-conditioned control 连接起来。
- Notes: 后续重点看条件表示、discriminator 结构和 skill-library 假设，并与 MoE / skill-switching 方法对比。

### Spatio-Temporal Motion Retargeting for Quadruped Robots
- Link: https://arxiv.org/abs/2404.11557
- Source: T-RO / arXiv
- Date: 2024-04-17
- Authors: Taerim Yoon, Dongho Kang, Seungmin Kim, Jin Cheng, Minsung Ahn, Stelian Coros, Sungjoon Choi
- Project: https://taerimyoon.me/Spatio-Temporal-Motion-Retargeting-for-Quadruped-Robots/
- Topics: 四足机器人 / 时空重定向 / 轨迹优化 / 模仿学习
- Summary: 两阶段四足动作重定向框架（STMR）：先进行带足端防滑移与穿模约束的空间重定向，再在 MuJoCo 模型控制器外层用贝叶斯优化调整分段时长，最后在 Isaac Gym 中训练残差 RL 策略并部署至 Unitree Go1、Go2、AlienGo 和 B2。
- Notes: 发表于 IEEE Transactions on Robotics, vol. 41, pp. 5471–5490, 2025（v3 发布于 2025-07-24）。报告在 6 条动作与 3 款四足上 DTW 跟踪误差 48.7 mm（无时序缩放 88.4 mm、仅空间阶段 154.2 mm；评测前先将原动作时长拉长 2 倍）。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

</details>

<details>
<summary><strong>数据驱动优化</strong></summary>

### Data-Enabled Predictive Control: In the Shallows of the DeePC
- Link: https://arxiv.org/pdf/1811.05890
- Source: arXiv
- Topics: data-driven control / predictive control / DeePC
- Summary: DeePC 方向的数据驱动预测控制基础论文。

### Toward a Data-Driven Template Model for Quadrupedal Locomotion
- Link: https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9799758
- Source: IEEE
- Topics: quadruped / template models / data-driven control
- Summary: 面向四足运动的数据驱动 template model 工作。

### Deep DeePC: Data-enabled predictive control with low or no online optimization using deep learning
- Link: https://aiche.onlinelibrary.wiley.com/doi/pdf/10.1002/aic.18644
- Source: journal article
- Topics: DeePC / deep learning / predictive control
- Summary: 使用深度学习降低或消除在线优化需求的 Deep DeePC。

### prescyent
- Link: https://github.com/hucebot/prescyent
- Source: GitHub
- Topics: data-driven control / trajectory prediction
- Summary: Python 数据驱动轨迹预测库。

</details>

<details>
<summary><strong>灵巧操作</strong></summary>

### SimToolReal: An Object-Centric Policy for Zero-Shot Dexterous Tool Manipulation
- Link: https://simtoolreal.github.io/
- Source: project page
- Topics: dexterous manipulation / sim-to-real / policy learning
- Summary: 面向 zero-shot dexterous tool manipulation 的 object-centric policy。
- Notes: PDF: https://arxiv.org/pdf/2602.16863 and code: https://github.com/tylerlum/simtoolreal。

### TactAlign: Human-to-Robot Policy Transfer via Tactile Alignment
- Link: https://yswi.github.io/tactalign/
- Source: project page
- Topics: dexterous manipulation / tactile alignment / policy transfer
- Summary: 通过 tactile alignment 进行人到机器人的策略迁移。
- Notes: PDF: https://arxiv.org/pdf/2602.13579。

### SPIDER: Scalable Physics-Informed Dexterous Retargeting
- Link: https://arxiv.org/abs/2511.09484
- Source: arXiv
- Date: 2025-11-12
- Authors: Chaoyi Pan, Changhao Wang, Haozhi Qi, Julen Urain, Zixi Liu, Homanga Bharadhwaj, Akash Sharma, Tingfan Wu, Guanya Shi, Jitendra Malik, Francois Hogan
- Code: https://github.com/facebookresearch/spider
- Project: https://jc-bao.github.io/spider-project
- Dataset: https://huggingface.co/datasets/retarget/retarget_full
- Topics: 灵巧操作 / 人形移动操作 / 物理重定向 / 采样式优化
- Summary: 面向 9 种本体（灵巧手与人形机器人）的物理在环采样式重定向框架，支持 Isaac Gym、Genesis 与 MuJoCo Warp 及可选虚拟接触引导，报告计算开销约为 RL 基线的 1/10，并发布仿真手-物交互数据集。
- Notes: v3 发布于 2026-09-26。人形部分报告在 LAFAN1 与 AMASS 上相对 GMR 降低开环回放误差并改善人形搬箱抓取；真机实验仅覆盖机械臂-灵巧手操作。配套仓库见 [SPIDER](repos.md#spider)。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### Dexify: Dexterous Hand-Object Retargeting Made Easy with a Differentiable World Model
- Link: https://arxiv.org/abs/2611.41056
- Source: arXiv
- Date: 2026-11-30
- Authors: Tenghui Wang, Kaiwen Song, Kerui Ren, Xijie Yang, Xinzhe Wang, Xingyu Miao, Yuanbo Xiangli, Tao Lu, Mulin Yu, Feng Gao
- Project: https://sanbens.github.io/dexify/
- Topics: 灵巧操作 / 物理重定向 / 可微世界模型
- Summary: 在 MuJoCo Warp 中通过接触感知可微世界模型反传梯度训练单一跟踪策略，约 15.3 GPU 小时即将 26,748 条运动学手-物片段（37.28 小时、3,406 个物体）转换为 XHAND 与 Sharpa Wave 的物理可行轨迹。
- Notes: 非腿足机器人（浮动腕部灵巧手）；因涉及可微世界模型重定向并与 SPIDER 对比而收录。主实验采用 4 倍 XHAND 手指力矩上限（零样本转换率 51.0% vs. SPIDER 49.4%）；在真实力矩上限下零样本转换率降至 31.0%（SPIDER 为 42.4%）。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

</details>

<details>
<summary><strong>数据集与基准</strong></summary>

### GrandTour: A Legged Robotics Dataset in the Wild for Multi-Modal Perception and State Estimation
- Link: https://arxiv.org/abs/2602.18164
- Source: arXiv
- Date: 2026-02-20
- Authors: Jonas Frey, Turcan Tuna, Frank Fu, Katharine Patterson, Tianao Xu, Maurice Fallon, Cesar Cadena, Marco Hutter
- Topics: quadruped / dataset / perception / state estimation / navigation / SLAM
- Summary: ETH RSL 用 ANYmal-D 在多样室内外环境中采集的大规模多模态腿足机器人数据集，包含高精度 ground truth。
- Notes: 对需要真实腿足数据的感知、状态估计和导航工作特别重要。

### PHUMA: Physically Reliable Humanoid Locomotion Dataset
- Link: https://arxiv.org/abs/2510.26236
- Source: CoRL 2026 / arXiv
- Date: 2025-10-30
- Authors: Kyungmin Lee, Sibeen Kim, Youngdo Lee, Minho Park, Hyunseung Kim, Dongyoon Hwang, Donghu Kim, Hojoon Lee, Jaegul Choo
- Code: https://github.com/DAVIAN-Robotics/PHUMA
- Project: https://davian-robotics.github.io/PHUMA/
- Dataset: https://huggingface.co/datasets/DAVIAN-Robotics/PHUMA
- Topics: 人形机器人 / 数据集 / 物理约束运动学重定向 / 数据筛选
- Summary: 结合物理感知筛选与 PhySINK（带关节可行性、贴地与防滑项的体型自适应 IK），从动捕与网络视频构建 73 小时 Unitree G1/H1-2 运动数据集，并在 G1 上实现零样本真机迁移。
- Notes: CoRL 2026（v3 发布于 2026-10-12）。报告 PhySINK 在 PHUMA Test 上跟踪成功率 79.5%（不加物理项的体型自适应 IK 为 76.2%、GMR 为 61.7%），Humanoid-X 筛选后成功率由 50.6% 提至 87.0%。配套[数据集](datasets.md#phuma)与[仓库](repos.md#phuma)。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

</details>

<details>
<summary><strong>综述</strong></summary>

### A Survey of Legged Robotics in Non-Inertial Environments: Past, Present, and Future
- Link: https://arxiv.org/abs/2604.20990
- Source: arXiv
- Date: 2026-04-22
- Authors: I-Chia Chang, Xinyan Huang, Tzu-Yuan Lin, Sangli Teng, Wenjing Li, Maani Ghaffari, Jingang Yi, Yan Gu
- Topics: legged robots / locomotion / state estimation / control / dynamic environments
- Summary: 关于腿足机器人在移动、倾斜或加速支撑面上的建模、估计与控制挑战综述。
- Notes: 是非静止地面运动方向的良好 orientation entry。

### Learning Perceptive Legged Robot Locomotion in the Real World: A Systematic Review
- Link: https://ieeexplore.ieee.org/document/11313692
- Source: IEEE Robotics & Automation Magazine
- Date: 2026-04-17
- Authors: Irfan Tito Kurniawan, Wei Zhu, Dai Owaki, Mitsuhiro Hayashibe
- Topics: perceptive locomotion / legged robots / learning / real-world deployment / review
- Summary: 学习式真实世界感知腿足运动系统综述，覆盖能力、感知融合方法和开放挑战。
- Notes: 适合用来定位新的 perception-for-locomotion 工作。

</details>

<details>
<summary><strong>综述与集合</strong></summary>

### many-quadrupeds
- Link: https://github.com/beduffy/many-quadrupeds
- Source: GitHub
- Topics: survey / collection / quadrupeds
- Summary: awesome-style 四足机器人相关资源集合。

</details>

---

<details>
<summary><strong>腿足状态估计与动力学</strong></summary>

### PRIME: Physically-consistent Robotic Inertial and Motion Estimation for Legged and Humanoid Robots
- Link: https://arxiv.org/abs/2605.17681
- Source: arXiv / RSS 2026
- Date: 2026-05-22
- Authors: Jiarong Kang, Kunzhao Ren, Linxuan Wang, Jingbo Wang, Tao Pang, Xiaobin Xiong
- Topics: legged robots / humanoid robots / state estimation / motion estimation / contact dynamics / inertial parameters
- Summary: 基于 MAP 的运动估计方法，把运动学测量和执行器命令修正为动力学一致轨迹，同时估计腿足和人形机器人的接触力与惯性参数。
- Notes: 适合继续跟踪其物理一致机器人数据重建、力/接触标注相关代码或数据释放。

</details>

---

<details>
<summary><strong>人形导航与移动操作</strong></summary>

### Workhorse: Learning Robust Whole-Body Humanoid Loco-Manipulation from Human Data
- Link: https://arxiv.org/abs/2610.09117
- Source: arXiv
- Date: 2026-10-06
- Authors: Songbo Hu, Qiayuan Liao, Yufeng Chi, Kevin Zakka, Yakun Sophia Shao, Pieter Abbeel, Koushil Sreenath
- Project: https://hybridrobotics.github.io/workhorse/
- Topics: 人形机器人 / 移动操作 / 稀疏跟踪
- Summary: 分别训练视觉规划器与全身跟踪器，两者共用人体示范中躯干、双腕和双脚的位姿。作者在 G1 真机上演示了搬箱。
- Notes: 第 IV-C.1 节说明逆运动学如何为风格奖励、回合初态和图像编辑提供姿态。[阅读笔记](notes/workhorse.md)

### OmniRetarget: Interaction-Preserving Data Generation for Humanoid Whole-Body Loco-Manipulation and Scene Interaction
- Link: https://arxiv.org/abs/2509.26633
- Source: arXiv
- Date: 2025-09-30
- Authors: Lujie Yang, Xiaoyu Huang, Zhen Wu, Angjoo Kanazawa, Pieter Abbeel, Carmelo Sferrazza, C. Karen Liu, Rocky Duan, Guanya Shi
- Project: https://omniretarget.github.io
- Dataset: https://huggingface.co/datasets/omniretarget/OmniRetarget_Dataset
- Topics: 人形机器人 / 运动学重定向 / 交互网格 / 移动操作
- Summary: 基于交互网格的运动学数据生成引擎（使用 Drake 自动微分），在碰撞、关节限位与足部接触约束下保持机器人-物体-地形空间接触关系，将动力学适配交由下游 Unitree G1 真机 RL 策略完成。
- Notes: v3 发布于 2026-06-15。报告机器人-物体与机器人-地形下游 RL 成功率分别为 82.20% 与 94.73%（GMR 为 50.83% 与 78.94%），LAFAN1 纯运动任务上 Unitree 重定向与 OmniRetarget 均为 100%。配套[数据集](datasets.md#omniretarget-dataset)。[跨论文阅读笔记](notes/dynamics-vs-kinematic-retargeting.md)。

### Anchor 1: Precise and Stable Humanoid Control for Whole-Body Manipulation
- Link: https://arxiv.org/abs/2611.00193
- Source: arXiv
- Date: 2026-10-30
- Authors: Archon Robotics
- Code: https://github.com/ArchonRobotics/anchor
- Project: https://www.archon.tech/research/anchor1
- Topics: 人形机器人 / 全身操作 / 稀疏动作跟踪 / 遥操作
- Summary: 通过标定后的稀疏人体动作目标为机器人保留关节协调自由度。控制器把跟踪误差直接送入动作解码器，将误差反馈与动作编码分开。
- Notes: 在仿真与宇树 G1 真机上评测精度、持续执行稳定性和可达性。使用稀疏指令时，无需在线进行关节空间重定向。

### Learning to Evolve: Multi-modal Interactive Fields for Robust Humanoid Navigation in Dynamic Environments
- Link: https://arxiv.org/abs/2605.21935
- Source: arXiv / RSS 2026 / project page
- Date: 2026-05-21
- Authors: Peifeng Jiang, Hong Liu, Jin Jin, Wenshuai Wang, Xia Li
- Topics: humanoid / navigation / semantic mapping / 3D Gaussian Splatting / dynamic environments / Unitree G1
- Summary: MIF 结合 semantic 3D Gaussian Splatting、memory updates 和 task-driven geometry reconstruction，用于动态室内环境中 Unitree G1 稳健导航。
- Notes: 具有真实办公室结果的 perception-aware humanoid navigation 强信号。

### SUGAR: A Scalable Human-Video-Driven Generalizable Humanoid Loco-Manipulation Learning Framework
- Link: https://arxiv.org/abs/2605.20373
- Source: arXiv / project page
- Date: 2026-05-19
- Authors: Tianshu Wu, Xiangqi Kong, Yue Chen, Qize Yu, Hang Ye, Jia Li, Yizhou Wang, Hao Dong
- Topics: humanoid / loco-manipulation / human video / imitation learning / reinforcement learning / sim-to-real
- Summary: 将非结构化人类视频转成可部署 humanoid loco-manipulation skills 的框架，包含 interaction-prior extraction、physical refinement 和 hierarchical policy learning。
- Notes: 对减少 humanoid loco-manipulation 中 reward design 与遥操作负担有参考价值。

### Learning Terrain-Aware Whole-Body Control for Perceptive Legged Loco-Manipulation
- Link: https://arxiv.org/abs/2605.31343
- Source: arXiv
- Date: 2026-05-29
- Authors: Sikai Guo, Yudong Zhong, Guoyang Zhao, Botao Dang, Zhihai Bi, Jun Ma
- Topics: 腿足移动操作 / 全身控制 / 地形感知 / 强化学习 / sim-to-real
- Summary: 提出 TA-WBC，一个面向腿足移动操作机器人的地形感知全身控制框架；它结合混合外感知编码、基于足端接触平面的末端采样，以及双策略蒸馏，在仿真和真实实验中提升复杂地形下的移动操作稳定性和可达性。
- Notes: 与腿足方向强相关，重点在地形拓扑感知、姿态/落足自适应和 legged loco-manipulation 的统一控制。

### Gaze2Act: Gaze-Conditioned Vision-Language-Action Policies for Interactive Robot Manipulation
- Link: https://arxiv.org/abs/2605.30282
- Source: arXiv
- Date: 2026-05-28
- Authors: Kuangji Zuo, Gen Li, Bofan Lyu, Yanshuo Lu, Boyu Ma, Shijia Han, Xinyu Zhou, Xichen Yuan, Chuhao Zhou, Jiaqi Bai, Geng Li, Jianfei Yang
- Topics: 人形机器人 / VLA / 人机交互 / gaze conditioning / 操作 / Unitree G1
- Summary: 用人类视线作为连续意图信号来增强 VLA 操作策略，将第一视角 gaze 映射到机器人视角，并在 Unitree G1 人形机器人上完成 7 类、16 个真实任务评测。
- Notes: 不是纯 locomotion，但对人形机器人交互与操作栈有价值；项目/GitHub 页面：https://github.com/zuo-kuangji/Gaze2Act。

### GRAIL: Generating Humanoid Loco-Manipulation from 3D Assets and Video Priors
- Link: https://arxiv.org/abs/2606.05160
- Source: arXiv
- Date: 2026-06-03
- Authors: Tianyi Xie, Haotian Zhang, Jinhyung Park, Zi Wang, Bowen Wen, Jiefeng Li, Xueting Li, Qingwei Ben, Haoyang Weng, Yufei Ye, David Minor, Tingwu Wang, Chenfanfu Jiang, Sanja Fidler, Jan Kautz, Linxi Fan, Yuke Zhu, Zhengyi Luo, Umar Iqbal, Ye Yuan
- Topics: humanoid / loco-manipulation / synthetic data / video foundation models / 3D assets / sim-to-real / Unitree G1
- Summary: 提出 GRAIL，一个全数字化数据生成流水线：组合 3D 资产、可用于仿真的场景、机器人比例角色和视频基础模型先验，恢复 metric 4D human-object interaction 轨迹，再重定向到人形机器人并训练面向操作和地形穿越的 task-general trackers；论文报告生成 20,000+ 序列，并在 Unitree G1 上实现 84% 物体抓取成功率和 90% 爬楼梯成功率。
- Notes: 项目页：https://research.nvidia.com/labs/dair/grail/。官方代码：https://github.com/NVlabs/GRAIL。它是近期 teleoperation-free 人形移动操作数据工作的强相关补充。

### Humanoid-GPT: Scaling Data and Structure for Zero-Shot Motion Tracking
- Link: https://arxiv.org/abs/2606.03985
- Source: arXiv / CVPR 2026
- Date: 2026-06-02
- Authors: Zekun Qi, Xuchuan Chen, Dairu Liu, Chenghuai Lin, Yunrui Lian, Sikai Liang, Zhikai Zhang, Yu Guan, Jilong Wang, Wenyao Zhang, Xinqiang Yu, He Wang, Li Yi
- Topics: humanoid / whole-body control / motion tracking / Transformer / large-scale motion data / zero-shot generalization
- Summary: 提出 Humanoid-GPT，一个用于全身控制的 GPT-style causal Transformer；它在 2B-frame 重定向 motion corpus 上预训练，语料结合主要 mocap 数据集和自采数据，目标是对未见动态动作和控制任务进行 zero-shot tracking。
- Notes: 已被 CVPR 2026 接收。今天快速检查中没有验证到真机细节或公开代码；建议先作为「数据规模化 / 架构」高信号条目跟踪，不把它写成部署结论。

### CoRe-MoE: Contrastive Reweighted Mixture of Experts for Multi-Terrain Humanoid Locomotion with Gait Adaptation
- Link: https://arxiv.org/abs/2606.04718
- Source: arXiv
- Date: 2026-06-03
- Authors: Kailun Huang, Zikang Xie, Yanzhe Xie, Panpan Liao, Fanghai Zhang, Yanheng Mai, Wenhao Xu, Yunheng Wang, Renjing Xu, Haohui Huang
- Topics: humanoid / reinforcement learning / mixture of experts / gait transition / terrain adaptation / Unitree G1
- Summary: 提出 CoRe-MoE，一个两阶段 RL 框架：先学习稳定的步行/跑步切换，再加入 terrain-aware mixture-of-experts 分支，并用 contrastive gating 促进专家分化和多地形适应；摘要报告了在 Unitree G1 上零样本部署于楼梯、斜坡、台阶、障碍物和户外非结构化地形。
- Notes: arXiv 摘要列出的机构包括 HKUST(GZ)、South China Agricultural University 和 Guangdong University of Technology；通讯作者为 Renjing Xu 和 Haohui Huang。

### SkillBlender: Towards Versatile Humanoid Whole-Body Loco-Manipulation via Skill Blending
- Link: https://arxiv.org/abs/2506.09366
- Source: arXiv
- Date: 2025-06-11
- Authors: Yuxuan Kuang, Haoran Geng, Amine Elhafsi, Tan-Dzung Do, Pieter Abbeel, Jitendra Malik, Marco Pavone, Yue Wang
- Topics: humanoid / loco-manipulation / skill blending / whole-body control / reinforcement learning
- Summary: 研究如何 blend 人形全身技能，使 locomotion 和 manipulation 行为能组合成更通用的移动操作策略。
- Notes: 是 residual learning、latent VLA 和 motion discovery 路线的重要对照。

### ResMimic: From General Motion Tracking to Humanoid Whole-Body Loco-Manipulation via Residual Learning
- Link: https://arxiv.org/abs/2510.05070
- Source: arXiv
- Date: 2025-10-06
- Authors: Siheng Zhao, Yanjie Ze, Yue Wang, C. Karen Liu, Pieter Abbeel, Guanya Shi, Rocky Duan
- Topics: humanoid / loco-manipulation / residual learning / motion tracking / whole-body control
- Summary: 用 residual learning 将通用人形 motion tracking 能力适配到 whole-body loco-manipulation 行为。
- Notes: 是 BeyondMimic、SkillBlender 和 ULC 等控制器设计的强对照参考。

### WholeBodyVLA: Towards Unified Latent VLA for Whole-Body Loco-Manipulation Control
- Link: https://arxiv.org/abs/2512.11047
- Source: ICLR 2026 Poster / arXiv
- Date: 2025-12-11
- Authors: Haoran Jiang, Jin Chen, Qingwen Bu, Li Chen, Modi Shi, Yanjie Zhang, Delong Li, Chuanzhe Suo, Chuang Wang, Zhihui Peng, Hongyang Li
- Topics: humanoid / VLA / latent actions / whole-body control / loco-manipulation
- Summary: 提出面向人形 whole-body loco-manipulation control 的 unified latent VLA 方向，把语言/视觉/动作抽象与 locomotion-aware manipulation 联系起来。
- Notes: 应与现有 WholeBodyVLA 仓库/资源条目关联。Best Paper: no confirmed。

### Learning a Unified Policy for Position and Force Control in Legged Loco-Manipulation
- Link: https://arxiv.org/abs/2505.20829
- Source: CoRL 2025 / arXiv
- Date: 2025-05-27
- Authors: Peiyuan Zhi, Peiyang Li, Jianqin Yin, Baoxiong Jia, Siyuan Huang
- Topics: legged loco-manipulation / position control / force control / unified policy / whole-body control
- Summary: 学习同时处理位置控制和力控制的统一策略，是接触丰富腿足移动操作的重要参考。
- Notes: 用户标注为 CoRL 2025 Best Paper；优先精读 objective structure 和真实机器人证据。

### ULC: A Unified and Fine-Grained Controller for Humanoid Loco-Manipulation
- Link: https://arxiv.org/abs/2507.06905
- Source: arXiv / in submission
- Date: 2025-07-09
- Authors: Wandong Sun, Luying Feng, Baoshi Cao, Yang Liu, Yaochu Jin, Zongwu Xie
- Topics: humanoid / loco-manipulation / unified controller / fine-grained control / whole-body control
- Summary: 提出面向人形 loco-manipulation 的统一细粒度控制器，补充 skill blending、residual learning 和 latent VLA 等路线。
- Notes: 后续重点检查 controller granularity、command/action interface 和 manipulation task suite。

### MotionDisco: Motion Discovery for Extreme Humanoid Loco-Manipulation
- Link: https://arxiv.org/abs/2606.06139
- Source: arXiv
- Date: 2026-06-04
- Authors: Ilyass Taouil, Michal Ciebelski, Shafeef Omar, Haizhou Zhao, Angela Dai, Aaron M. Johnson, Majid Khadiv
- Topics: humanoid / loco-manipulation / motion discovery / LLM-guided search / kinodynamic optimization / reinforcement learning
- Summary: 通过 LLM 引导的进化搜索、kinodynamic 轨迹优化、剪枝和 RL tracking policies，从零发现接触丰富、长时域的人形移动操作动作。
- Notes: 这是不主要依赖遥操作或人体动作重定向的自动技能发现路线，值得重点跟踪。

</details>

---

<details>
<summary><strong>轮足与可变形机器人</strong></summary>

### WiXus: A Wheeled-Legged Robot with Wire-Driven Environmental Utilizing to Integrate Mobility and Manipulation
- Link: https://arxiv.org/abs/2605.20932
- Source: arXiv / ICRA 2026 / project page
- Date: 2026-05-20
- Authors: Shintaro Inoue, Kento Kawaharazuka, Temma Suzuki, Sota Yuzaki, Kei Okada
- Topics: wheeled-legged robot / mobility / manipulation / environmental wire actuation / hardware system
- Summary: 使用环境钢索锚定的轮足硬件系统，让腿同时支持移动、操作和工具使用角色。
- Notes: JSK 网络中值得关注的 mobility-manipulation integration 信号。

### MUJICA: Multi-skill Unified Joint Integration of Control Architecture for Wheeled-Legged Robots
- Link: https://arxiv.org/abs/2605.13058
- Source: arXiv
- Date: 2026-05-13
- Authors: Yuqi Li, Peng Zhai, Yueqi Zhang, Xiaoyi Wei, Quancheng Qian, Zhengxu He, Qianxiang Yu, Lihua Zhang
- Topics: wheeled-legged robots / reinforcement learning / multi-skill control / proprioceptive control / sim-to-real
- Summary: 面向轮足机器人的统一多技能控制架构，目标是在 Unitree Go2-W 等平台上整合多种运动技能。
- Notes: 是轮足机器人统一多技能控制的实用参考；已纳入用户指定的 multi-skill reading cluster。

### X2-N: A Transformable Wheel-legged Humanoid Robot with Dual-mode Locomotion and Manipulation
- Link: https://arxiv.org/abs/2604.21541
- Source: arXiv
- Date: 2026-04-28
- Authors: Shengjie Wang, Hui Zhang, Zixuan Wu, Wenhao Yu, Guifeng Yuan, Guohui Tian, Wenhao Zhang, Junyao Gao, Weijia Liu, Zhennan Tang, Jing Peng, Weixia Liu, Wensheng Zhang, Qiang Huang
- Topics: humanoid / wheeled-legged robot / transformable robot / whole-body control / reinforcement learning / manipulation
- Summary: 可在人形与轮足模式之间切换的高自由度机器人，使用 RL 全身控制实现混合移动和操作。
- Notes: 双模式人形移动方向的有用硬件系统参考。

</details>

---

<details>
<summary><strong>2026 年 7 月日报新增论文</strong></summary>

### Athena-WBC: Capability-Aligned Policy Experts for Long-Tail Humanoid Whole-Body Control
- 链接: https://arxiv.org/abs/2607.04837
- 来源: arXiv
- 日期: 2026-07-06；v2 2026-07-07
- 作者: Yuan Jiang, Ningyuan Zhang, Xicun Yang, Yuzhi Jiang, Jie Chen
- 主题: 人形机器人、全身控制、动作跟踪、teacher-student 蒸馏、策略专家、强化学习
- 摘要: Athena-WBC 面向全尺寸人形机器人动作跟踪中的长尾失败问题：先把困难动作路由给能力对齐的 dynamic / balance 专家，再把 privileged teachers 蒸馏成一个可部署控制器，并用 RL 微调。
- 备注: 对人形 motion prior / 全身控制跟踪管线是高信号条目，因为它强调失败不只是数据曝光不足，也来自训练 recipe 与实际诱导能力之间的错配。

### Calf-Integrated Arms for Bimanual Quadruped Loco-Manipulation
- 链接: https://arxiv.org/abs/2607.06186
- 来源: arXiv
- 日期: 2026-07-07
- 作者: Yan Pan, Yuanchuan Ren, Chipui Chan, Jingcheng Sun, Chengxu Zhou
- 主题: 四足机器人、移动操作、机器人构型设计、双手操作、VLM 技能编排、Unitree Go2
- 摘要: 该论文在 Unitree Go2 的两个前小腿上各集成一个带直线滑轨、两个转动关节和夹爪的机械臂，使机器人能四足着地完成地面高度双手操作，并用 VLM 在技能边界选择预定义技能。
- 备注: 摘要中的验证目前是仿真，但这种构型是 trunk-mounted arm 和 leg-as-manipulator 方案之外的一个有辨识度方向。

### WristMimic: Full-Body Humanoid Control with Wrist-Guided Manipulation
- 链接: https://arxiv.org/abs/2607.06438
- 来源: arXiv；ECCV 2026 接收
- 日期: 2026-07-07
- 作者: Wongyun Yu, Youngwoon Kim, Minsu Cho
- 主题: 人形机器人、全身控制、人类-物体交互、重定向、操作、接触丰富控制
- 摘要: WristMimic 在重定向人类物体交互演示时，只对无接触的身体与腕部做运动学跟踪，让手指通过物体跟踪和接触结果学习抓取 / 操作，从而支持跨手部构型的 finger-agnostic 迁移。
- 备注: 更偏人形全身操作与动作重定向，不是纯 locomotion，但对 full-body interaction 很有参考价值。

### Human Motion Priors for Scalable Robot Learning Across Morphologies
- 链接: https://arxiv.org/abs/2606.30290
- 来源: arXiv
- 日期: 2026-06-29
- 作者: Guillaume Sartoretti 等
- 主题: 跨形态重定向、机器人学习、四足、六足、四足机械臂、privileged RL、行为先验、遥操作、文本条件运动
- 摘要: X-Morph 将人类运动转化为非人形腿足机器人的可部署运动和移动操作策略：先把人类动作重定向为机器人参考轨迹，再用 privileged RL 跟踪，并蒸馏为因果学生策略。
- 备注: 该工作直接面向非人形腿足机器人运动数据稀缺问题，也与 ABot-C0 的四足运动语料方向互补。

### Semi-Modular Wheel-Legged Quadruped With Agile Bimanual Capability
- 链接: https://arxiv.org/abs/2606.30243
- 来源: arXiv
- 日期: 2026-06-29；v2 2026-07-07
- 作者: Luca Rossini, Arturo Laurenzi, Francesco Ruscelli, Yifang Zhang, Jingcheng Jiang, Giovanbattista Gravina, Lorenzo Baccelliere, Corrado Burchielli, Stefano Cordasco, Luca Muratore, Nikos Tsagarakis
- 主题: 轮腿四足、移动操作、双臂操作、机器人设计、全身控制、强化学习
- 摘要: KYON 是一个半模块化轮腿四足平台，具有可重构下肢和双臂上身；通过基座内置驱动、传动机构、全身控制和 RL 策略，展示动态运动与操作实验。
- 备注: v2 于 2026-07-07 更新；它更像一个高信号硬件形态更新，而不是纯学习方法。

### Immersive Social Interaction with VR and LLM-Assisted Humanoids
- Link: https://arxiv.org/abs/2607.07430
- Source: arXiv
- Date: 2026-07-08
- Authors: Niraj Pudasaini, Geeta Chandra Raju Bethala, Pranav Doma, Anthony Tzes, Yi Fang
- Topics: humanoid / teleoperation / VR / LLM-assisted control / locomotion commands / data collection
- Summary: 描述了基于 Apple Vision Pro 的 Unitree H1 遥操作系统，结合语音控制行走、VR 操作重定向、灵巧手控制和双向社交交互。
- Notes: 新手用户评估中，物体操作成功率为 80%，社交传方块任务成功率为 70%；系统记录的多模态日志被定位为后续模仿学习数据。

### Behavior Foundations for Quadruped Robots: ABot-C0 Technical Report
- Link: https://arxiv.org/abs/2607.07370
- Source: arXiv
- Date: 2026-07-07
- Authors: Xufeng Zhao, Fuzhi Yang, Jianhui Chen, Li Gao, Zhang Meng, Jie Gao, Yao Zheng, Congyang Zhao, Tianxiong Lv, Menglin Yang, Minqi Gu, Yaru Zhao, Wenyu Liu, Honglin Han, Shihui Su, Zixiao Tang, Liu Liu, Mu Xu, Yang Cai, Wenbin Tang
- Topics: quadruped / motion tracking / locomotion / scene interaction / foundation policy / data scaling / deployment
- Summary: 提出 ABot-C0，一个四足机器人 behavior-foundation 系统，围绕多源运动数据管线、flow-matching 通用运动策略、privileged-to-perceptive locomotion，以及统一真实部署栈构建。
- Notes: 摘要称包含 16,074 段物理可行动作片段，项目页尚待发布；后续应继续跟踪代码/数据释放。

### ContactMimic: Humanoid Object Interaction via Contact Control
- Link: https://arxiv.org/abs/2607.08742
- Source: arXiv / project page
- Date: 2026-07-09
- Authors: Xinyao Li, Xialin He, Runpei Dong, Saurabh Gupta
- Topics: humanoid / loco-manipulation / contact control / motion tracking / sim-to-real
- Summary: 在人形机器人 keypoint tracking 中加入显式 body-part 级二值接触指令，使策略在物体交互中能按需产生或抑制物理接触；包含 10 类动作仿真实验与 5 类动作真实验证。
- Notes: 项目页：https://lixinyao11.github.io/contactmimic-page/。它偏 humanoid full-body control / loco-manipulation，但对 Unitree G1 上的真实接触条件交互有跟踪价值。

### Physics-Guided Biomechanical Gait Adaptation for Humanoid Locomotion on Extreme Sloped Terrains
- Link: https://arxiv.org/abs/2607.07830
- Source: arXiv
- Date: 2026-07-08
- Authors: Xuanyu Chen, Mohan Liu, Dengchen Mei, Zhihao Gu, Haitian Zhang, Kaimin Mao, Haiyue Zhu, Shijun Yan, Lin Wang
- Topics: humanoid / locomotion / slope traversal / reinforcement learning / sim-to-real / proprioception
- Summary: 提出 HumoSlope，两阶段 physics-guided 人形机器人运动框架，结合 slope-adaptive ZMP regularizer 与 biomechanical gait adapter；报告了仅靠本体感知在户外草坡上盲行通过最高 62.7% / 32.1 度坡地。
- Notes: 对鲁棒人形 terrain adaptation 很有价值，因为它针对的是连续陡坡上的持续重力偏置，而不是平地或离散障碍。

### ARDY: Autoregressive Diffusion with Hybrid Representation for Interactive Human Motion Generation
- Link: https://arxiv.org/abs/2607.08741
- Source: arXiv / SIGGRAPH 2026 / project page
- Date: 2026-07-09
- Authors: Kaifeng Zhao, Mathis Petrovich, Haotian Zhang, Tingwu Wang, Siyu Tang, Davis Rempe
- Topics: humanoid / human motion generation / interactive locomotion control / diffusion / text-conditioned control
- Summary: 提出流式自回归扩散框架，用于实时、可控的 3D 人体运动生成，支持在线文本提示、运动学约束、路径跟随，以及通过鼠标键盘进行交互式 locomotion 控制。
- Notes: 项目页与计划发布代码/模型：https://research.nvidia.com/labs/sil/projects/ardy/。它不是机器人控制论文，但对人形机器人运动数据生成与交互式策略条件输入有参考价值。

### GIRAF: Towards Generalizable Human Interactions with Articulated Objects
- Link: https://arxiv.org/abs/2607.07880
- Source: arXiv / CVPR 2026 HuMoGen Workshop
- Date: 2026-07-08
- Authors: Xiaohan Zhang, Sebastian Starke, Alexander Winkler, Federica Bogo, Samir Aroudj, Yuting Ye
- Topics: embodied AI / locomotion-to-manipulation transitions / full-body motion generation / articulated objects / contact
- Summary: 提出面向 articulated objects 的文本条件扩散模型，重点生成从接近移动到手-物接触、物体关节运动的全身交互，并强调对未见物体位置和形状的泛化。
- Notes: 不是腿足机器人部署结果，但适合作为人形 loco-manipulation、接触丰富全身行为合成方向的数据/模型信号。

### HEFT: Heavy-Payload Full-size Humanoid Teleoperation with Privileged Motion Guidance and Windowed Payload Curriculum
- Link: https://arxiv.org/abs/2607.02332
- Source: arXiv / project page
- Date: 2026-07-02
- Authors: Chenxin Liu, Qingzhou Lu, Guangxiao Yang, Xuanyang Shi, Chenghan Yang, Yanjiang Guo, Jianyu Chen
- Topics: humanoid / whole-body teleoperation / motion tracking / payload-aware locomotion / reinforcement learning
- Summary: 提出 HEFT，全尺寸人形机器人遥操作框架：部署策略输入嘈杂 VR 参考，训练时用重建后的物理合理动作做 privileged guidance，并用 Windowed Payload Curriculum 学习不同动作片段对应的重载鲁棒性；在 175 cm、65 kg 的 L7 人形机器人上验证转身、前进/后退、下蹲与最高 24 kg 双手负载。
- Notes: 项目页：https://heft.axell.top/。arXiv HTML 标注作者机构为清华大学、RobotEra、上海期智研究院。

### CLAP: Direct VLM-to-VLA Adaptation via Language-Action Grounding
- 链接: https://arxiv.org/abs/2607.08974
- 来源: arXiv / 项目页
- 日期: 2026-07-09
- 作者: Yuri Ishitoya, Jeremy Siburian, Masashi Hamaya, Kuniaki Saito, Cristian C. Beltran-Hernandez, Mai Nishimura
- 主题: vision-language-action models / robot learning / language-action grounding / compact VLA
- 摘要: 提出 CLAP（Causal Language-Action Prediction），在数值动作序列前加入自然语言动作描述，让预训练 VLM 在尽量少改架构的情况下适配成 VLA；单 epoch 微调在 LIBERO 达到 90.8%，并计划开放 0.8B、2B、4B 多尺度权重。
- 备注: 这是 manipulation/VLA 方向，不是腿足专用；但可作为未来人形移动操作 pipeline 的紧凑 VLA 相邻信号继续跟踪。

### Differential Analysis of Multispectral Images for Terrain Identification
- 链接: https://arxiv.org/abs/2607.09319
- 来源: arXiv
- 日期: 2026-07-10
- 作者: Omar Kashmar, Hemendra Arya, Fulvio Mastrogiovanni
- 主题: 地形感知 / 多光谱传感 / 自主导航 / 边缘部署
- 摘要: 提出 DRIFT，一个轻量多光谱地形识别框架，结合原始光谱 band、对光照更鲁棒的 band-ratio 特征和 differential fusion；在 oil-on-soil UAV 多光谱数据和受控 water-on-grass 实验中，相比强基线在光照、材料歧义和噪声下更稳。
- 备注: 它本身不是腿足机器人论文，但对光照/材料变化鲁棒的地形理解，对户外四足和人形导航栈有潜在价值。

### Robust bipedal locomotion on flowable slopes via foot-driven terrain manipulation
- 链接: https://arxiv.org/abs/2607.11855
- 来源: arXiv
- 日期: 2026-07-13
- 作者: Deniz Kerimoglu, Junnosuke Kamohara, Jiyeon Maeng, Ziwon Yoon, Seth Hutchinson, Ye Zhao, Daniel I. Goldman
- 主题: bipedal locomotion / granular terrain / terradynamics / foot morphology / terrain manipulation
- 摘要: 研究双足机器人在颗粒坡面等 flowable terrain 上的运动，用带 cleated feet 的小型 robophysical biped 做系统实验，发现中等 cleat spacing 可以调节基质应力并改善坡面行走，而过稀或过密都会导致性能下降甚至失败。
- 备注: 对户外可变形地形上的腿足机器人很相关；关键启发是 foot design 和 terrain response control 可以成为主动 locomotion mechanism，而不只是鲁棒控制要抵消的误差源。

### SKooP: Symmetric Koopman Predictions for Faster and More Generalizable Legged Robot Locomotion with Reinforcement Learning
- 链接: https://arxiv.org/abs/2607.11624
- 来源: arXiv
- 日期: 2026-07-13
- 作者: Evelyn D'Elia, Weishu Zhan, Giulio Turrisi, Giulio Romualdi, Giuseppe L'Erario, Raffaello Camoriano, Wei Pan, Daniele Pucci
- 主题: legged locomotion / reinforcement learning / symmetry / Koopman models / sample efficiency / sim-to-real transfer
- 摘要: 提出 SKooP，在训练 locomotion policy 的同时学习 Koopman dynamics model，把 Koopman predictions 作为 critic 的 privileged observations，并在 actor、critic、encoder、decoder 中加入 group symmetries，以得到更等变、更容易学习和迁移的腿足 RL 策略。
- 备注: 如果后续 artifact 或 benchmark 细节足够完整，适合进入长期论文列表；也和 iit-DLSLab 一类关注 sample-efficient / transferable locomotion learning 的工作形成连接。

### TAC-LOCO: Unified Whole-Body Control for Quadrupedal TACtile-Informed LOCO-Manipulation
- 链接: https://arxiv.org/abs/2607.10132
- 来源: arXiv
- 日期: 2026-07-11
- 作者: Muqun Hu, Yuhao Zhou, Kabir Ray Malik, Chi Lin, Won Suk Lee, Yu She, Yan Gu
- 主题: quadruped / loco-manipulation / tactile sensing / whole-body control / reinforcement learning / sim-to-real
- 摘要: 提出 TAC-LOCO，一个触觉增强的统一 RL 控制器；它把 tactile array latent features 和 proprioception 融合起来，同时控制 Unitree Go2、机械臂和夹爪，在外力变化的动态移动操作任务中调节身体、末端和抓取稳定性。
- 备注: 论文报告了在 Unitree Go2 + WidowX 250 + tactile gripper 上的 zero-shot hardware deployment，并在 load changes / sudden release 场景下降低抓取力、提升物体稳定性。

### GaitSpan：从行走生长出人形机器人的跑步能力
- 链接：https://arxiv.org/abs/2607.12114
- 来源：arXiv
- 日期：2026-07-13
- 作者：Kwan-Yee Lin、Zilin Wang、Janelle J. Liu、Stella X. Yu
- 主题：人形机器人运动 / 强化学习 / 步态转换 / 仿真到现实
- 摘要：GaitSpan 复用冻结的行走策略结构，通过组合学习得到的内部节律、塑造适合高速运动的动态步幅并加入残差修正，将预训练行走策略扩展为连续速度范围内的行走、慢跑和跑步式运动；作者还报告了跨形态迁移，以及在未见过的仿真和真实地形上的零样本部署。
- 备注：项目页：https://gaitspan2026.github.io/。检查时项目页的代码按钮指向 https://github.com/LeCAR-Lab/GaitSpan/，但该仓库当时尚无法公开访问。

### Agile perceptive multi-skill locomotion for quadrupedal robots in the wild
- 链接: https://arxiv.org/abs/2607.13579
- 来源: Science Robotics / arXiv
- 日期: 2026-07-15
- 作者: Jun-Gill Kang, Jaehyun Park, Tae-Gyu Song, Joon-Ha Kim, Seungwoo Hong, Hae-Won Park
- 主题: 四足机器人 / 感知运动 / 强化学习 / 步态切换 / sim-to-real
- 摘要: APT-RL 先用 18 万条轨迹优化样本预训练基于 Transformer 的潜在运动技能，再通过强化学习适配复杂地形并蒸馏感知模块，最终得到一个可在楼梯、障碍杆、踏脚石、沟隙、林地倒木等场景中自主选择和切换步态的机载策略。
- 备注: 论文于 2026-07-15 发表于 Science Robotics。项目报告机器人跨越 60 cm 台阶时达到 4.25 m/s、下落穿越三级台阶时瞬时峰值达到 6 m/s，并仅依赖机载感知与计算完成 1.1 km 城市场景和 0.34 km 林地路线。项目页: https://skillquadsr.github.io/。核验时未看到公开代码链接。

### EgoHTR: Egocentric 4D Demonstrations of Human Terrain Traversal
- 链接: https://arxiv.org/abs/2607.13472
- 来源: arXiv
- 日期: 2026-07-15
- 作者: Alex Brandes, Haig Conti Georges Sajelian, Manthan Patel, Dominik Hollidt, Chenhao Li, Matthias Heyrman, Oliver Hausdoerfer, Manuel Kaufmann, Xi Wang, Jonas Frey, Angela P. Schoellig, Christian Holz, Marc Pollefeys, Marco Hutter
- 主题: 人形机器人 / 地形穿越 / 人体动作数据集 / 4D 重建 / 模仿学习
- 摘要: EgoHTR 提出场景对齐的第一视角重建流程与数据集，包含 55 段人类复杂地形穿越序列和超过 15 万帧数据，把具有环境上下文的人体动作采集连接到感知运动策略，并在 Unitree G1 上部署重建参考动作。
- 备注: 项目页: https://egohtr.github.io/。论文称重建流程已开源且支持社区扩展，但今日检查到的公开项目站仓库主要暴露网站资源，尚未看到单独、文档完整的代码或数据发布；建议后续复查发布状态。

### Learning Agile Navigation in Crowded Environments for Quadruped Robots
- 链接: https://arxiv.org/abs/2607.15036
- 来源: arXiv
- 日期: 2026-07-16
- 作者: Shuyu Wu, Zeyu Liu, Tianbao Zhang, Fanxing Li, Fangyu Sun, Mingkang Xiong, Wei Xi, Wenxian Yu, Danping Zou
- 主题: 四足机器人 / 人群导航 / 强化学习 / 速度障碍 / LiDAR / sim-to-real
- 摘要: VOP-Nav 用局部多帧 LiDAR 预测由速度障碍理论导出的安全速度区域，在推理时把该预测输入端到端导航策略，并在训练时将其作为奖励信号，全程不依赖显式行人检测、跟踪或全局建图。
- 备注: 方法在 Isaac Gym 中评测，并部署到 Unitree Go2，在室内和户外动态人群中验证。今日核验时未找到官方代码仓库。

### Safe Execution of RL Policies Via Acceleration-Based CBF-QP Constraint Enforcement for Real-World Robotic Deployments
- 链接: https://arxiv.org/abs/2607.14488
- 来源: IROS 2026 / arXiv
- 日期: 2026-07-16
- 作者: Bastien Muraccioli, Alice Cariou, Pierre-Alexandre Leziart, Mathieu Celerier, Arnaud Demont, Gentiane Venture, Mehdi Benallegue
- 主题: 人形机器人 / 安全强化学习 / 控制障碍函数 / 二次规划 / 运行时安全 / 全身控制
- 摘要: Acc-CBF-QP 在不修改或重新训练原策略的前提下，于加速度级过滤 RL 策略，在统一 QP 中执行关节位置、速度、力矩与碰撞约束，并通过力矩任务或前向动力学任务控制安全修正对原策略指令的偏离。
- 备注: 论文被 IROS 2026 接收，在 19-DoF Unitree H1 和 7-DoF Kinova Gen3 上完成仿真与真机验证。项目报告 H1 真机约束违规频率由每秒 10.04 次降至 0.80 次，降低 92%。项目页: https://safe-rl-qp.github.io/。

### Scaling Behavior Foundation Model for Humanoid Robots
- 链接: https://arxiv.org/abs/2607.15163
- 来源: arXiv
- 日期: 2026-07-16
- 作者: Weishuai Zeng, Kangning Yin, Xiaojie Niu, Shunlin Lu, Weixiang Zhong, Jiahe Chen, Feiyu Jia, Xiao Chen, Zirui Wang, Furui Xu, Ming Zhou, Kailin Li, Weinan Zhang, He Wang, Li Yi, Dahua Lin, Jiangmiao Pang, Jingbo Wang
- 主题: 人形机器人 / 行为基础模型 / 动作跟踪 / 强化学习 / Transformer / scaling
- 摘要: ScaleBFM 协同全局坐标系全身动作跟踪、on-policy rollout 宽度与深度的均衡扩展、异构参考动作多样性以及可扩展 Humanoid Transformer，以提升可复用人形行为在仿真和真机中的学习效果与泛化能力。
- 备注: 项目汇集了超过 1.02 亿帧、50 FPS 的人体动作数据，并报告相对现有人形控制器，测试集 MPKPE 在局部模式降低超过 10%、全局模式降低 82%。项目页: https://scalebfm.github.io/。官方仓库当前仅有分阶段发布说明，预计到 2026-07-26 才会提供大部分重定向、训练和部署代码，因此今日不将其计为成熟仓库: https://github.com/zengweishuai/ScaleBFM。

### Semantic Audio-driven Understanding for Dynamic Humanoid Whole Body Control
- 链接: https://arxiv.org/abs/2607.14182
- 来源: RoboCup Symposium 2026 / arXiv
- 日期: 2026-07-15
- 作者: J. M. A. Marcelo, M. Brienza, E. Bugli, L. Comito, D. Nardi, D. D. Bloisi, V. Suriani
- 主题: 人形机器人 / 全身控制 / 强化学习 / 音频语义落地 / 技能编排 / sim-to-real
- 摘要: 系统把连续音频分流为音乐或语音：音乐通过音频指纹和语义嵌入完成曲目识别与时间对齐，语音则映射到离散的模仿学习技能库，随后通过统一接口在强化学习控制管线中调度对应全身策略。
- 备注: 论文被第 29 届 RoboCup International Symposium 接收，并在仿真和 Unitree G1 真机上验证。其主要贡献是基于现有多策略控制栈的语义技能选择与编排，而不是新的底层运动学习器。项目页: https://lab-rococo-sapienza.github.io/semantic-WBC/。

### Vision-Based Dribbling for Humanoid Soccer via Privileged Representation Learning
- 链接: https://arxiv.org/abs/2607.12702
- 来源: arXiv
- 日期: 2026-07-14
- 作者: Flavio Maiorana, Valerio Spagnoli, Eugenio Bugli, Flavio Volpi, Daniele Affinita, Vincenzo Suriani, Daniele Nardi, Luca Iocchi
- 主题: 人形机器人 / 移动操作 / 机器人足球 / 强化学习 / 深度感知 / 特权学习
- 摘要: 该方法通过任务专用投影层把时序深度编码器嵌入强化学习策略，使仿真中的 Booster T1 无需显式场景状态估计，即可直接根据深度观测向目标运球，并对障碍物或主动对手作出反应。
- 备注: 论文报告常规目标运球成功率 100%、单个静态障碍场景 96%、面对主动抢球对手 46%。结果仅来自仿真；实验室关联的 `learning-to-dribble` 仓库目前只有 README 和许可证，没有实现代码。

### “QuadBoat”的设计与控制：用于溺水救援的四足构型水面载具
- 链接：https://arxiv.org/abs/2607.13633
- 来源：arXiv
- 日期：2026-07-15
- 作者：Lianxin Zhang, Yihan Huang, Huihuan Qian
- 主题：四足形态 / 无人水面载具 / 救援机器人 / 模型预测控制 / 视觉跟踪
- 摘要：提出可主动调节姿态的四足构型水面载具，以逆运动学和级联 MPC-PID 控制实现敏捷水面运动、视觉目标跟踪与物体回收。
- 备注：它与传统腿足运动相邻而非完全相同——四足结构被用作可重构多船体水面平台——但对救援机器人的形态与控制设计仍是有价值的信号。

### PAKE：使用部分运动学嵌入学习全身移动操作
- 链接：https://arxiv.org/abs/2607.11041
- 来源：arXiv
- 日期：2026-07-13
- 作者：Zhengmao He, Moonkyu Jung, Hyeongjun Kim, Jiseong Lee, Hui Zhang, Jemin Hwangbo, Jie Song
- 主题：四足 / 移动操作 / 全身控制 / 强化学习 / 归一化流 / 仿真到现实
- 摘要：提出分层框架，用运动学归一化流编码冗余的躯干与机械臂逆运动学解，高层策略在潜在空间中选择部分参考动作，低层策略再将其转换为动力学可行的全身指令。
- 备注：在搭载六自由度机械臂的四足机器人上评估；论文报告了 8 类任务共 24 个硬件回合，包括拉车、扫地、插充电器和挂衣架，末端位置误差为 4.5 cm、姿态误差为 0.14 rad。

### Stop to Decide：面向无地图四足巡检的延迟感知本体导航原语
- 链接：https://arxiv.org/abs/2607.11204
- 来源：arXiv
- 日期：2026-07-13
- 作者：Hanting Suo, Haonan Yan, Liang Wang, Aiguo Song
- 主题：四足 / 巡检 / 本体感知导航 / 延迟感知控制 / 楼梯穿越 / 无地图自主
- 摘要：构建完全机载、无地图且不依赖学习的 Unitree Go2 巡检栈；当共享 Jetson Orin 算力使导航循环降至约 15 Hz 时，“攀爬—停稳—判断”原语仍能可靠工作。
- 备注：在所测试的短顶平台楼梯上，停稳协议将汇总冲出顶部次数从 22/45 降至 1/45，完整系统以 18/20 的成功率完成巡检路线；结果仅覆盖一种路线几何、平台和操作员。

### Handroid：连接灵巧手与人形机器人
- 链接：https://arxiv.org/abs/2607.16187
- 来源：arXiv
- 日期：2026-07-17
- 作者：Ruogu Li, Chenyang Ma, Sikai Li, Zhenyu Wei, Yunchao Yao, Haochen Shi, C. Karen Liu, Shuran Song, Mingyu Ding
- 主题：人形机器人 / 灵巧手 / 可重构机器人 / 强化学习 / 运动控制 / 操作
- 摘要：Handroid 将同一个 27 自由度机电平台复用为 20 自由度仿人灵巧手或具有 12 自由度下肢的桌面人形，并提供统一控制与学习接口，覆盖遥操作、灵巧操作、强化学习行走、步态生成和动作编排。
- 备注：平台高 0.33 米、重 2.05 千克，已验证真实操作、行走和全身动作，以及“形态重构—行走—对接 Franka 机械臂—灵巧抓取放置”的长时程任务。论文称平台将开源；项目页：https://handroid.org/。

### RAVEN：面向鲁棒人形导航、结合无碰撞 MPC 的强化学习自适应可见图规划
- 链接：https://arxiv.org/abs/2607.15701
- 来源：arXiv
- 日期：2026-07-17
- 作者：Ruochen Hou, Shiqi Wang, Beom Jun Kim, Hanzhang Fang, Mehak Singal, Dennis W. Hong
- 主题：人形机器人 / 导航 / 强化学习 / 可见图 / 模型预测控制 / 避碰
- 摘要：RAVEN 使用强化学习元策略自适应调整障碍膨胀与可见图规划器的几何构造，再由无碰撞 MPC 和学习型运动控制器执行，从而在延迟、观测噪声和跟踪不确定性下保留可解释的长时程人形导航。
- 备注：论文与人工调参的可见图 MPC、纯强化学习导航进行比较，报告了更小的障碍附近过冲、更强的狭窄通道鲁棒性，以及噪声和延迟下更可靠的导航；文中展示了 Booster T1 双足机器人在半尺寸 RoboCup 场地上的部署。今天未找到官方代码仓库。

### 超越 Transformer：用于开放词汇目标导航的线性注意力策略
- 链接：https://arxiv.org/abs/2607.18794
- 来源：arXiv
- 日期：2026-07-21
- 作者：Jiahong Zhang, Yifan Lin, Yandong Zhang, Sijun Shen, Kexin Wang, Yuqi Pan, Hongjuan Pei, Wei Wang, Guoqi Li
- 主题：四足机器人 / 开放词汇导航 / 线性注意力 / 机器人学习 / 仿真到现实
- 摘要：LANav 把线性注意力策略骨干用作结构化递归状态更新，并提出加权状态扩展线性注意力，以在部分可观测环境中保留有用历史信息。
- 备注：论文报告 HM3D-OVON 宏平均成功率 36.4%，比匹配的 Transformer 基线高 6.3 个百分点；迁移测试覆盖 HSSD，真实部署在 Unitree Go2 上进行 50 次试验，报告成功率 82%。

### Koopman DCM：作为腿足机器人平衡数据驱动表示的不稳定特征函数
- 链接：https://arxiv.org/abs/2607.18760
- 来源：arXiv
- 日期：2026-07-21
- 作者：Stéphane Caron
- 主题：腿足机器人 / 双足平衡 / Koopman 算子 / 发散运动分量 / 模型预测控制
- 摘要：论文将发散运动分量重新解释为不稳定 Koopman 特征函数，并直接从闭环测量—动作数据学习该表示，不再把它限制在线性倒立摆模型中。
- 备注：训练使用一小时真实机器人数据；学习到的 DCM 在真实双足机器人上改善参考步态跟踪，并在仿真人形实验中作为 MPC 的硬状态可行性约束。论文称将在同行评审后开源配套代码，因此目前尚无代码。

### Extreme-RGMT：面向稳健通用人形控制的高动态技能持续学习
- 链接：https://arxiv.org/abs/2607.20110
- 来源：arXiv
- 日期：2026-07-22
- 作者：Yubiao Ma, Han Yu, Kai Guo, Changtai Lv, Zhengquan Mao, Boyang Xing, Xuemei Ren, Dongdong Zheng
- 主题：人形机器人 / 全身动作跟踪 / 持续学习 / 高动态技能 / 遥操作
- 摘要：一个两阶段框架，先训练通用动作跟踪策略，再在约束已掌握动作策略漂移的同时学习困难高动态技能。
- 备注：方法结合难度感知采样与优势优先轨迹重采样，聚焦稀疏的关键动作片段；论文及项目页展示 Unitree G1 侧空翻、后空翻、鲤鱼打挺等动作，以及基于惯性动捕的在线跟踪。本次未核验到训练代码。

### PGTT：用于感知型腿足运动的相位引导地形穿越
- 链接：https://arxiv.org/abs/2510.18348
- 来源：arXiv / IROS 2026
- 日期：2026-07-22
- 作者：Alexandros Ntagkas, Chairi Kiourt, Konstantinos Chatzilygeroudis
- 主题：四足机器人 / 感知运动 / 强化学习 / 地形适应 / 仿真到现实
- 摘要：一种感知深度强化学习运动方法，通过基于样条的奖励塑形编码各腿相位，同时保留直接关节空间动作，降低对形态特定振荡器或 IK 动作先验的依赖。
- 备注：这是 2025 年预印本的 v2 更新，现已标注被 IROS 2026 接收。论文报告其在受推扰动和离散障碍上的成功率优于所比较基线，并以 LiDAR 高程图管线完成 Unitree Go2 实机验证，还用相同超参数进行了初步 ANYmal-C 迁移。

### 人形机器人通用动作跟踪中，什么真正重要？一项实证研究
- 链接：https://arxiv.org/abs/2607.19903
- 来源：arXiv
- 日期：2026-07-22
- 作者：Fabio Amadio, Enrico Mingo Hoffman
- 主题：人形机器人 / 全身动作跟踪 / 模仿学习 / 仿真到现实 / Unitree G1
- 摘要：一项受控实证研究，在开源 YAHMP 框架中比较动作指令表示、观测历史、动作表示、执行器配置、手部受力随机化和训练方法等通用人形动作跟踪设计因素。
- 备注：作者在同一重定向动作集上与 TWIST2 基线比较，并将策略零样本部署到真实 Unitree G1，展示多样动作跟踪、受扰恢复和用力交互。

</details>

<details>
<summary><strong>2026 年 10 月日报新增论文</strong></summary>

### PRISM: Learning Realistic Depth via Physics-Grounded Noise Disentanglement with Semantic-Geometric Collaboration
- 链接：https://proceedings.mlr.press/v306/liang26n.html
- 来源：ICML 2026
- 日期：2026-07（ICML 正式发表）；2026-10-21（arXiv 上线）
- 作者：Xiujian Liang, Jiacheng Liu, Mingyang Sun, Qichen He, Anda Cheng, Cewu Lu, Jianhua Sun
- 主题：深度感知 / 传感器噪声 / 仿真到真机 / 感知 / 机器人学习
- 摘要：将真实深度损坏拆分为“测量失效”和“测量不准确”，再结合物理驱动噪声生成与语义-几何先验，使仿真深度数据更接近真实传感器。
- 备注：已于 2026 年 7 月正式发表于第 43 届 ICML 论文集（PMLR 306）；上述 2026-10-21 是后续 arXiv 版本上线日期（2610.29432），并非会议出版日期。论文报告真实机器人下游任务平均成功率 92.1%。对 D435i 的无效区域和边缘损坏尤其有参考价值，因为它把“缺测”和“有值但错误”明确分开建模。

### A2I-Calib++: A Kinematics-Driven Anti-noise Active Calibration Framework for Whole-Body Multi-IMU Systems on Legged Robots
- 链接：https://arxiv.org/abs/2610.29438
- 来源：arXiv
- 日期：2026-10-21
- 作者：Fangyu Jiang, Chaoran Xiong, Kehui Ma, Zhen Sun, Zeyu Zhang, Ling Pei
- 主题：腿足机器人 / 多 IMU 标定 / 主动激励 / 本体感知 / 状态估计
- 摘要：结合运动学驱动的主动激励、抗噪轨迹设计与接触约束虚拟 IMU 融合，同时估计时间偏移、IMU 外参与惯性偏置。
- 备注：仿真和真实四足机器人实验均报告了更高的标定精度、噪声鲁棒性和本体里程计表现。本次核验未发现 A2I-Calib++ 的正式会议或期刊信息；其前作 A2I-Calib 已被 IROS 2025 接收。

### RangeNav: Task-Aligned LiDAR Range-Image Pretraining for Robot Navigation
- 链接：https://arxiv.org/abs/2610.29845
- 来源：arXiv
- 日期：2026-10-21
- 作者：Samuel Foo Enze, Manthan Patel, Fan Yang, Linus Kramer, Pascal Roth, Marco Hutter, Cesar Cadena
- 主题：腿足机器人 / LiDAR / 导航 / 表征学习 / 仿真到真机
- 摘要：通过重建、语义分割和 BEV 预测预训练轻量 LiDAR range-image 编码器，之后冻结编码器用于下游导航策略学习。
- 备注：编码器约 18.3 万参数；与仅重建预训练相比，语义+BEV 监督在训练程序化场景上提升 32.03 个百分点，在 OOD 真实感场景上提升 23.73 个百分点。真机零样本演示使用 Unitree B2-W。论文明确写明已投稿 ICRA 2027、正在审稿；作者承诺开源代码和模型，但本次运行尚未找到正式代码发布。

### LOAD: Locomotion with Online Awareness of Dynamics for Precision Footholds
- 链接： https://arxiv.org/abs/2610.17930
- 来源： arXiv
- 日期： 2026-10-13
- 作者： Kunzhao Ren, Zhishuo Zhu, Xiaobin Xiong
- 主题： 显式惯性参数估计 / 隐式动力学适应 / 窄桥通过 / 感知运动
- 摘要： 结合显式躯干惯性参数估计与隐式动力学历史特征，并将高程图教师蒸馏为深度图学生，实现未知负载下的精准落足与窄桥通过。
- 备注： arXiv 预印本；公开 arXiv 页面未注明已接收的会议或期刊。真机实验包括单侧 6 kg 负载通过 10 cm 桥、单侧 9 kg 负载通过 15 cm 桥，以及均匀分布 11 kg 负载通过 15 cm 桥。按用户要求补充收录，并非今日新发布。

### SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model
- 链接： https://arxiv.org/abs/2610.28480
- 来源： arXiv
- 日期： 2026-10-20
- 作者： Qiayuan Liao, Yiyang Shao, Junfeng Long, Kevin Zakka, Roberto Horowitz, Pieter Abbeel, Koushil Sreenath
- 代码： https://github.com/HybridRobotics/supermimic
- 项目： https://supermimic.github.io/
- 主题： 人形机器人 / 可微世界模型 / 基于模型的学习 / 动作跟踪 / 仿真到真机
- 摘要： 利用刚体仿真器的状态转移训练统一可微世界模型，再通过短时想象轨迹的解析梯度训练通用动作跟踪策略，并迁移到真实 Unitree G1。
- 备注： arXiv 明确注明已被 CoRL 2026 接收为 Oral；尚未核实正式论文集出版。论文报告单 GPU 训练 3 小时超过 SONIC 基线回报，在 129,514 段测试动作中失败 25 段；这些数字为论文报告的特定基准结果。已出现在 2026-10-22 草稿中，本次按用户要求补充保留。阅读笔记：[notes/supermimic.md](notes/supermimic.md)、[动力学与运动学重定向对比](notes/dynamics-vs-kinematic-retargeting.md)。

### FIBER: Action-Aligned Latent Planning for Versatile Humanoid Loco-Manipulation
- 链接： https://arxiv.org/abs/2610.24675
- 来源： arXiv
- 日期： 2026-10-17
- 作者： Yutang Lin, Guanya Shi, C. Karen Liu
- 主题： 人形机器人 / 移动操作 / 行为基础模型 / 潜空间规划 / 离线学习
- 摘要： 通过匹配局部控制响应，将任务专家投影到冻结行为基础模型的可执行潜空间，再离线训练统一的感知流匹配规划器，执行搬箱、开门和抓取。
- 备注： arXiv 预印本；v2 更新于 2026-10-20，arXiv 未注明已接收的会议或期刊。论文报告仿真平均成功率 42.0%，投影潜轨迹回放与运动学规划基线分别为 11.6% 和 3.5%，并展示真实 Unitree G1 实验。项目：https://fiberaa.github.io/；代码链接仍标注 coming soon。本次按用户要求补充收录。

### Humanoid Mobility via Attention-based Contacts
- 链接：https://arxiv.org/abs/2610.31608
- 来源：arXiv
- 日期：2026-10-22
- 作者：Junzhe He, Kehan Wen, Chong Zhang, Clemens Schwarke, Zewei Zhang, Kaixian Qu, Siyuan Hu, Matthias Müller, Vladlen Koltun, Marco Hutter
- 主题：人形机器人 / 接触规划 / 全身运动 / 强化学习 / 动作先验
- 摘要：ACP 利用自监督注意力接触规划器预测未来身体与环境接触，再通过接触条件化跟踪器协调全身运动，以动作数据作为训练先验，并通过后续强化学习微调适应训练数据未覆盖的环境。
- 备注：arXiv 预印本，标注 under review；部署时仅使用机载观测，无需参考动作输入。项目：https://leggedrobotics.github.io/ACP/；代码发布状态尚未确认。

### Attention-Based Map Encoding for Learning Generalized Legged Locomotion
- 链接：https://doi.org/10.1126/scirobotics.adv3604
- 来源：Science Robotics 2025，10(105)，eadv3604
- 日期：2025-08-27
- 作者：Junzhe He, Chong Zhang, Fabian Jenelten, Ruben Grandia, Moritz Bächer, Marco Hutter
- 主题：四足 / 人形 / 注意力地形编码 / 感知运动 / 精准落足
- 摘要：将本体感知条件化的地形图注意力编码器与 RL 控制器联合训练，关注未来可落足区域；已在 12 自由度四足及 23 自由度人形机器人上开展真机验证。
- 备注：正式发表于 Science Robotics；DOI 10.1126/scirobotics.adv3604；预印本：https://arxiv.org/abs/2506.09588。用户提供的 Science 访问链接：https://www.science.org/stoken/author-tokens/ST-2851/full 。

### AME-2: Agile and Generalized Legged Locomotion via Attention-Based Neural Map Encoding
- 链接：https://arxiv.org/abs/2601.08485
- 来源：IEEE Transactions on Robotics (T-RO) 2026（作者公开论文列表标注；期刊元数据待补）
- 日期：2026-01-13
- 作者：Chong Zhang, Victor Klemm, Fan Yang, Marco Hutter
- 主题：四足 / 双足 / 注意力地图编码 / 不确定性感知建图 / 强化学习 / 仿真到真机
- 摘要：AME-2 联合局部与全局地形特征、注意力编码和面向遮挡与噪声的学习式深度建图，使用统一 RL 框架实现敏捷、可泛化的真实机器人越障。
- 备注：与 Science Robotics 2025 的 AME 是不同论文；作者个人论文列表标注 T-RO 2026，ETH 早期条目仍为 working paper。原始 arXiv 日期为 2026-01-13。

### MorphMimic: Morphology-Conditioned World Model and Policy Sharing Across Humanoids
- 链接：https://lzyang2000.github.io/morphmimic/static/morphmimic.pdf
- 来源：技术报告（草稿）
- 日期：2026-10-25
- 作者：Lizhi Yang, Fengze Xie, Yuyang Wang, Lu Gan, Yisong Yue, Aaron D. Ames
- 代码：https://github.com/lzyang2000/morphmimic
- 项目：https://lzyang2000.github.io/morphmimic
- 数据集：https://huggingface.co/datasets/bones-studio/seed
- 主题：人形机器人 / 跨形态 / 可微世界模型 / 动作跟踪 / 遥操作
- 摘要：把 SuperMimic 扩展到多台人形机器人（Unitree G1、AgiBot X2 Ultra、Booster T2）：一个世界模型和一个跟踪策略，以描述驱动、几何和质量的物理描述向量为条件，配合规范化关节布局、跨机器人隐命令对齐和五点遥操作接口。
- 备注：日期取自 PDF 生成日期；截至 2026-12-15 未找到 arXiv 版本。论文报告在 128,786 段共有的 BONES-SEED 片段上，每种共享配置与单机专用模型的平均回报差距都在 0.02 以内；完全统一训练用 16.3 GPU 时，三个专用模型合计 13.9 GPU 时；真机只在 G1 上验证。阅读笔记：[notes/morphmimic.md](notes/morphmimic.md)。按用户要求作为补充参考加入。

### ∇Mimic: Ultra-Efficient Humanoid Control with Differentiable Simulation
- 链接：https://arxiv.org/abs/2610.41654
- 来源：arXiv
- 日期：2026-10-30
- 作者：Weyl Lu, Yubei Chen
- 代码：https://github.com/sailab-ai/NablaMimic
- 项目：https://sailab.ai/nablamimic/
- 主题：人形机器人 / 可微仿真 / 一阶策略学习 / 动作跟踪 / GPU 仿真
- 摘要：用 NablaEngine 给出的仿真器精确梯度训练人形动作跟踪器。NablaEngine 是专为 G1 特化、在 GPU 上重写的 MuJoCo 动力学，带手推的伴随；训练靠逐样本相对中位数梯度裁剪和回归到梯度推出的动作目标保持稳定。
- 备注：arXiv 预印本（v2 2026-11-27），未注明录用会议。引擎代码：https://github.com/sailab-ai/NablaEngine。在 LAFAN1（40 段、单卡）上，论文报告 5.3 分钟达到 SuperMimic 自报的 3 小时分数，平台 0.929；这些是在作者物理设定下的论文报告结果。阅读笔记：[notes/nablamimic.md](notes/nablamimic.md)。按用户要求作为补充参考加入。

</details>
