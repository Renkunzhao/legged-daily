**English** | [中文](../zh/drafts/legged-daily-2026-11-14.md)
# Legged Daily - 2026-11-14

## Summary
- A CU Boulder / Notre Dame team documents failure modes around independent safety layers and emergency stops on a full-size Unitree H1-2, arguing that force authority should be granted in graduated stages rather than treated as a binary permission.
- SPARC proposes the Unitree A2-W as a shared RoboCup rescue platform and releases initial datasets, simulation assets, and a modular navigation/perception source snapshot to lower the hardware barrier for rescue-autonomy research.
- PolyMorphWBC uses short-horizon end-effector trajectories as the task interface for quadrupedal mobile manipulation, coordinating base and arm motion across multiple arm morphologies and demonstrating extended-reach execution on a Go2-ARX5.
- Three useful official repositories surfaced: SuperMimic's differentiable-world-model trainer, BlinkMimic's minute-scale G1 tracker recipe, and the STAR Explorer RoboCup source collection; all performance figures below remain author-reported unless independently reproduced.
- No new high-confidence opening was verified. The expired LAAS-CNRS PhD remains proposed for removal, and the tracked Menlo locomotion posting now returns 404 and should be rechecked or removed.

<details>
<summary><strong>New Papers</strong></summary>

### Runtime Safety and Emergency Stops on a Full-Size Humanoid: Deployment Lessons and a Case for Graduated Force Authority
- Link: https://arxiv.org/abs/2611.15928
- Source: arXiv
- Date: 2026-11-11
- Authors: Max Conway, Yutong Zhang, Allen Devaraj, William Xie, Alessandro Roncone, Nikolaus Correll
- Topics: humanoid safety / emergency stops / runtime monitoring / force authority / Unitree H1-2
- Summary: Describes an independent safety layer for an open-source H1-2 autonomy stack that enforces joint and freshness limits, then uses deployment failures to show why an immediate torque-removing stop can itself create dangerous falls.
- Notes: In the authors' standing push tests, the model-predictive lower-body controller did not recover and every trial required the operator to press the e-stop; walking also exceeded limits originally tuned for manipulation. The paper's graduated-force-authority proposal is a governance and system-design argument, not a validated replacement safety controller.

### SPARC: RoboCup Standard Platform for Autonomous Rescue Competition with Initial Datasets, Software, and Simulation Environments
- Link: https://arxiv.org/abs/2611.15443
- Source: arXiv; IEEE SSRR 2026
- Date: 2026-11-11
- Authors: Yuezhong Wang, Bichi Zhang, Zhongli Yin, Pingcong Li, Raimund Edlinger, Sören Schwertfeger
- Topics: wheeled-legged rescue robotics / benchmark / autonomous navigation / perception / simulation / Unitree A2-W
- Summary: Introduces a RoboCup Rescue standard-platform track built around the Unitree A2-W, with benchmark environments, initial competition datasets, simulation assets, and a released autonomy software snapshot.
- Notes: The official competition page states that navigation code sharing is mandatory for top teams and that manipulators are optional. The associated repository explicitly describes itself as a source-organization release rather than a validated one-command deployment.

### PolyMorphWBC: Whole-Body Control from End-Effector Trajectories for Quadrupedal Mobile Manipulation across Arm Morphologies with Extended Reach
- Link: https://arxiv.org/abs/2611.15117
- Source: arXiv
- Date: 2026-11-11
- Authors: Heng Li, Yang Li, Yifan Duan, Ren Fang, Matao Duan, Wenhao Yu, Lu Zhang, Jianmin Ji, Yanyong Zhang
- Topics: quadrupedal mobile manipulation / whole-body control / morphology conditioning / end-effector trajectories / extended reach
- Summary: Uses previewed short-horizon end-effector trajectories to coordinate quadruped-base motion with arm-specific inverse kinematics, conditioning the coordinator on URDF-derived arm morphology so one hierarchy can transfer across four 6-DoF arm families.
- Notes: The authors report 93.95% completion on held-out Isaac Lab trajectories and morphologies, lower MuJoCo tracking error than UMI-on-Legs, and language-conditioned extended-reach pick-and-place on a physical Go2-ARX5 using trajectories from pi_0. These results were not independently reproduced, and no official code repository was identified in this review.

</details>

<details>
<summary><strong>New Repos</strong></summary>

### HybridRobotics/supermimic
- Link: https://github.com/HybridRobotics/supermimic
- Category: reinforcement learning / differentiable world model / motion tracking / toolkit
- Robot Type: humanoid / Unitree G1
- Simulator: MuJoCo / mjlab / MuJoCo Warp
- Deploy: simulation training / browser demo / hardware demonstrations
- Summary: Official Apache-2.0 implementation of SuperMimic, which jointly trains a differentiable world model and a whole-body motion-tracking policy rather than differentiating through the simulator.
- Notes: The repository was created on 2026-11-10 and provides G1 task configurations plus training and playback commands, while depending on the sibling `mjlab_research` repository. The project page reports surpassing SONIC's released return after 3 hours on one H100 and zero failed benchmark motions after 9.8 hours on two GPUs, with real-G1 demonstrations; these are author-reported training-set coverage results, not independent validation or motion generalization.

### fuyichen0725/blinkmimic
- Link: https://github.com/fuyichen0725/blinkmimic
- Category: differentiable world model / motion tracking / training toolkit
- Robot Type: humanoid / Unitree G1
- Simulator: MuJoCo / mjlab / MuJoCo Warp
- Deploy: simulation training / ONNX export / simulation playback
- Summary: MIT-licensed research implementation that accelerates one-policy G1 motion tracking through structured world-model updates, evaluation-guided resets, learning-rate scheduling, and extensive CUDA-graph capture.
- Notes: The repository includes reproducibility scripts, per-seed evaluation tooling, tests, data download, ONNX export, and explicit hardware/software requirements. Its README reports training all 40 retargeted LAFAN1 clips to the stated strict threshold in a mean 3.38 minutes on one RTX 4090; the released data-derived assets are restricted to non-commercial research use, and no physical-robot deployment procedure is provided.

### STAR-Explorer-Robotics/Robocup_system
- Link: https://github.com/STAR-Explorer-Robotics/Robocup_system
- Category: autonomous navigation / perception / planning / simulation assets / toolkit
- Robot Type: wheeled-legged / Unitree A2-W
- Simulator: MuJoCo / ROS 2
- Deploy: source snapshot / simulation assets / hardware interfaces
- Summary: Official ShanghaiTech STAR Explorer source collection accompanying SPARC, covering localization, terrain processing and planning, path following, mission control, perception, and a Unitree SDK2 robot interface.
- Notes: The release includes representative configurations, provenance documentation, selected inference assets, and four RoboCup/LRC terrain assets. The maintainers explicitly say the reorganized snapshot has not been validated as a complete runnable deployment; there is no overriding repository-wide license, and some imported license declarations remain incomplete or inconsistent.

</details>

<details>
<summary><strong>New Datasets</strong></summary>

### ICRA 2026 LRC Arena Dataset
- Link: https://doi.org/10.5281/zenodo.23002951
- Category: field logs / benchmark
- Subject: quadruped / Unitree A2 Pro / rescue arena
- Content: two competition-run ROS 2 bag sequences covering six and three benchmark lanes, plus two high-resolution colored point clouds of the flat and inclined arena configurations; approximately 5.17 GB total
- Format: ROS 2 bag archives / colored point clouds / zip
- Access: open
- License: CC BY 4.0
- Summary: Real-world Unitree A2 Pro sensor recordings from the IEEE ICRA 2026 Legged Robot Challenges, including LiDAR, IMU, and robot-state streams for navigation, localization, SLAM, mapping, and terrain-aware planning research.
- Notes: The scanner point clouds provide map-level reference geometry, but the release does not include continuous ground-truth robot trajectories. This dataset is linked by the SPARC paper and was published on Zenodo on 2026-09-27; it was newly curated in this run rather than newly uploaded today.

</details>

<details>
<summary><strong>Lab / Professor Signals</strong></summary>

### Correll / Roncone humanoid-safety collaboration
- Institution: University of Colorado Boulder / University of Notre Dame
- arXiv: https://arxiv.org/abs/2611.15928
- Lab / Department: CU Boulder Department of Computer Science / Notre Dame Aerospace and Mechanical Engineering
- Key Topics: humanoid safety / runtime monitoring / emergency stops / model-predictive control / responsible autonomy
- Notes: Max Conway, Yutong Zhang, Allen Devaraj, William Xie, Alessandro Roncone, and Nikolaus Correll connect full-size humanoid deployment experience with independent safety supervision and questions of force authority. This is a useful source network for practical humanoid safety work where conventional e-stop behavior conflicts with balance preservation.
- Students and Representative Works:
  - [Max Conway](https://arxiv.org/abs/2611.15928) — [Runtime Safety and Emergency Stops on a Full-Size Humanoid](https://arxiv.org/abs/2611.15928)

### STAR Explorer Robotics / Sören Schwertfeger — SPARC release
- Institution: ShanghaiTech University / University of Applied Sciences Upper Austria
- Homepage: https://rrl.robocup.org/sparc/
- arXiv: https://arxiv.org/abs/2611.15443
- GitHub: https://github.com/STAR-Explorer-Robotics/Robocup_system
- Lab / Department: Key Laboratory of Intelligent Perception and Human-Machine Collaboration, ShanghaiTech University / Smart Automation and Robotics, FH Upper Austria
- Key Topics: rescue robotics / wheeled-legged autonomy / navigation / perception / benchmarking / simulation
- Notes: The team is turning ICRA Legged Robot Challenge and RoboCup Rescue experience into a common A2-W benchmark, an initial dataset, terrain assets, and a documented software snapshot. Its combination of competition rules, open-source requirements, and standardized sensors makes it a high-value source for reproducible field autonomy.
- Students and Representative Works:
  - [Yuezhong Wang](https://arxiv.org/abs/2611.15443) — [SPARC](https://arxiv.org/abs/2611.15443)

</details>

<details>
<summary><strong>Job Signals</strong></summary>

### No newly verified opening
- Type: PhD / RA / Internship / Research Engineer / Postdoc
- Source: official-source review
- Deadline: unknown
- Topics: humanoid / quadruped / locomotion / robot learning
- Status: watching
- Notes: No new legged-robotics opportunity with sufficiently complete, current, and verifiable official details was identified in this run. Existing active/watch entries remain unchanged except for the stale-item checks below.

### Proposed Removal / Stale Item — LAAS-CNRS Gepetto Team, PhD in Humanoid Robotics: Safe Reinforcement Learning
- Current Status: expired / no longer actionable
- Reason: The application deadline was 2026-07-31, and the official CNRS offer is no longer actionable. This previously proposed removal is still pending confirmation.
- Source Checked: https://emploi.cnrs.fr/Offres/Doctorant/UPR8001-OLISTA-018/Default.aspx?lang=EN

### Proposed Removal / Stale Item — Menlo Research / Cyclotron locomotion team
- Current Status: stale / official posting unavailable
- Reason: The tracked Ashby job URL returned 404 during today's official-source check. The role should be removed unless a current official replacement posting can be found.
- Source Checked: https://jobs.ashbyhq.com/menlo/b900cda7-1d4e-44c2-810d-3e5322ea1102

</details>
