**English** | [中文](../zh/notes/imitating-animals.md)
# Reading Notes: Learning Agile Robotic Locomotion Skills by Imitating Animals

- Paper: [Learning Agile Robotic Locomotion Skills by Imitating Animals](https://arxiv.org/abs/2004.00784)
- Authors: Xue Bin Peng, Erwin Coumans, Tingnan Zhang, Tsang-Wei Edward Lee, Jie Tan, Sergey Levine (Google Research, UC Berkeley)
- Status: RSS 2020 (Best Paper Award per the project page). Checked arXiv v3, §§IV–VIII and Appendix Tables I–V.
- Project: https://xbpeng.github.io/projects/Robotic_Imitation/index.html · Code: [motion_imitation](../repos.md#motion_imitation) (Apache-2.0) · Data: [MANN Dog Motion Capture](../datasets.md#mann-dog-motion-capture)

## In one sentence

The paper brings [DeepMimic](deepmimic.md)-style imitation to a real quadruped. Dog mocap is retargeted to a Unitree Laikago with keypoint IK. A tracking policy is trained in PyBullet with randomized dynamics. On hardware, only a dynamics latent z is searched, using about 50 trials per skill.

## Stage 1: kinematic retargeting (§IV)

Keypoints on the feet and hips of the dog are paired with points on the robot. IK solves every frame:

$$
\min_{q_{0:T}}\sum_t\sum_i\|\hat x_i(t)-x_i(q_t)\|^2+(\bar q-q_t)^\top W(\bar q-q_t)
$$

The second term pulls each pose toward a default pose $\bar q$ with per-joint weights $W$.

DeepMimic copied local joint rotations, which requires matching skeletons. Matching keypoint positions instead handles a dog and a robot with different skeletons, and the resulting angles automatically respect the robot's own joint structure. Playing a clip backward produces backward gaits. Artist animations are also used.

## Stage 2: motion imitation (§V)

| | DeepMimic | This paper |
| --- | --- | --- |
| State | full link state plus **phase φ** | last 3 poses (IMU root orientation and local joint angles) and last 3 actions. **No root position**, because it is hard to estimate on hardware |
| Reference input | phase | **4 future reference poses** $\hat q_{t+1},\hat q_{t+2},\hat q_{t+10},\hat q_{t+30}$, about 1 s ahead |
| Action | PD targets | PD targets, **low-pass filtered** before execution |
| Reward | pose, velocity, end effector, CoM | pose 0.5, velocity 0.05, end effector 0.2, **root pose 0.15, root velocity 0.1** |

- Future reference frames replace the phase variable, which addresses one of DeepMimic's stated limitations [interpretation]. Later trackers such as BeyondMimic also condition on future references.
- The reward is closer to DeepMimic's **released code**, which has a root term, than to the DeepMimic paper.
- The main text does not mention reference state initialization or early termination.
- The policy runs at 30 Hz. Each skill uses about 200 million simulated samples with PPO, one policy per skill.

## Stage 3: domain adaptation (§VI)

**Training.**

- Six dynamics parameters μ are randomized (Table I): mass, inertia, motor strength, motor friction, latency and lateral friction.
- An encoder $E(z|\mu)=\mathcal N(m(\mu),\Sigma(\mu))$ maps μ to a latent z, and the policy is $\pi(a|s,g,z)$. The encoder has layers of 256 and 128 units; the policy and value networks have 512 and 256.
- An **information bottleneck** limits how much z can carry about μ:

$$
\max\ J-\beta\,\mathbb E_\mu\big[D_{KL}(E(\cdot|\mu)\,\|\,\mathcal N(0,I))\big]
$$

  This keeps the policy from overfitting to an exact μ, which may not exist for the real robot.
- The value function receives μ directly, an asymmetric actor-critic.

**Deployment.** The policy is frozen and only z is searched on the robot with advantage-weighted regression (Algorithm 1). The search starts from $\mathcal N(0,I)$. Each iteration samples one z, runs one episode, weights stored samples by $\exp((R-\bar v)/\alpha)$ and refits the Gaussian. About 50 real trials of 5–10 s are used, and the final mean becomes $z^*$.

**Choosing β.** A larger β gives a more robust policy that changes less after adaptation. A smaller β gives a less robust policy that gains more from adaptation. The paper uses $\beta=10^{-4}$. Compared with no bottleneck, it performs better both before and after adaptation (Figure 10).

## Results

**Real robot** (appendix, normalized return, 3 seeds × 5 episodes = 15 trials per method):

| Skill | No randomization | Randomization only | Before adaptation | **After adaptation** |
| --- | --- | --- | --- | --- |
| Dog Pace | 0.128 | 0.350 | 0.395 | **0.827** |
| Dog Trot | 0.171 | 0.471 | 0.237 | **0.593** |
| Dog Spin | 0.098 | 0.209 | 0.121 | **0.751** |
| Dog Backwards Trot | 0.072 | 0.120 | 0.167 | **0.656** |
| Turn | 0.108 | 0.410 | 0.594 | **0.606** |
| Hop-Turn | 0.174 | 0.478 | 0.493 | **0.518** |
| Running Man | 0.149 | 0.430 | 0.488 | **0.503** |
| Dog Backwards Pace | 0.067 | **0.421** | 0.401 | 0.390 |
| In-Place Steps | 0.822 | **0.845** | 0.771 | 0.778 |
| Side-Steps | 0.541 | **0.782** | 0.310 | 0.710 |

- Adaptation gives the best return on 7 of 10 skills. For simple stepping, randomization alone is enough. Policies trained without randomization fail on most skills.
- In simulation with nominal dynamics, all methods score about the same (0.54–0.95). The differences appear only on hardware.
- **Speed.** Dog Trot reaches 1.08 m/s and backward trot 1.20 m/s. The manufacturer's fastest gait reaches about 0.84 m/s.
- **Hop-Turn** turns 90° in the air even though the source animation is not physically correct.
- **Failure.** Running Man requires walking forward in place while moving backward. The policy keeps its feet on the ground and shuffles backward instead.
- **Out-of-distribution simulation.** Over 100 environments sampled from wider ranges, the adaptive Dog Pace policy exceeds a return of 0.6 in 50% of them, versus 38% for the randomization-only policy.

## Limitations

**Stated by the authors.** Large jumps and runs were not achieved because of hardware and algorithm limits. The learned behaviors are less stable than the best hand-designed controllers. Learning from video is left for future work.

**Reading caveats.**

- Variance is large (for example, 0.395 ± 0.277 for Dog Pace before adaptation) with only 15 trials per method.
- Each skill needs about 50 hardware trials, and each trial needs a measured return. That requires tracking errors against the reference on hardware. The paper does not explain how root position is measured during adaptation.
- The appendix text calls Table V the real-robot results, but the captions label Table IV as real-robot and Table V as simulation. The numbers above follow the captions.
- Retargeting matches only foot and hip positions, ignoring dynamics and contact. RL must absorb whatever is physically infeasible, as in DeepMimic.

## Data and code

- **Dog mocap.** The clips come from the dataset released with Mode-Adaptive Neural Networks ([MANN](https://doi.org/10.1145/3197517.3201366), SIGGRAPH 2018). See [MANN Dog Motion Capture](../datasets.md#mann-dog-motion-capture) for access and the CC BY-NC 4.0 terms attached to the copy in motion_imitation.
- **Code.** [motion_imitation](../repos.md#motion_imitation) includes the keypoint IK script (`retarget_motion.py`, with configurations for Laikago, A1 and Vision60), joint-position exports of the dog clips, Laikago reference motions for the ten skills and pretrained policies for pace, trot and spin. `retarget_motion.py` records which frame range of each source file each skill uses.

## How later work builds on this [interpretation]

- **Kept from DeepMimic.** Exponential tracking rewards, PD actions, PPO, one policy per skill.
- **New here.**
  1. Keypoint IK retargeting for skeletons that do not match, an early form of what [GMR](https://arxiv.org/abs/2510.02252) does for humanoids.
  2. Future reference frames instead of a phase variable.
  3. Low-pass filtering, observation history and a state without root position, for hardware.
  4. Latent dynamics adaptation for sim-to-real. Later work more often estimates the latent online from history, as in [RMA](https://arxiv.org/abs/2107.04034), or uses teacher-student distillation, so no hardware search is needed.
- **Open problem.** Large jumps remained out of reach. Closing the sim-to-real gap for highly dynamic motion is the problem later work such as [ASAP](https://arxiv.org/abs/2502.01143) addresses.

## Check your understanding

Why does the information bottleneck improve performance *before* adaptation, when z is just sampled from the prior?

## Related notes

- [DeepMimic](deepmimic.md)
- [Dynamics-aware vs. kinematic retargeting](dynamics-vs-kinematic-retargeting.md)
