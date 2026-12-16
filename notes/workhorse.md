**English** | [中文](../zh/notes/workhorse.md)
# Workhorse: Learning Robust Whole-Body Humanoid Loco-Manipulation from Human Data

Songbo Hu, Qiayuan Liao, Yufeng Chi, Kevin Zakka, Yakun Sophia Shao, Pieter Abbeel, Koushil Sreenath

[arXiv](https://arxiv.org/abs/2610.09117) · 2026-10-06 · [Project](https://hybridrobotics.github.io/workhorse/)

**Reading status** — Checked the [v2 paper](https://arxiv.org/html/2610.09117v2), especially the recording setup, §IV-C.1 and box transport results.

## Follow one box lift through the system

The demonstration records poses of the torso, both wrists and both feet. A pose includes position and orientation. The planner learns to predict these five poses using egocentric vision and proprioception. A reinforcement learning controller learns separately to follow them. At deployment the planner supplies the controller's commands.

Five poses leave choices open. Several elbow angles and shoulder configurations can put a wrist at the same place. This explains why the following uses of inverse kinematics (IK) matter.

| Stage | Information used | Purpose |
| --- | --- | --- |
| Recording | Live robot IK preview | Flag unreachable hand positions so the demonstrator can adjust. |
| Command | Five recorded poses with fixed offsets | Preserve task geometry. The tracker scores torso and wrists in the world frame and feet relative to the torso. |
| Training | IK with stance feet flat | Provide a 14-link style target, initialize episodes and support image editing. |

The authors distinguish this IK from trajectory retargeting because it neither rescales the motion nor enforces temporal consistency. Adjacent IK solutions can jump. Such poses can still serve as hints about posture without being suitable for direct replay.

## Reading the result

The authors show box transport on a real G1. The reported **77%** completion rate without pushes and **64%** with 40 N·s pushes come from a simulated replica of the room. For another simulated humanoid, both policies were retrained on the same demonstrations. The second experiment tests reuse of recordings across bodies, with retraining.

**Reading check.** Which information could disappear from the deployed command path yet still shape the robot's posture during learning? Compare the teacher in [RoboGhost](roboghost.md).
