[English](../../drafts/legged-daily-2026-11-15.md) | **中文**
# Legged Daily - 2026-11-15

## 摘要
- FORGE 把由粗到细的人形机器人指令、无腕部力/力矩传感器的交互力估计和冻结的运动先验结合起来，面向无需全身人体参考动作的稳定接触式移动操作。
- PERA 在冻结的人形 MoE 控制器上增加任务专用插件专家；每个模块约为基础 actor 参数量的 1.03%，并保留显式切换回原始 126 动作策略的路径。
- 一项塌陷地面反应式撤退研究以“按环境独立维护状态的虚拟接触”取代逐环境刚体塌陷地形；作者报告在相同 GPU 显存限制下并行环境数超过 100 倍、收敛速度超过 50 倍。
- 今日出现 3 个偏实现的新仓库：基于可微世界模型训练 G1 的 InstantAMP、带迁移流程的 Isaac Lab 位置指令 Go2 控制栈，以及仅靠深度图的 BENI 仿真跑酷分层策略。下述性能数字除非另有说明均为作者报告。
- 今日没有新数据集或新岗位达到收录门槛；此前已跟踪的 ETH RobotX 博士与博士后 Fellowship 仍有效，截止日期为 2026-11-27。

<details>
<summary><strong>新论文</strong></summary>

### FORGE: Force-Aware Multi-Granularity Control for Efficient Humanoid Loco-Manipulation
- 链接：https://arxiv.org/abs/2611.17142
- 来源：arXiv；项目页：https://bb0928.github.io/forge/
- 日期：2026-11-12
- 作者：Liangjun Xing, Ke Fan, Kailin Li, Bin Wang, Xiaojie Niu, Qingwei Ben, Jiafei Cao, Wei Yao, Yebin Liu, Jingbo Wang, Weinan Zhang
- 主题：人形移动操作 / 全身控制 / 力估计 / 遥操作 / Unitree G1
- 摘要：提出一个人形策略，通过可独立屏蔽的指令组接收底座速度、平面落脚点、双腕位姿和可选目标腕部载荷，并使用冻结的下肢运动先验与非对称残差动作维持稳定。
- 备注：系统把动量观测器与仿真监督的学习修正结合起来，仅凭本体感知和重建的手臂 PD 力矩估计低频腕部等效交互力，无需腕部力/力矩传感器。项目展示了实机任务，并报告在其评估平台上较所选基线有更好的任务空间跟踪和更低的夹挤力；这些结果仍为作者报告，且针对准静态接触，不等同于通用力控制。

### PERA: Plug-in Experts for Robotic Actions in Continual Whole-Body Control
- 链接：https://arxiv.org/abs/2611.16188
- 来源：arXiv
- 日期：2026-11-12
- 作者：Shangchao Hu, Yadan Sun, Xibo Yu, Wei Huang
- 主题：人形全身控制 / 持续学习 / 混合专家 / 动作模仿 / Unitree G1
- 摘要：冻结预训练 MoE 全身控制器，仅学习新增任务专家及其路由分数；既可使用任务奖励进行 PPO，也可通过教师策略做行为克隆与在线 DAgger。
- 备注：在 Unitree G1 仿真中，作者报告每个新增模块约占基础 actor 参数量的 1.03%，并完成全部 10 个新任务。关闭插件后可恢复原始计算路径，作者报告其仍能完整执行 126 个基础动作；论文实验基于仿真，未报告实体机器人部署。

### Memory-Efficient Parallel Policy Learning for Collapse-Reactive Retreat via Hybrid Terrain Modeling
- 链接：https://arxiv.org/abs/2611.16337
- 来源：arXiv
- 日期：2026-11-12
- 作者：Yuki Kadokawa, Ritsuki Matsunaga, Yuqi Yang, Edgar Anarossi, Takamitsu Matsubara
- 主题：轮腿四足 / 塌陷地面 / 强化学习 / 并行仿真 / 本体感知撤退
- 摘要：普通地形仍用刚体建模，塌陷区域则用虚拟接触力表示；多个并行环境共享几何和接触规律，但分别维护独立的塌陷状态。
- 备注：作者报告，在相同 GPU 显存限制下，该方法可支持比细粒度刚体块地形多 100 倍以上的并行环境，并使策略收敛速度提升 50 倍以上，随后在 4 种人工构造塌陷场景中进行了零样本实机测试。策略仅依赖本体感知，可能把可通行的下台阶误判为塌陷，论文也明确指出了这一局限。

</details>

<details>
<summary><strong>新仓库</strong></summary>

### RoboticsResearchHubVN/InstantAMP
- 链接：https://github.com/RoboticsResearchHubVN/InstantAMP
- 类别：可微世界模型 / 对抗动作先验 / 运动训练工具包
- 机器人类型：人形 / Unitree G1
- 仿真器：MuJoCo Warp / JAX / mjlab 资产
- 部署：仿真训练与评估
- 摘要：MIT 许可实现；先拟合机器人可微世界模型，再通过短时想象轨迹优化速度跟踪与起身策略，并为运动和恢复加入可微 AMP 风格奖励。
- 备注：仓库创建于 2026-11-13。README 报告其 G1 配置在单张 RTX 5090 上训练约 30 分钟，并记录了 29 关节模型、完整自碰撞、推扰、参数随机化和倒地状态重置。训练时长和行为效果均为作者报告；仓库未提供实体机器人部署流程。

### iit-DLSLab/position-based-locomotion-isaaclab
- 链接：https://github.com/iit-DLSLab/position-based-locomotion-isaaclab
- 类别：强化学习 / 位置指令运动 / sim-to-real 工具包
- 机器人类型：四足 / Unitree Go2
- 仿真器：Isaac Lab 3.0 / MuJoCo
- 部署：仿真训练 / sim-to-sim / ROS 2 sim-to-real 路径
- 摘要：Isaac Lab DirectEnv，以目标位置和朝向而非速度作为四足机器人指令，覆盖平地、盲感知粗糙地形和视觉粗糙地形任务。
- 备注：仓库创建于 2026-11-12。控制栈通过配套仓库整合并发状态估计、形态对称性、参数辨识、MuJoCo 迁移和 Unitree ROS 2 通信。本次未检测到仓库级许可证；实体机器人路径有文档说明，但未在本次独立验证。

### Xuerui-Wang-oss/BENI_PARKOUR
- 链接：https://github.com/Xuerui-Wang-oss/BENI_PARKOUR
- 类别：分层强化学习 / 深度感知 / 跑酷 / 交互演示
- 机器人类型：轮腿 / OpenBeni BENI
- 仿真器：Isaac Lab / 浏览器演示
- 部署：仿真训练与评估 / Hugging Face 浏览器演示
- 摘要：MIT 许可的仿真跑酷控制栈；循环高层策略读取深度图，调用冻结的跳跃与爬行/行驶技能，以跨越坑、方块、横杆、隧道和斜坡。
- 备注：仓库创建于 2026-11-13。高层策略输出前进速度、机身高度和跳跃触发信号，脚本化朝向控制器负责保持机器人沿赛道方向。仓库明确把结论限定在仿真中；网页演示便于检查，不构成实体迁移证据。

</details>

<details>
<summary><strong>新数据集</strong></summary>

### 今日未核验到新增数据集
- 类别：数据集复查
- 对象：人形 / 四足 / 运动控制 / 机器人学习
- 获取方式：不建议新增
- 摘要：今日新出现的数据资源中，没有同时具备足够清晰的来源、许可证、范围说明和直接相关性、值得纳入索引的独立数据集。
- 备注：仓库内附动作或资产仅按实现依赖处理，不视为独立数据集发布。

</details>

<details>
<summary><strong>实验室 / 教授信号</strong></summary>

### 上海人工智能实验室与高校合作团队 — FORGE
- 机构：上海人工智能实验室 / 清华大学 / 浙江大学 / 上海交通大学 / 香港中文大学
- 主页：https://bb0928.github.io/forge/
- arXiv：https://arxiv.org/abs/2611.17142
- GitHub：https://github.com/bb0928/FORGE
- 关键主题：人形移动操作 / 力感知控制 / 遥操作 / 全身策略学习 / Unitree G1
- 备注：该合作把稀疏任务空间遥操作、学习式无传感器力估计、冻结运动先验和下游 diffusion policy 执行连接在同一人形平台上，是跟踪接触丰富 G1 操作与可复用全身控制接口的有价值来源网络。

### 福岛国际研究教育机构 / 奈良先端科学技术大学 — 塌陷地面反应式运动
- 机构：Fukushima Institute for Research, Education and Innovation / Nara Institute of Science and Technology
- arXiv：https://arxiv.org/abs/2611.16337
- 关键主题：灾害机器人 / 轮腿运动 / 可变或塌陷地面 / 并行强化学习 / 本体感知恢复
- 备注：团队关注“只有接触后才暴露”的地面风险，重点是仿真可扩展性和实机撤退，而不是仅依赖接触前视觉可通行性判断；这是状态变化地形上的野外机器人学习信号。

</details>

<details>
<summary><strong>招聘信号</strong></summary>

### ETH Zurich RobotX — PhD Fellowship 2027
- 类型：PhD
- 地点：Zurich, Switzerland
- 来源：https://jobs.ethz.ch/job/view/JOPG_ethz_zBtPwWHnM0fumyTFso
- 截止时间：2026-11-27
- 主题：腿足运动 / 人形移动操作 / 全身控制 / 强化学习 / 安全
- 状态：有效 / 此前已跟踪
- 备注：今日通过 ETH 官方岗位页重新核验。申请人最多可选择 3 位 RobotX 教授；岗位由 ETH 全额资助，2027 年协商入职，必须通过在线系统提交，不能邮件申请。

### ETH Zurich RobotX — Postdoctoral Fellowship
- 类型：Postdoc
- 地点：Zurich, Switzerland
- 来源：https://jobs.ethz.ch/job/view/JOPG_ethz_58u057ys6BxuEciK5P
- 截止时间：2026-11-27
- 主题：腿足运动 / 人形机器人 / 操作 / 机器人学习 / 运动规划与控制
- 状态：有效 / 此前已跟踪
- 备注：今日通过 ETH 官方岗位页重新核验。申请人最多可选择 3 位合作教授；初始合同为一年，官方说明通常会续期。本次没有新发现的岗位达到收录门槛。

</details>
