**English** | [中文](../zh/notes/stablemimic.md)
# Reading Notes: StableMimic

- Paper: [StableMimic: Smooth Human-Like Recovery for Humanoid Motion Tracking - Learning Beyond the Tracking Distribution for Structured Post-Fall Behavior](https://arxiv.org/abs/2608.02385)
- Authors: Weihao Wu, Ming Huang, Ruofei Liu, Jinglei Nie, Shuxiang Guo, Chunying Li (Southern University of Science and Technology)
- Status: arXiv preprint, 2026-08-03. Checked v1, §§III–IV and Tables II–V.

## What happens to the dance command during a fall?

The command clock keeps running. Both experts see the live command and four frames of observation history. The gate sees only proprioception and previous actions. It continuously blends the two experts’ joint-target means. A low pose that matches the commanded dance still receives a tracking label during training.

[Table II and Eq. (2)](https://arxiv.org/pdf/2608.02385#page=3) explain how a policy learns to get up without receiving an explicit get-up command.

1. Sample tracking and recovery resets equally. Perturb states along human get-up demonstrations, including prone, supine and intermediate poses.
2. During recovery, compare the simulated successor state with the next hidden get-up frame. The live command remains visible but contributes no tracking reward in this phase. The critic has access to the active reference. The actor’s get-up slots stay zero.
3. Near the terminal get-up pose, introduce the command reward over 1.5 seconds. The gate receives auxiliary supervision during PPO training. At deployment, horizontal translation is realigned to the recovered pose while the command retains its heading and phase.

## What counts as recovery?

[Section IV](https://arxiv.org/pdf/2608.02385#page=5) requires getting up and resuming the command without resetting the policy or command. Each method faces the same 100 horizontal torso pushes in MuJoCo, 25 per direction at 525–575 N for 0.2 seconds. Trials last 20 seconds. Post-fall motion and load statistics use the first three seconds after the fall. Pelvis displacement extends to recovery or trial end.

- **Tracking.** Across the retargeted LAFAN1 dances, the dual-expert policy achieves 28.53 mm mean per-body position error versus 32.66 mm for the wider single MLP. The metric removes global translation and heading drift.
- **Recovery.** [Table IV](https://arxiv.org/pdf/2608.02385#page=7) reports 100/100 for both StableMimic and KungFuAthlete, and 98/100 for the single MLP. StableMimic has the lowest values on six of seven motion and load measures. BFM-Zero has the lowest joint-target change rate.
- **Hardware.** [Figure 8](https://arxiv.org/pdf/2608.02385#page=8) shows separately trained dance and standing policies on G1. These qualitative demonstrations do not establish a hardware success rate or certify safety.

## Related code

[SuperReMimic](../repos.md#superremimic) adds reference tracking errors to its gate. The community implementations cover [mjlab with released weights](../repos.md#lessonllabstablemimic), [the SuperMimic world model](../repos.md#toonasinensisstablemimic-supermimic) and [Isaac Lab](../repos.md#1231lisettestablemimic_replicate). Check the command interface, push timing and resumption criterion before comparing results.
