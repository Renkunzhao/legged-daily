**English** | [中文](../zh/notes/supermimic.md)
# Reading Notes: SuperMimic

- Paper: *SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model*
- Authors: Qiayuan Liao, Yiyang Shao, Junfeng Long, Kevin Zakka, Roberto Horowitz, Pieter Abbeel, Koushil Sreenath (UC Berkeley)
- Link: https://arxiv.org/abs/2610.28480 (notes based on v3, 2026-11-19)
- Venue: CoRL 2026
- Project: https://supermimic.github.io
- Master-list entry: [papers.md](../papers.md)
- Reading status: main text (Sections 1–6) read; appendices only consulted where referenced.

## One-paragraph summary

SuperMimic trains a general humanoid motion tracker by backpropagation-through-time (BPTT) through a learned, differentiable world model, instead of model-free PPO in a simulator. The world model is fit online from logged transitions of a standard rigid-body simulator (MuJoCo Warp), and it is trained in the same loop as the policy. Because every motion is executed by the same robot under the same physics, one dynamics model amortizes learning across the whole motion library. On one H100 for 3 hours it surpasses the return of the public SONIC checkpoint (128 GPUs × 7 days), and the policy transfers to a physical Unitree G1.

## Key concepts

- **Differentiable world model**: a neural network that predicts the next state from the current state and action. It is a fast, differentiable stand-in for the simulator, not a replacement for sim-to-real.
- **Imagined rollouts + BPTT**: the policy rolls out a short horizon $H$ inside the world model, and the gradient of the accumulated reward is propagated back through time to the policy.
- **Critic**: a value function that bootstraps returns beyond the imagined window, so the horizon can be short.
- **Encoder–decoder policy**: goal encoders map a goal (reference motion, velocity command, …) to a latent $z$; one shared decoder maps $z$ and proprioception to joint actions.
- **Return-based reset sampling**: simulator episodes reset to points of the motion library where the policy currently earns low return (1 s bins).
- **Normalized prediction error**: each state channel is divided by a predefined nominal error before computing the mean-squared error.

## Main results (as reported)

| Claim | Evidence |
| --- | --- |
| Surpasses SONIC on one GPU | 1 H100 × 3 h exceeds the public SONIC checkpoint's return (0.90) on 129,514 BONES-SEED motions (264 h); > 1000× fewer GPU-hours and > 50× less wall clock |
| Few failures | 25 / 129,514 failed motions vs 179 for SONIC; 0 failures after 9.8 h on two GPUs |
| Cost grows slowly with data | Dataset sweep at 1 / 7 / 40 / 264 h: GPU-hours to the target return grow slowly; 8-step prediction error stays within 0.007–0.011 |
| Controlled PPO comparison (LAFAN1, 40 clips, 2.45 h) | SuperMimic reaches 0.82 in 1.2 h on one GPU; PPO-Sim with identical library, observations, reward, terminations, randomization and network size stays at 0.60 / 0.70 / 0.72 after 18 h on 1 / 4 / 8 GPUs |
| Rollouts are fast | World model > 10× faster than MuJoCo Warp at 2k–16k parallel envs, 62× at 64k (forward only) |
| Gradients are efficient | On the LAFAN1 walk/run/sprint subset, SuperMimic matches the best PPO-on-world-model return (PPO-WM) with ~64× fewer imagined steps |
| Critic shortens the horizon | Without a critic, training fails at $H \le 16$; with a critic, $H = 16$ works and $H = 32$ is fastest; $H = 128$ is slower and ends lower |
| Critic changes behavior | Under 0.5–4 m/s velocity pushes in a static T-pose, the critic policy recovers within 0.5–2.4 s; the no-critic policy keeps stumbling or falls |
| Real robot | Qualitative G1 demos: skipping jump, side roll, 90° flip, in-place 360° flip |
| Downstream interface (preliminary) | An RL-trained velocity encoder beats a distillation baseline on 650 of 672 step commands (median relative error 0.16 vs 0.49); distillation falls on 7 fast-turn commands; one seed each |

## Reading caveats

1. **The SONIC comparison is confounded.**
   - Rewards differ: SONIC adds anti-shake (head and wrist angular velocity), undesired-contact and feet-acceleration penalties, while SuperMimic removes the self-collision penalty and lowers the joint-limit weight from −10 to −2.
   - Simulators differ: SONIC is trained in Isaac Lab (PhysX) but scored in MuJoCo.
   - Training objectives differ: SONIC also trains multimodal encoders.
   - So the per-group failures in Table A.8 (SONIC fails all 44 flips and all 22 side rolls) cannot be attributed to BPTT versus PPO alone.
2. **The 21k GPU-hour figure is SONIC's largest configuration.** SONIC's own compute sweep also trains on 16 and 32 GPUs (about 2k and 9k GPU-hours, all to 50k iterations), so the "1000×" ratio is measured against the top of that sweep.
3. **The cleanest evidence is the LAFAN1 PPO-Sim comparison** (same library, reward and randomization). Its PPO baseline is BeyondMimic's configuration on MuJoCo Warp, not SONIC's pipeline.
4. **"Scaling laws" are enabled, not measured.** The paper argues that cheap runs make scaling-law studies affordable; it sweeps only dataset length (4 points) and does not fit a scaling law.
5. **The real-robot evaluation is qualitative**: four motions, no quantitative tracking error or repeated-trial success rates.
6. **The downstream interface study is small**: one seed per method, simulation only, and the distillation baseline was never trained on random velocity commands.

## Limitations stated by the authors

- Multi-interface training is understudied: the velocity reward updates only the velocity encoder, so concurrent training is equivalent to training it afterwards.
- The world model learns only from simulator transitions; real-robot data and differentiability-based system identification are left for future work.
- Flat ground only; terrain and object interaction are ongoing work.

## Related notes

- [MorphMimic](morphmimic.md): cross-embodiment extension that shares one world model and one policy across humanoids.
- [∇Mimic](nablamimic.md): argues that SuperMimic's gain comes from using derivatives, and replaces the world model with exact simulator gradients.
