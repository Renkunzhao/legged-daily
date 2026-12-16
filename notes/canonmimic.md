**English** | [中文](../zh/notes/canonmimic.md)
# Reading Notes: CanonMimic

- Paper: [CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids](https://arxiv.org/abs/2612.17317)
- Authors: Gaoxiang Zhao, Geng Chen, Lingjie Liu
- Status: arXiv preprint, 2026-12-10
- Project: [Interactive demo](https://canonmimic.github.io/). The site lists code and trained weights as forthcoming as of 2026-12-16.
- Reading status: method, data and experiments checked against [Sections IV–V and Table II](https://arxiv.org/pdf/2612.17317#page=4).

## What transfers to a new humanoid?

The same policy tracks motions on a new body without additional policy training. It still needs a description of that body and a reference motion in its joint coordinates. The authors train one policy, world model and critic across 15 template robots and 19 variants of each template. The resulting 300 bodies vary in geometry, mass, actuation and joint arrangements.

## Four interface rules

1. Fix the action scale for each joint role using the median across templates. The same policy output then produces the same angular offset for that role.
2. Read gravity and angular velocity at the pelvis and express joint angles relative to a common zero pose.
3. Put the base origin midway between the hip joints and use the pelvis orientation.
4. Express body properties in relative units. For example, divide lengths by leg length and torque limits by body weight times leg length.

The policy embeds each joint’s description as a token. Attention combines information across the kinematic tree. The world model and critic use a separate whole-body vector.

## Motion data and online IK

The authors filter [BONES-SEED](https://huggingface.co/datasets/bones-studio/seed) with SONIC’s keyword list and hold out 7% of the captured clips. Training uses 120,700 clips (246 h). Each evaluation robot tracks the same 9,049 eligible held-out clips. Access requires accepting the dataset’s `bones-seed-license`.

An A40 retargets motions online using GPU inverse kinematics while an L40S trains the tracker. Section V-A leaves the input format, solver implementation and grouping of different robot topologies unspecified. [MorphMimic](morphmimic.md) prepares separate motion libraries offline.

## Reading Table II

All rows below use 3,000 policy updates. The authors train the MorphMimic network in their own pipeline. The percentages are means over 16 unseen simulated humanoids.

| Row | Policy network | Training bodies | Rules | Seeds | Success |
| --- | --- | ---: | --- | ---: | ---: |
| 2 | MorphMimic | 300 | None | 3 | 69.9% |
| 4 | MorphMimic | 300 | 1–3 | 1 | 90.2% |
| 6 | CanonMimic | 300 | None | 1 | 77.8% |
| 7 | CanonMimic | 15 | 1–4 | 1 | 75.8% |
| 8 | CanonMimic | 300 | 1–4 | 3 | 94.4% |

**The 4.2 percentage point gap between rows 4 and 8 combines several changes.** Row 8 uses a different policy network, per-joint descriptors and rule 4. The seed counts also differ. Table II cannot isolate the contribution of rule 4 alone.

The 16 unseen robots comprise eight validation robots used for training decisions and eight test robots. Row 8 averages 96.6% on validation and 92.3% on test. All experiments are in simulation.

## Related notes

- [MorphMimic](morphmimic.md) shares a tracker across three known humanoids.
- [SuperMimic](supermimic.md) trains a tracker through a learned world model.
