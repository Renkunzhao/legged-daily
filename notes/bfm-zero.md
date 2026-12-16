**English** | [中文](../zh/notes/bfm-zero.md)
# BFM-Zero: A Promptable Behavioral Foundation Model for Humanoid Control Using Unsupervised Reinforcement Learning

Yitang Li, Zhengyi Luo, Tonghe Zhang, Cunxi Dai, Anssi Kanervisto, Andrea Tirinzoni, Haoyang Weng, Kris Kitani, Mateusz Guzek, Ahmed Touati, Alessandro Lazaric, Matteo Pirotta, Guanya Shi

[ICLR 2026](https://arxiv.org/abs/2511.04131) · 2025-11-06 · [Project](https://lecar-lab.github.io/BFM-Zero/) · [Code](https://github.com/LeCAR-Lab/BFM-Zero)

**Reading status** — Checked [v2, §§2–3 and Figure 3](https://arxiv.org/html/2511.04131v2). Read [Meta Motivo](meta-motivo.md) first for the forward-backward (FB) idea.

## One policy, three kinds of prompt

Think of raising a hand. A goal describes the final posture. A motion prompt also describes the path to that posture. A reward can instead value hand height across many possible postures. The policy receives a vector $z$ and its sensor history. The difference lies in how $z$ is obtained.

| Input | Simplified inference rule from §2 | What to notice |
| --- | --- | --- |
| Goal state | $z_g=B(s_g)$ | The target must be expressible in the state features that the backward map accepts. |
| Motion | $z_t=\sum_{k=0}^{H} B(s_{t+k})$ | The window moves forward with time. Within one window a sum alone loses order. |
| Reward | $z_r=\mathbb{E}_{s\sim\rho}[r(s)B(s)]$ | The paper estimates this from sampled replay states. Coverage matters. |

The notation suppresses additional observation inputs. $B$ maps states to vectors. $H$ is the look-ahead horizon and $\rho$ is the sampling distribution. A motion prompt needs future reference states, which affects latency in live use.

## How does the policy learn?

The policy objective combines three signals. The FB value measures how well the action serves the prompt. A second critic estimates a style return from a discriminator conditioned on behavior. A third handles penalties such as undesirable robot behavior. Training can use privileged state in critics while the deployed actor relies on sensor history and the prompt.

## Reading the experiments

- Section 3 uses 40 LAFAN1 motions retargeted to Unitree G1. The simulation runs at 200 Hz and the policy at 50 Hz. The authors also demonstrate control on G1 hardware.
- Figure 3 averages joint position error over the motion for tracking and over the episode for goal reaching. Reaching the pose late can still give a large average error even if the final pose is accurate.
- For additional adaptation the authors search over prompts using simulator trials, including cross-entropy search for a pose. Network parameters can stay fixed while the inference budget increases. Keep these results separate from direct zero-shot inference.

**Reading check.** “Zero-shot” concerns specifying a new task. It does not imply that training used raw human skeletons. Compare the short imagined rollouts in [SuperMimic](supermimic.md) with FB's long-run state occupancy.
