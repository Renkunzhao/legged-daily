**English** | [中文](../zh/notes/roboghost.md)
# From Language to Locomotion: Retargeting-free Humanoid Control via Motion Latent Guidance

Zhe Li, Cheng Chi, Yangyang Wei, Boan Zhu, Yibo Peng, Tao Huang, Pengwei Wang, Zhongyuan Wang, Shanghang Zhang, Chang Xu

[arXiv](https://arxiv.org/abs/2510.14952) · 2025-10-16

**Reading status** — Checked [arXiv v2, Figure 2](https://arxiv.org/pdf/2510.14952v2#page=4) and [§3.3](https://arxiv.org/pdf/2510.14952v2#page=5). The author order above follows arXiv.

## Read the diagram twice

**Deployment.** A motion generator turns text into a vector representing motion. The student receives this vector, proprioception and recent observations. It denoises an action rather than decoding a full human motion sequence. This removes an online conversion step and lets the student react to the robot's current state.

**Training.** Figure 2 includes a retargeted dataset. The teacher trains with PPO to track reference motions and receives privileged simulator information. Its mixture of experts combines several action predictions. The student visits states in simulation, and the teacher supplies target actions at those states. This matters when the student has drifted off the demonstrated path.

## What does the experiment establish?

The authors report lower deployment latency and demonstrate language-conditioned locomotion on hardware. A student that works without explicit joint references at inference can still inherit the teacher's supervision. Separately accounting for teacher training and online computation is essential when comparing methods.

**Reading check.** For each input in Figure 2, mark whether the teacher, the student, or both see it. Then compare [Workhorse](workhorse.md), where full-body poses also enter through the reward and reset procedure.
