**English** | [中文](../zh/drafts/legged-daily-2026-11-16.md)
# Legged Daily - 2026-11-16

## Summary
- A body-aligned virtual-joint interface standardizes the action and observation coordinates exposed to humanoid locomotion policies, allowing one unchanged training recipe to work across three different leg-axis layouts and reducing Unitree G1 heading drift by nearly sixfold in the authors' hardware test.
- PROOF treats unreliable depth perception as an out-of-distribution condition: its student estimates exteroceptive uncertainty, gates corrupted visual features, and falls back to proprioceptive locomotion on a real Unitree Go2.
- PoliMop places learned control policies and physics rollouts inside a kinodynamic RRT, so feasible routes reflect the selected robot-policy pair; path-guided sampling reduces planning time by up to 63% in the reported simulation experiments.
- Three practical repositories stood out: MacBook-scale G1 motion-tracker training, a reproducible Isaac Lab depth-student benchmark for G1, and a fault-tolerant wheel-legged hexapod controller. Performance figures below are author-reported unless independently reproduced.
- No new standalone dataset or newly opened position met the inclusion threshold. The previously tracked ETH RobotX PhD and postdoctoral fellowships remain active with a 2026-11-27 deadline.

<details>
<summary><strong>New Papers</strong></summary>

### Reusing Locomotion Training Recipes Across Humanoids via Body-Aligned Virtual Joints
- Link: https://arxiv.org/abs/2611.18003
- Source: arXiv
- Date: 2026-11-13
- Authors: Sol Choi, Mingon Kim, Seokin Seo, Jongeun Choi, Donghyeon Kim, Yisoo Lee
- Topics: humanoid locomotion / cross-embodiment control / action representation / reinforcement learning / Unitree G1
- Summary: Introduces a shared anatomical virtual-joint space for policy actions, joint-velocity observations, gains, and penalties, followed by a deterministic robot-specific mapping into native joint coordinates and the existing transmission stack.
- Notes: With one unchanged recipe on Unitree G1, PND Adam, and a custom humanoid, the proposed interface was the only tested representation that trained stably and tracked accurately on all three. On G1 hardware, the authors report nearly sixfold lower heading drift; the method standardizes coordinate meaning but does not remove differences in robot geometry or dynamics.

### PROOF: Perceptive Robustness via Out-of-Distribution Fallback for Legged Locomotion
- Link: https://arxiv.org/abs/2611.18305
- Source: arXiv; project page: https://syw-robotics.github.io/proof-loco/
- Date: 2026-11-13
- Authors: Siyuan Wang, Dongjie Zhu, Jinxuan Lu, Wenjun Xu, Jiankun Wang
- Topics: quadruped locomotion / depth perception / out-of-distribution detection / teacher-student learning / Unitree Go2
- Summary: Trains a privileged teacher with both perception-driven and proprioceptive fallback behavior, then distills a depth student that predicts exteroceptive uncertainty and suppresses unreliable visual features under distribution shift.
- Notes: The project demonstrates real-world Go2 parkour with a RealSense D435 under clean depth input and continued stable locomotion under heavy occlusion and strong lighting changes. The evidence is author-provided; the fallback favors graceful degradation and does not imply that blind locomotion can preserve every perception-dependent parkour skill.

### PoliMop: Policy-in-the-Loop Motion Planning in 3D Spaces for Mobile Robots
- Link: https://arxiv.org/abs/2611.18110
- Source: arXiv; project page: https://ariael21.github.io/polimop.html
- Date: 2026-11-13
- Authors: Yael Fassbind, Valentin N. Hartmann, Huang Su, Yijiang Huang, Stelian Coros
- Topics: legged motion planning / kinodynamic RRT / learned locomotion policies / physics simulation / environment modification
- Summary: Expands a kinodynamic RRT by restoring full simulator states and rolling out the selected control policy toward sampled 3D reduced states, making reachability depend directly on the robot, policy, and current scene.
- Notes: Simulations cover quadruped, humanoid, and wheeled systems; a mass-point guide path reduces reported planning time by up to 63%. Prescribed object moves can alter later reachability, but the task sequence and manipulation skills are supplied rather than discovered. The project page currently says code is coming soon.

</details>

<details>
<summary><strong>New Repos</strong></summary>

### VittorioPastore/m1mic-mlx
- Link: https://github.com/VittorioPastore/m1mic-mlx
- Category: differentiable world model / whole-body motion tracking / laptop training toolkit
- Robot Type: humanoid / Unitree G1
- Simulator: MuJoCo CPU simulation / MLX GPU learning
- Deploy: simulation training and evaluation on Apple silicon
- Summary: Trains a G1 whole-body motion tracker by learning a differentiable world model and backpropagating through imagined rollouts, while running 1,024 MuJoCo environments on Mac CPU cores and neural optimization on the integrated GPU.
- Notes: Created 2026-11-15 and MIT-licensed with stated third-party exceptions. The README reports that one M1 Pro 16 GB run reached its 40-clip LAFAN1 target after 79 minutes using 2.6 GB; this is one author-measured run, not an independent benchmark. LAFAN1-derived motions and checkpoints carry a separate non-commercial license, and no hardware deployment path is provided.

### anhoang-21/g1-depth-student-benchmark
- Link: https://github.com/anhoang-21/g1-depth-student-benchmark
- Category: depth locomotion / teacher-student distillation / reproducibility benchmark
- Robot Type: humanoid / Unitree G1
- Simulator: Isaac Lab 6.2 / Newton / MuJoCo Warp
- Deploy: simulation checkpoints and TorchScript/ONNX export
- Summary: Releases resolved configurations, metrics, teacher and student checkpoints, and exported policies for an Isaac Lab G1 student that uses proprioceptive history plus a 64×38 chest-depth image instead of the teacher's privileged terrain scan.
- Notes: Created 2026-11-16. The author reports 4.6 hours for the teacher and 13.1 active hours for the student on one 16 GB RTX 5080 Laptop GPU, with 2,048 student environments using about 13 GB. The reported scores are training-time metrics rather than a separate evaluation, the repository adds measurements and artifacts rather than a new algorithm, and no repository-level license was detected.

### abdulkadrtr/hexapod-drl
- Link: https://github.com/abdulkadrtr/hexapod-drl
- Category: reinforcement learning / hybrid wheel-legged locomotion / fault-tolerant control
- Robot Type: wheel-legged hexapod
- Simulator: MuJoCo MJX for training / CPU MuJoCo for playback
- Deploy: simulation training and interactive evaluation
- Summary: Uses one PPO policy to control 18 leg joints and four hub wheels across rolling, tripod walking, stairs, rough terrain, and randomized motor, wheel, or leg failures.
- Notes: Created 2026-11-15 and MIT-licensed, with a 300-million-step policy included. The README reports 1.25 m/s top speed, all 8×8 terrain levels without falls in its CPU-MuJoCo evaluation, and continued motion after wheel or leg failures. Terrain height samples are privileged simulation inputs unless replaced by a real sensor, and the repository does not claim hardware validation.

</details>

<details>
<summary><strong>New Datasets</strong></summary>

### No newly verified standalone dataset
- Category: dataset review
- Subject: humanoid / quadruped / locomotion / robot learning
- Access: no addition recommended
- Summary: No newly released dataset simultaneously had verifiable data access, sufficiently clear scope and licensing, and enough direct relevance to merit a standalone entry today.
- Notes: Motion files and checkpoints bundled with the selected repositories are treated as implementation dependencies or training artifacts rather than independent dataset releases.

</details>

<details>
<summary><strong>Lab / Professor Signals</strong></summary>

### Computational Robotics Lab — PoliMop
- Institution: ETH Zurich
- Homepage: https://crl.ethz.ch/
- arXiv: https://arxiv.org/abs/2611.18110
- Key Topics: legged motion planning / learned control policies / kinodynamic planning / physics simulation / environment modification
- Notes: The group is connecting global planning directly to the physical and learned capabilities of heterogeneous robot-policy pairs instead of relying on a separately learned traversability surrogate. PoliMop is especially relevant for tracking the interface between learned locomotion skills, 3D planning, and scene-changing task sequences.

### LG Electronics / KIST / Yonsei University / 1X Technologies — Body-Aligned Virtual Joints
- Institution: LG Electronics / Korea Institute of Science and Technology / Yonsei University / 1X Technologies
- arXiv: https://arxiv.org/abs/2611.18003
- Key Topics: humanoid locomotion / cross-robot policy interfaces / reinforcement learning / kinematic representations / sim-to-real
- Notes: This industry-academic collaboration is a useful signal for reusable humanoid control stacks: it isolates joint-coordinate conventions as a practical source of embodiment-specific retuning and evaluates one recipe across commercial and custom humanoids, including G1 hardware.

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
- Notes: Revalidated today from the official ETH posting. Applicants may nominate up to three RobotX professors; the position is fully funded, starts by agreement in 2027, and applications must be submitted through the online portal rather than by email.

### ETH Zurich RobotX — Postdoctoral Fellowship
- Type: Postdoc
- Location: Zurich, Switzerland
- Source: https://jobs.ethz.ch/job/view/JOPG_ethz_58u057ys6BxuEciK5P
- Deadline: 2026-11-27
- Topics: legged locomotion / humanoid robotics / manipulation / robot learning / motion planning and control
- Status: active / previously tracked
- Notes: Revalidated today from the official ETH posting. Applicants choose up to three host professors; the initial contract is one year and is described as typically extended. No newly discovered opening met the inclusion threshold in this run.

</details>
