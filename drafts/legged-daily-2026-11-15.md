**English** | [中文](../zh/drafts/legged-daily-2026-11-15.md)
# Legged Daily - 2026-11-15

## Summary
- FORGE combines coarse-to-fine humanoid commands with sensorless wrist-force estimation and a frozen locomotion prior, targeting stable contact-rich loco-manipulation without full-body human references or wrist force/torque sensors.
- PERA expands a frozen humanoid mixture-of-experts controller with task-specific plug-in experts that are about 1.03% of the base actor, preserving an explicit path back to the original 126-motion policy.
- A collapse-reactive retreat study replaces per-environment rigid collapsible terrain with state-multiplexed virtual contacts, reporting over 100× more parallel environments and over 50× faster convergence under the same GPU-memory constraint.
- Three implementation-oriented repositories surfaced: InstantAMP for differentiable-world-model G1 training, an Isaac Lab position-commanded Go2 stack with transfer pipelines, and a depth-only simulated BENI parkour hierarchy. Performance figures below are author-reported unless independently reproduced.
- No new dataset or new opening met the inclusion threshold. The already tracked ETH RobotX PhD and postdoctoral fellowships remain active with a 2026-11-27 deadline.

<details>
<summary><strong>New Papers</strong></summary>

### FORGE: Force-Aware Multi-Granularity Control for Efficient Humanoid Loco-Manipulation
- Link: https://arxiv.org/abs/2611.17142
- Source: arXiv; project page: https://bb0928.github.io/forge/
- Date: 2026-11-12
- Authors: Liangjun Xing, Ke Fan, Kailin Li, Bin Wang, Xiaojie Niu, Qingwei Ben, Jiafei Cao, Wei Yao, Yebin Liu, Jingbo Wang, Weinan Zhang
- Topics: humanoid loco-manipulation / whole-body control / force estimation / teleoperation / Unitree G1
- Summary: Presents one humanoid policy with separately maskable commands for base velocity, planar footholds, bilateral wrist poses, and optional desired wrist loads, anchored on a frozen lower-body locomotion prior with asymmetric residual actions.
- Notes: A momentum observer plus simulator-supervised learned correction estimates low-frequency wrist-equivalent interaction force from proprioception and reconstructed arm PD torque, without wrist force/torque sensors. The project shows hardware demonstrations and reports improved task-space tracking and lower squeezing force than selected baselines on its evaluated platform; these results remain author-reported and concern quasi-static contact rather than general force control.

### PERA: Plug-in Experts for Robotic Actions in Continual Whole-Body Control
- Link: https://arxiv.org/abs/2611.16188
- Source: arXiv
- Date: 2026-11-12
- Authors: Shangchao Hu, Yadan Sun, Xibo Yu, Wei Huang
- Topics: humanoid whole-body control / continual learning / mixture of experts / motion imitation / Unitree G1
- Summary: Freezes a pretrained mixture-of-experts whole-body controller and learns only an added task expert and routing score, using PPO from task rewards or behavior cloning with online DAgger from a teacher.
- Notes: In Unitree G1 simulation, each added module is reported to contain about 1.03% of the base actor's parameters and to solve all ten evaluated new tasks. Disabling the module restores the original computational path, which the authors report still executes all 126 base motions; experiments are simulation-based, with no physical-robot deployment reported in the paper.

### Memory-Efficient Parallel Policy Learning for Collapse-Reactive Retreat via Hybrid Terrain Modeling
- Link: https://arxiv.org/abs/2611.16337
- Source: arXiv
- Date: 2026-11-12
- Authors: Yuki Kadokawa, Ritsuki Matsunaga, Yuqi Yang, Edgar Anarossi, Takamitsu Matsubara
- Topics: wheeled quadruped / collapsible terrain / reinforcement learning / parallel simulation / proprioceptive retreat
- Summary: Models ordinary terrain with rigid bodies but represents collapsible regions through virtual contact forces, sharing geometry and contact laws while maintaining an independent collapse state for every parallel environment.
- Notes: The authors report more than 100× as many parallel environments as fine rigid-block terrain within the same GPU-memory limit and more than 50× faster policy convergence, followed by zero-shot real-robot tests in four constructed collapse scenarios. The policy uses only proprioception and may confuse traversable downward steps with collapse, a limitation the paper explicitly notes.

</details>

<details>
<summary><strong>New Repos</strong></summary>

### RoboticsResearchHubVN/InstantAMP
- Link: https://github.com/RoboticsResearchHubVN/InstantAMP
- Category: differentiable world model / adversarial motion prior / locomotion training toolkit
- Robot Type: humanoid / Unitree G1
- Simulator: MuJoCo Warp / JAX / mjlab assets
- Deploy: simulation training and evaluation
- Summary: MIT-licensed implementation that fits a differentiable robot world model and optimizes a velocity-tracking and get-up policy through short imagined rollouts, with differentiable AMP-style rewards for locomotion and recovery.
- Notes: Created on 2026-11-13. The README reports roughly 30 minutes of training on one RTX 5090 for its G1 setup and documents a 29-joint model, full self-collision, pushes, parameter randomization, and floor-start recovery resets. The timing and behavior claims are author-reported; no physical-robot deployment procedure is provided.

### iit-DLSLab/position-based-locomotion-isaaclab
- Link: https://github.com/iit-DLSLab/position-based-locomotion-isaaclab
- Category: reinforcement learning / position-commanded locomotion / sim-to-real toolkit
- Robot Type: quadruped / Unitree Go2
- Simulator: Isaac Lab 3.0 / MuJoCo
- Deploy: simulation training / sim-to-sim / ROS 2 sim-to-real pathway
- Summary: Isaac Lab DirectEnv for commanding a quadruped with a goal position and heading rather than velocity, covering flat, blind rough-terrain, and vision-based rough-terrain tasks.
- Notes: Created on 2026-11-12. The stack integrates concurrent state estimation, morphological symmetry options, parameter identification, MuJoCo transfer, and Unitree ROS 2 communication through companion repositories. No repository-wide license was detected, and the real-robot pathway is documented rather than independently verified here.

### Xuerui-Wang-oss/BENI_PARKOUR
- Link: https://github.com/Xuerui-Wang-oss/BENI_PARKOUR
- Category: hierarchical reinforcement learning / depth perception / parkour / interactive demo
- Robot Type: wheel-legged / OpenBeni BENI
- Simulator: Isaac Lab / browser demo
- Deploy: simulation training and evaluation / Hugging Face browser demo
- Summary: MIT-licensed simulated parkour stack in which a recurrent high-level policy reads a depth image and commands frozen jump and crawl/drive skills to cross pits, cubes, bars, tunnels, and ramps.
- Notes: Created on 2026-11-13. The high-level policy outputs forward speed, body height, and a jump trigger, while a scripted heading controller keeps the robot in-lane. The repository explicitly limits its claims to simulation; the web demo is useful for inspection but is not evidence of physical transfer.

</details>

<details>
<summary><strong>New Datasets</strong></summary>

### No newly verified dataset
- Category: dataset review
- Subject: humanoid / quadruped / locomotion / robot learning
- Access: no addition proposed
- Summary: No newly surfaced dataset had sufficiently clear provenance, licensing, scope, and direct relevance to justify inclusion today.
- Notes: Repository-bundled motions or assets were treated as implementation dependencies rather than standalone dataset releases.

</details>

<details>
<summary><strong>Lab / Professor Signals</strong></summary>

### Shanghai AI Laboratory and university collaborators — FORGE
- Institution: Shanghai AI Laboratory / Tsinghua University / Zhejiang University / Shanghai Jiao Tong University / The Chinese University of Hong Kong
- Homepage: https://bb0928.github.io/forge/
- arXiv: https://arxiv.org/abs/2611.17142
- GitHub: https://github.com/bb0928/FORGE
- Key Topics: humanoid loco-manipulation / force-aware control / teleoperation / whole-body policy learning / Unitree G1
- Notes: This collaboration connects sparse task-space teleoperation, learned sensorless force estimation, frozen locomotion priors, and downstream diffusion-policy execution on one humanoid platform. It is a useful source network for contact-rich G1 manipulation and reusable whole-body control interfaces.

### Fukushima Institute for Research, Education and Innovation / NAIST — collapse-reactive locomotion
- Institution: Fukushima Institute for Research, Education and Innovation / Nara Institute of Science and Technology
- arXiv: https://arxiv.org/abs/2611.16337
- Key Topics: disaster robotics / wheeled-legged locomotion / deformable or collapsing terrain / parallel reinforcement learning / proprioceptive recovery
- Notes: The team is targeting hazards that are revealed only after contact, with an emphasis on simulation scalability and real-robot retreat rather than pre-contact visual traversability alone. This is a useful signal for field-robot learning on state-changing terrain.

</details>

<details>
<summary><strong>Job Signals</strong></summary>

### ETH Zurich RobotX — PhD Fellowship 2027
- Type: PhD
- Location: Zurich, Switzerland
- Source: https://jobs.ethz.ch/job/view/JOPG_ethz_zBtPwWHnM0fumyTFso
- Deadline: 2026-11-27
- Topics: legged locomotion / humanoid loco-manipulation / whole-body control / reinforcement learning / safety
- Status: active / previously tracked
- Notes: Revalidated today from the official ETH posting. Applicants may nominate up to three RobotX professors; the funded position starts by agreement in 2027, and applications must be submitted through the portal rather than by email.

### ETH Zurich RobotX — Postdoctoral Fellowship
- Type: Postdoc
- Location: Zurich, Switzerland
- Source: https://jobs.ethz.ch/job/view/JOPG_ethz_58u057ys6BxuEciK5P
- Deadline: 2026-11-27
- Topics: legged locomotion / humanoid robotics / manipulation / robot learning / motion planning and control
- Status: active / previously tracked
- Notes: Revalidated today from the official ETH posting. Applicants choose up to three host professors; the initial contract is one year and is described as typically extended. No newly discovered opening met the inclusion threshold in this run.

</details>
