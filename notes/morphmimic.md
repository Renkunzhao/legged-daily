**English** | [中文](../zh/notes/morphmimic.md)
# Reading Notes: MorphMimic

- Paper: *MorphMimic: Morphology-Conditioned World Model and Policy Sharing Across Humanoids*
- Authors: Lizhi Yang, Fengze Xie, Yuyang Wang, Lu Gan, Yisong Yue, Aaron D. Ames (Caltech and collaborators)
- Status: technical report draft (PDF metadata: "Independent cross-embodiment extension of SuperMimic; technical report draft", 2026-10-25); no arXiv listing found as of 2026-12-15
- Project: https://lzyang2000.github.io/morphmimic
- Code: https://github.com/lzyang2000/morphmimic
- Master-list entry: [papers.md](../papers.md)
- Reading status: Sections I–II read, Section III in progress. Checked data preparation, hardware experiments and release notes.

## One-paragraph summary

MorphMimic extends [SuperMimic](supermimic.md) from one robot to several humanoids (Unitree G1, AgiBot X2 Ultra, Booster T2). It trains **one** differentiable world model and **one** tracking policy that take the embodiment as input. A canonical joint and body layout maps all robots to a common coordinate system, and a physical descriptor of actuation, geometry and mass conditions the world model, the policy decoder and the critics. Latent motion commands are aligned across robots, and a five-point encoder (pelvis, two ankles, two wrists) reproduces those commands for teleoperation. Shared configurations stay within 0.02 mean return of single-robot specialists, and the unified policy runs dance, walking and real-time teleoperation on a physical G1.

## Key concepts

- **Canonical layout**: common joint slots and tracked-body slots. Each robot's joint order, axis direction, sign and zero offset are mapped onto them; canonical actions are mapped back per robot.
- **Physical descriptor $m_b$**: a vector of actuation (gains, effort limits), geometry (segment lengths, hip width, torso height) and mass (total, leg and arm subtree) features, scaled to $[-1, 1]$ across robots. It is appended to the world model, critic and decoder inputs; the decoder is additionally modulated by FiLM: $\tilde h_\ell = h_\ell \odot (1 + \Gamma_\ell m_b + \mu_\ell) + B_\ell m_b + \nu_\ell$, initialized at zero.
- **Latent command alignment**: for paired clip frames, each robot's latent is pulled toward the cross-robot mean with a stop-gradient on the mean: $L_{\text{align}} = \frac{1}{N_a}\sum_i \lVert z_i^b - \mathrm{sg}(\bar z_i) \rVert_2^2$ (weight $\beta_a = 0.05$, 1024 pairs). Only the encoder output is aligned; execution is left to the morphology-conditioned decoder (an idea taken from X-WBC).
- **Five-point interface**: a second encoder takes pelvis, ankle and wrist targets and learns to match its robot's full-motion latent, so sparse VR-style targets drive every robot through the same decoder.
- **Position-free goals**: reference targets are expressed in a heading frame of the reference pelvis, so deployment needs only joint encoders and the IMU (no global position estimate).
- **What is shared vs robot-specific**: shared — world model, encoders, decoder and critic weights, latent space; robot-specific — normalization statistics, reference motion library, replay buffer, reset sampler, joint map and descriptor.

## Data source

- All three robots use the same human source: BONES-SEED.
- G1 uses the dataset's provided G1 retargets. X2 Ultra and T2 are retargeted with NVIDIA's SOMA Retargeter (120 Hz, resampled to 50 Hz, feasibility filters and soft joint limits), giving 128,981 X2 and 129,048 T2 clips from 129,398 sources.
- Evaluation uses the 128,786 clips common to all three libraries, so every clip has corresponding frames on all bodies (which the latent alignment relies on).
- All three simulated bodies expose 29 policy joints; X2 and T2 have two extra head joints outside the policy. Compiled masses: 33.3 kg (G1), 43.5 kg (X2), 42.0 kg (T2).

The [preparation scripts](https://github.com/lzyang2000/morphmimic/tree/main/tools/soma_retargeter) use G1 clip IDs to select matching human SOMA BVH files. Those human poses supply the IK targets for X2 and T2.

## Main results read so far

- Four sharing configurations: per-robot specialists, shared world model, shared policy, and fully unified (world model + policy + critics).
- Every shared configuration stays within 0.02 mean return of its specialist on all six robot–interface pairs; the largest gap is 0.018 (G1 five-point, unified).
- Cost: the unified run takes 5 h 26 min and 16.3 GPU-hours on three H100 NVL GPUs; the three specialists use 13.9 GPU-hours in total. Both use 4096 environments per robot and 40,000 iterations.
- Hardware: dance, walking and teleoperation on a physical G1 only.

The [v0.1 release](https://github.com/lzyang2000/morphmimic/releases/tag/v0.1) contains one ONNX policy and per-robot configuration files. The [README](https://github.com/lzyang2000/morphmimic#pretrained-policy) identifies it as a 60,000-iteration run with the G1 weak-waist configuration (`g1_amber`). The paper’s hardware demonstration used the 40,000-iteration policy.

## Positioning (Section II)

| Line of work | Examples | MorphMimic's stated difference |
| --- | --- | --- |
| Cross-embodiment policies | Hardware-conditioned policies, URMA, multi-embodiment locomotion with extreme randomization (50 robots), XHugWBC, MS-PPO | Whole-body tracking rather than locomotion; fixed semantic joint layout instead of attention over arbitrary joint sets |
| Cross-embodiment whole-body tracking | Any2Any (pretrain then adapt), X-WBC (shared backbone, robot-specific encoders/decoders) | Encoders and decoder fully shared; robots distinguished only by the descriptor |
| World models across bodies | PWM, MS-HGNN, QWM (morphology-conditioned world model for quadrupeds), WestWorld | State-space world model shared across humanoids and differentiated through to train a tracking policy |

## Reading caveats so far

1. **"No loss from sharing" is not "gain from sharing".** Results show that one model fits three robots with at most 0.018 lower return, at about 17% more total compute. Positive transfer between robots is a motivation in the introduction, not a demonstrated result (so far).
2. **Alignment to the mean may hurt outliers.** With more or more different robots, the mean is dominated by the majority, and a robot whose "same motion" is executed differently is pulled toward others' codes. The paper has three similar 29-DoF robots and no ablation that removes the alignment loss.
3. **The fixed 29-slot layout excludes robots with fewer joints** (e.g., a humanoid without waist pitch or with fewer wrist joints) unless missing joints are masked; the paper does not address this.
4. **Adding a robot likely means retraining jointly**; whether incremental addition works is not yet checked in these notes.
5. **The report is a draft** and has not been peer reviewed.

## Related notes

- [SuperMimic](supermimic.md): the single-robot method MorphMimic builds on.
- [∇Mimic](nablamimic.md): exact simulator gradients instead of a world model.
- [CanonMimic](canonmimic.md) evaluates zero-shot transfer with online retargeting.
