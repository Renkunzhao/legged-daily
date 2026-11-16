[English](../../drafts/legged-daily-2026-11-16.md) | **中文**
# Legged Daily - 2026-11-16

## 摘要
- 一种身体坐标对齐的虚拟关节接口统一人形运动策略看到的动作与观测坐标，使同一套未经修改的训练 recipe 能用于三种不同腿部关节轴布局；作者在 Unitree G1 实机上报告航向漂移降低近 6 倍。
- PROOF 把不可靠深度视觉视为分布外输入：student 估计外感知不确定性、抑制损坏的视觉特征，并在实体 Unitree Go2 上退回本体感知运动。
- PoliMop 把学习式控制策略和物理仿真 rollout 放进 kinodynamic RRT，使可行路线反映所选机器人—策略组合的能力；路径引导采样在作者仿真实验中最多缩短 63% 规划时间。
- 今日有 3 个实用仓库值得跟踪：在 MacBook 上训练 G1 动作跟踪器、可复现的 Isaac Lab G1 深度 student 基准，以及具备故障容错的轮腿六足控制器。下述性能数字除非另有说明均为作者报告。
- 今日没有新独立数据集或新开放岗位达到收录门槛；此前跟踪的 ETH RobotX 博士与博士后 Fellowship 仍有效，截止日期为 2026-11-27。

<details>
<summary><strong>新论文</strong></summary>

### Reusing Locomotion Training Recipes Across Humanoids via Body-Aligned Virtual Joints
- 链接：https://arxiv.org/abs/2611.18003
- 来源：arXiv
- 日期：2026-11-13
- 作者：Sol Choi, Mingon Kim, Seokin Seo, Jongeun Choi, Donghyeon Kim, Yisoo Lee
- 主题：人形运动 / 跨本体控制 / 动作表示 / 强化学习 / Unitree G1
- 摘要：为策略动作、关节速度观测、控制增益和惩罚项建立统一的解剖学虚拟关节空间，再通过确定性的机器人专属映射转换到原生关节坐标及既有传动控制栈。
- 备注：在 Unitree G1、PND Adam 和一台自研人形上使用同一套未经修改的 recipe 时，该接口是测试表示中唯一能在三种平台上都稳定训练并准确跟踪的方法。作者在 G1 实机上报告航向漂移降低近 6 倍；它统一的是坐标含义，并不会消除机器人几何和动力学差异。

### PROOF: Perceptive Robustness via Out-of-Distribution Fallback for Legged Locomotion
- 链接：https://arxiv.org/abs/2611.18305
- 来源：arXiv；项目页：https://syw-robotics.github.io/proof-loco/
- 日期：2026-11-13
- 作者：Siyuan Wang, Dongjie Zhu, Jinxuan Lu, Wenjun Xu, Jiankun Wang
- 主题：四足运动 / 深度感知 / 分布外检测 / 教师—学生学习 / Unitree Go2
- 摘要：先训练同时具备感知驱动行为与本体感知 fallback 的特权 teacher，再蒸馏出能预测外感知不确定性、在分布偏移时抑制不可靠视觉特征的深度 student。
- 备注：项目展示了搭载 RealSense D435 的实体 Go2 在正常深度输入下完成跑酷，并在严重遮挡与强光变化下继续稳定运动。证据来自作者；fallback 面向优雅降级，不意味着失去视觉后仍能保留全部依赖感知的跑酷能力。

### PoliMop: Policy-in-the-Loop Motion Planning in 3D Spaces for Mobile Robots
- 链接：https://arxiv.org/abs/2611.18110
- 来源：arXiv；项目页：https://ariael21.github.io/polimop.html
- 日期：2026-11-13
- 作者：Yael Fassbind, Valentin N. Hartmann, Huang Su, Yijiang Huang, Stelian Coros
- 主题：腿足运动规划 / kinodynamic RRT / 学习式运动策略 / 物理仿真 / 环境改造
- 摘要：通过恢复完整仿真状态，并让所选控制策略朝采样的三维降维状态 rollout 来扩展 kinodynamic RRT，使可达性直接取决于机器人、策略和当前场景。
- 备注：仿真实验覆盖四足、人形和轮式系统；质量点引导路径使作者报告的规划时间最多降低 63%。预先指定的物体移动可改变后续可达区域，但任务顺序与操作技能由外部提供，并非规划器自主发现。项目页当前标注代码即将发布。

</details>

<details>
<summary><strong>新仓库</strong></summary>

### VittorioPastore/m1mic-mlx
- 链接：https://github.com/VittorioPastore/m1mic-mlx
- 类别：可微世界模型 / 全身动作跟踪 / 笔记本训练工具包
- 机器人类型：人形 / Unitree G1
- 仿真器：MuJoCo CPU 仿真 / MLX GPU 学习
- 部署：Apple Silicon 上的仿真训练与评估
- 摘要：学习 G1 的可微世界模型并通过想象 rollout 反向传播训练全身动作跟踪策略，同时在 Mac CPU 核上运行 1,024 个 MuJoCo 环境、在集成 GPU 上优化神经网络。
- 备注：仓库创建于 2026-11-15，采用 MIT 许可并注明第三方例外。README 报告在 16 GB M1 Pro 的一次运行中，使用 2.6 GB 内存在 79 分钟达到 40 段 LAFAN1 动作的目标；这是作者测得的单次运行，不是独立基准。LAFAN1 衍生动作与 checkpoint 适用单独的非商业许可，仓库未提供实体机器人部署路径。

### anhoang-21/g1-depth-student-benchmark
- 链接：https://github.com/anhoang-21/g1-depth-student-benchmark
- 类别：深度运动 / 教师—学生蒸馏 / 可复现基准
- 机器人类型：人形 / Unitree G1
- 仿真器：Isaac Lab 6.2 / Newton / MuJoCo Warp
- 部署：仿真 checkpoint 与 TorchScript/ONNX 导出
- 摘要：发布 Isaac Lab G1 深度 student 的完整配置、指标、teacher/student checkpoint 和导出策略；student 仅使用本体感知历史与胸前 64×38 深度图，不读取 teacher 的特权地形扫描。
- 备注：仓库创建于 2026-11-16。作者报告在单张 16 GB RTX 5080 Laptop GPU 上 teacher 训练 4.6 小时、student 有效训练 13.1 小时，2,048 个 student 环境约占 13 GB。报告分数来自训练期指标而非独立评估；该仓库主要新增测量与产物而非新算法，本次未检测到仓库级许可证。

### abdulkadrtr/hexapod-drl
- 链接：https://github.com/abdulkadrtr/hexapod-drl
- 类别：强化学习 / 轮腿混合运动 / 故障容错控制
- 机器人类型：轮腿六足
- 仿真器：MuJoCo MJX 训练 / CPU MuJoCo 回放
- 部署：仿真训练与交互评估
- 摘要：用一个 PPO 策略统一控制 18 个腿部关节和 4 个轮毂电机，覆盖滚动、三脚架步态、楼梯、粗糙地形，以及随机电机、车轮或腿部故障。
- 备注：仓库创建于 2026-11-15，采用 MIT 许可，并附带训练 3 亿步的策略。README 报告最高速度 1.25 m/s、在 CPU MuJoCo 评估中通过全部 8×8 地形等级且无跌倒，并能在车轮或腿部失效后继续运动。地形高度采样在仿真中属于特权输入，实机需由真实传感器替代；仓库未声称完成硬件验证。

</details>

<details>
<summary><strong>新数据集</strong></summary>

### 今日未核验到新增独立数据集
- 类别：数据集复查
- 对象：人形 / 四足 / 运动控制 / 机器人学习
- 获取方式：不建议新增
- 摘要：今日新发布资源中，没有同时具备可核验的数据访问、足够清楚的范围和许可证，并且直接相关性足以支持独立条目的数据集。
- 备注：所选仓库附带的动作文件和 checkpoint 按实现依赖或训练产物处理，不视为独立数据集发布。

</details>

<details>
<summary><strong>实验室 / 教授信号</strong></summary>

### Computational Robotics Lab — PoliMop
- 机构：ETH Zurich
- 主页：https://crl.ethz.ch/
- arXiv：https://arxiv.org/abs/2611.18110
- 关键主题：腿足运动规划 / 学习式控制策略 / kinodynamic planning / 物理仿真 / 环境改造
- 备注：该团队正把全局规划直接连接到异构机器人—策略组合的物理能力与学习能力，而不是依赖单独训练的可通行性代理模型。PoliMop 是跟踪学习式运动技能、三维规划和改变场景的任务序列如何衔接的重要信号。

### LG Electronics / KIST / Yonsei University / 1X Technologies — Body-Aligned Virtual Joints
- 机构：LG Electronics / Korea Institute of Science and Technology / Yonsei University / 1X Technologies
- arXiv：https://arxiv.org/abs/2611.18003
- 关键主题：人形运动 / 跨机器人策略接口 / 强化学习 / 运动学表示 / sim-to-real
- 备注：这项产学合作是可复用人形控制栈的有价值信号：它把关节坐标约定识别为导致跨本体重新调参的实际来源，并在商用与自研人形上使用同一训练 recipe 评估，包括 G1 实机。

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
- 备注：今日通过 ETH 官方岗位页重新核验。申请人最多可选择 3 位 RobotX 教授；岗位全额资助，2027 年协商入职，必须通过在线系统提交，不能邮件申请。

### ETH Zurich RobotX — Postdoctoral Fellowship
- 类型：Postdoc
- 地点：Zurich, Switzerland
- 来源：https://jobs.ethz.ch/job/view/JOPG_ethz_58u057ys6BxuEciK5P
- 截止时间：2026-11-27
- 主题：腿足运动 / 人形机器人 / 操作 / 机器人学习 / 运动规划与控制
- 状态：有效 / 此前已跟踪
- 备注：今日通过 ETH 官方岗位页重新核验。申请人最多可选择 3 位合作教授；初始合同为一年，官方说明通常会续期。本次没有新发现的岗位达到收录门槛。

</details>
