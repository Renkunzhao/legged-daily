[English](../../drafts/legged-daily-2026-11-14.md) | **中文**
# Legged Daily - 2026-11-14

## 摘要
- CU Boulder / Notre Dame 团队总结了全尺寸 Unitree H1-2 上独立安全层与急停的失效模式，并主张机器人施力权限应分级授予，而不是简单二元开关。
- SPARC 提议把 Unitree A2-W 作为 RoboCup 救援标准平台，同时发布首批数据集、仿真资产及模块化导航/感知源码快照，以降低救援自主研究的硬件门槛。
- PolyMorphWBC 用短时末端轨迹作为四足移动操作的任务接口，在多种机械臂形态间协调底盘与机械臂，并在 Go2-ARX5 上展示超出初始固定底座可达域的执行。
- 今日出现 3 个值得跟踪的官方仓库：SuperMimic 的可微世界模型训练器、BlinkMimic 的分钟级 G1 跟踪训练方案，以及 STAR Explorer 的 RoboCup 源码集合；下述性能数字除非另有说明均为作者报告，尚未独立复现。
- 今日未核验到高置信度新增岗位；已过期的 LAAS-CNRS 博士岗位仍建议删除，Menlo locomotion 岗位链接现返回 404，也应复查或移除。

<details>
<summary><strong>新论文</strong></summary>

### Runtime Safety and Emergency Stops on a Full-Size Humanoid: Deployment Lessons and a Case for Graduated Force Authority
- 链接：https://arxiv.org/abs/2611.15928
- 来源：arXiv
- 日期：2026-11-11
- 作者：Max Conway, Yutong Zhang, Allen Devaraj, William Xie, Alessandro Roncone, Nikolaus Correll
- 主题：人形机器人安全 / 急停 / 运行时监控 / 施力权限 / Unitree H1-2
- 摘要：论文介绍了一个独立于控制软件运行的 H1-2 开源自主栈安全层，用于约束关节状态和状态新鲜度；部署案例表明，直接切断平衡控制的急停本身也可能造成危险跌倒。
- 备注：作者的站立推扰实验中，模型预测下肢控制器未能恢复平衡，每次都需要操作员按下急停；按操作任务设定的限制在正常行走中也会被触发。文中的“分级施力权限”是治理与系统设计主张，并非已验证的替代安全控制器。

### SPARC: RoboCup Standard Platform for Autonomous Rescue Competition with Initial Datasets, Software, and Simulation Environments
- 链接：https://arxiv.org/abs/2611.15443
- 来源：arXiv；IEEE SSRR 2026
- 日期：2026-11-11
- 作者：Yuezhong Wang, Bichi Zhang, Zhongli Yin, Pingcong Li, Raimund Edlinger, Sören Schwertfeger
- 主题：轮腿救援机器人 / 基准 / 自主导航 / 感知 / 仿真 / Unitree A2-W
- 摘要：提出以 Unitree A2-W 为统一硬件的 RoboCup Rescue 标准平台赛道，并发布基准环境、首批比赛数据集、仿真资产和自主软件源码快照。
- 备注：官方竞赛页面说明，获奖队伍需共享完整导航相关源码，机械臂则为可选配置。配套仓库明确定位为“源码整理发布”，而不是已经验证的一键式完整部署。

### PolyMorphWBC: Whole-Body Control from End-Effector Trajectories for Quadrupedal Mobile Manipulation across Arm Morphologies with Extended Reach
- 链接：https://arxiv.org/abs/2611.15117
- 来源：arXiv
- 日期：2026-11-11
- 作者：Heng Li, Yang Li, Yifan Duan, Ren Fang, Matao Duan, Wenhao Yu, Lu Zhang, Jianmin Ji, Yanyong Zhang
- 主题：四足移动操作 / 全身控制 / 形态条件化 / 末端轨迹 / 扩展可达范围
- 摘要：以预览的短时末端轨迹协调四足底盘运动和机械臂逆运动学，并通过从 URDF 提取的机械臂形态条件，使同一分层控制框架迁移到四类 6 自由度机械臂。
- 备注：作者报告其在 Isaac Lab 未见轨迹和形态上达到 93.95% 完成率，在 MuJoCo 中较 UMI-on-Legs 降低跟踪误差，并使用 pi_0 生成的末端轨迹在实体 Go2-ARX5 上完成语言条件的扩展可达抓放。结果尚未独立复现，本次也未找到官方代码仓库。

</details>

<details>
<summary><strong>新仓库</strong></summary>

### HybridRobotics/supermimic
- 链接：https://github.com/HybridRobotics/supermimic
- 类别：强化学习 / 可微世界模型 / 动作跟踪 / 工具包
- 机器人类型：人形 / Unitree G1
- 仿真器：MuJoCo / mjlab / MuJoCo Warp
- 部署：仿真训练 / 浏览器演示 / 实机演示
- 摘要：SuperMimic 的 Apache-2.0 官方实现，联合训练可微世界模型与全身动作跟踪策略，而不是直接对仿真器求导。
- 备注：仓库创建于 2026-11-10，提供 G1 任务配置、训练和回放命令，但依赖同级目录中的 `mjlab_research` 仓库。项目页报告单张 H100 训练 3 小时后超过 SONIC 已发布策略的回报，双 GPU 训练 9.8 小时后基准动作零失败，并展示实体 G1；这些是作者报告的训练集覆盖结果，不代表独立验证或对新动作的泛化。

### fuyichen0725/blinkmimic
- 链接：https://github.com/fuyichen0725/blinkmimic
- 类别：可微世界模型 / 动作跟踪 / 训练工具包
- 机器人类型：人形 / Unitree G1
- 仿真器：MuJoCo / mjlab / MuJoCo Warp
- 部署：仿真训练 / ONNX 导出 / 仿真回放
- 摘要：MIT 许可的研究实现，通过结构化世界模型更新、评估引导重置、学习率调度和大范围 CUDA Graph 捕获，加速单策略 G1 动作跟踪训练。
- 备注：仓库包含复现实验脚本、逐随机种子评估工具、测试、数据下载与 ONNX 导出，并明确列出软硬件要求。README 报告在单张 RTX 4090 上将全部 40 个重定向 LAFAN1 动作训练至其严格阈值平均需 3.38 分钟；数据衍生资产仅限非商业研究使用，且未提供实体机器人部署流程。

### STAR-Explorer-Robotics/Robocup_system
- 链接：https://github.com/STAR-Explorer-Robotics/Robocup_system
- 类别：自主导航 / 感知 / 规划 / 仿真资产 / 工具包
- 机器人类型：轮腿 / Unitree A2-W
- 仿真器：MuJoCo / ROS 2
- 部署：源码快照 / 仿真资产 / 硬件接口
- 摘要：上海科技大学 STAR Explorer 随 SPARC 发布的官方源码集合，涵盖定位、地形处理与规划、路径跟踪、任务控制、感知和 Unitree SDK2 机器人接口。
- 备注：发布内容含代表性配置、来源追踪文档、部分推理资产及 4 个 RoboCup/LRC 地形资产。维护者明确说明，重组后的快照尚未作为完整可运行部署验证；仓库也没有覆盖所有组件的统一许可证，部分导入代码的许可声明仍不完整或不一致。

</details>

<details>
<summary><strong>新数据集</strong></summary>

### ICRA 2026 LRC Arena Dataset
- 链接：https://doi.org/10.5281/zenodo.23002951
- 类别：实地日志 / 基准
- 对象：四足 / Unitree A2 Pro / 救援赛场
- 内容：两段比赛运行 ROS 2 bag，分别覆盖 6 条和 3 条基准赛道；另含平地与倾斜赛场配置的两份高分辨率彩色点云，总量约 5.17 GB
- 格式：ROS 2 bag 压缩包 / 彩色点云 / zip
- 获取方式：开放
- 许可：CC BY 4.0
- 摘要：IEEE ICRA 2026 Legged Robot Challenges 中采集的真实 Unitree A2 Pro 传感器记录，含 LiDAR、IMU 和机器人状态数据，可用于导航、定位、SLAM、建图和地形感知规划研究。
- 备注：手持扫描点云可作为地图级参考几何，但数据集不包含连续的机器人真实轨迹。该数据由 SPARC 论文链接，Zenodo 发布日期为 2026-09-27；它是本次新整理入选，而不是今日刚上传。

</details>

<details>
<summary><strong>实验室 / 教授信号</strong></summary>

### Correll / Roncone 人形安全合作
- 机构：University of Colorado Boulder / University of Notre Dame
- arXiv：https://arxiv.org/abs/2611.15928
- 实验室 / 院系：CU Boulder Department of Computer Science / Notre Dame Aerospace and Mechanical Engineering
- 关键主题：人形机器人安全 / 运行时监控 / 急停 / 模型预测控制 / 负责任自主系统
- 备注：Max Conway、Yutong Zhang、Allen Devaraj、William Xie、Alessandro Roncone 与 Nikolaus Correll 将全尺寸人形部署经验、独立安全监督和施力权限问题连接起来。该合作是跟踪“急停与维持平衡相冲突”这类实用人形安全问题的高价值来源网络。
- 学生与代表工作：
  - [Max Conway](https://arxiv.org/abs/2611.15928) — [Runtime Safety and Emergency Stops on a Full-Size Humanoid](https://arxiv.org/abs/2611.15928)

### STAR Explorer Robotics / Sören Schwertfeger — SPARC 发布
- 机构：ShanghaiTech University / University of Applied Sciences Upper Austria
- 主页：https://rrl.robocup.org/sparc/
- arXiv：https://arxiv.org/abs/2611.15443
- GitHub：https://github.com/STAR-Explorer-Robotics/Robocup_system
- 实验室 / 院系：上海科技大学智能感知与人机协同教育部重点实验室 / FH Upper Austria Smart Automation and Robotics
- 关键主题：救援机器人 / 轮腿自主 / 导航 / 感知 / 基准 / 仿真
- 备注：团队正在把 ICRA Legged Robot Challenge 与 RoboCup Rescue 经验沉淀为统一 A2-W 基准、首批数据集、地形资产和文档化软件快照。竞赛规则、开源要求和标准化传感器的结合，使其成为可复现野外自主研究的重要跟踪源。
- 学生与代表工作：
  - [Yuezhong Wang](https://arxiv.org/abs/2611.15443) — [SPARC](https://arxiv.org/abs/2611.15443)

</details>

<details>
<summary><strong>招聘信号</strong></summary>

### 今日未核验到新增岗位
- 类型：PhD / RA / Internship / Research Engineer / Postdoc
- 来源：官方来源复查
- 截止时间：未知
- 主题：人形 / 四足 / 运动控制 / 机器人学习
- 状态：观察中
- 备注：本次未发现信息足够完整、当前有效且可由官方来源核验的腿足机器人新机会。除下述过期项复查外，已有 active / watching 条目暂不变更。

### 拟删除 / 过期条目 — LAAS-CNRS Gepetto Team，PhD in Humanoid Robotics: Safe Reinforcement Learning
- 当前状态：已过期 / 不再可申请
- 原因：申请截止时间为 2026-07-31，CNRS 官方岗位现已不可操作；此前提出的删除建议仍待确认。
- 核验来源：https://emploi.cnrs.fr/Offres/Doctorant/UPR8001-OLISTA-018/Default.aspx?lang=EN

### 拟删除 / 过期条目 — Menlo Research / Cyclotron locomotion team
- 当前状态：疑似过期 / 官方岗位页不可用
- 原因：今日复查时，已跟踪的 Ashby 岗位链接返回 404。除非能找到当前有效的官方替代岗位页，否则建议移除。
- 核验来源：https://jobs.ashbyhq.com/menlo/b900cda7-1d4e-44c2-810d-3e5322ea1102

</details>
