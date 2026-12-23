**English** | [中文](../zh/notes/deepmimic.md)
# Reading Notes: DeepMimic

- Paper: [DeepMimic: Example-Guided Deep Reinforcement Learning of Physics-Based Character Skills](https://arxiv.org/abs/1804.02717)
- Authors: Xue Bin Peng, Pieter Abbeel, Sergey Levine (UC Berkeley), Michiel van de Panne (UBC)
- Status: ACM TOG 37(4), SIGGRAPH 2018. Checked arXiv v3, §§3–11 and Tables 1–6. The reward was also compared with the official code ([`SceneImitate.cpp`](https://github.com/xbpeng/DeepMimic/blob/master/DeepMimicCore/scenes/SceneImitate.cpp), [`KinTree.cpp`](https://github.com/xbpeng/DeepMimic/blob/master/DeepMimicCore/anim/KinTree.cpp)).
- Project: https://xbpeng.github.io/projects/DeepMimic/index.html · Code: https://github.com/xbpeng/DeepMimic (MIT)

## In one sentence

PPO trains a phase-conditioned policy to output PD targets. The reward measures how closely the simulated character matches a motion clip. Two training choices, reference state initialization (RSI) and early termination (ET), let the same recipe learn flips, cartwheels and spin kicks. A task reward can be added on top.

## What does the policy imitate?

- **State.** Link positions relative to the pelvis, link quaternions, and linear and angular velocities, all in a heading-aligned root frame. A **phase variable φ ∈ [0, 1]** tells the policy where it is in the clip. Task policies also receive a goal g.
- **Action.** Target angles for per-joint PD controllers: axis-angle for spherical joints and scalar angles for knees and elbows. The policy runs at 30 Hz and the simulation at 1.2 kHz (Bullet, stable PD).
- **Network.** An MLP with 1024 and 512 hidden units. Terrain tasks add a convolutional heightmap encoder (see [the network section](#network-and-terrain-input-figure-2)).
- **Reward.** r = 0.7·r^I + 0.3·r^G, where r^I = 0.65·pose + 0.1·velocity + 0.15·end-effector + 0.1·center of mass. Each term has the form exp(−k·error²).

### What does "pose" mean here?

The pose term compares **each joint's rotation relative to its parent link**. These are the generalized joint coordinates. The term does not compare Cartesian joint positions or world-frame link orientations. In the official code, `CalcPoseErr` takes the squared rotation angle of the local quaternion difference for spherical joints and the squared angle difference for revolute joints. The root (pelvis) is the only term that compares a world-frame orientation. Cartesian positions enter only through the end-effector term (hands and feet, in a heading-aligned root frame, with height measured from the ground) and the center-of-mass term.

This makes DeepMimic mostly a joint-space tracker with a few task-space corrections. Later trackers such as [BeyondMimic](https://arxiv.org/abs/2508.08241) reward link positions and orientations relative to an anchor body. That change avoids errors that accumulate along the kinematic chain [interpretation].

### The paper and the released code differ

| | Paper (§5.3) | Official code |
| --- | --- | --- |
| Weights | pose 0.65, velocity 0.1, end-effector 0.15, CoM 0.1 | pose 0.5, velocity 0.05, end-effector 0.15, **root 0.2**, CoM 0.1, then normalized |
| Root term | none | separate term on root position, rotation, linear and angular velocity |
| CoM term | CoM **position** | CoM **velocity** |

Decide which version you are reproducing before comparing numbers.

## Network and terrain input (Figure 2)

Figure 2 shows two networks. Plain imitation skills use only layers 5–7. Terrain tasks add a heightmap branch (layers 1–4) in front.

| Layer | Operation | Role |
| --- | --- | --- |
| H | heightmap around the character | terrain input |
| 1 | convolution, 16 filters of 8×8 | coarse terrain features |
| 2 | convolution, 32 filters of 4×4 | finer local structure |
| 3 | convolution, 32 filters of 4×4 | finer local structure |
| 4 | fully connected, 64 units | compresses terrain into a 64-D feature |
| s, g | character state (197-D for the humanoid, including φ) and task goal | proprioception and goal |
| 5 | fully connected, 1024 units | input is the 64-D terrain feature concatenated with s and g |
| 6 | fully connected, 512 units | |
| 7 | linear | action mean μ(s), the PD targets (36-D for the humanoid) |

- **Activations.** Hidden layers 1–6 use ReLU. The output layer is linear because actions are continuous.
- **Only the mean is learned.** The policy is π(a|s) = N(μ(s), Σ), and Σ is a fixed diagonal hyperparameter. The value network has the same structure with a single linear output V(s).
- **"Visuomotor" means a heightmap, not camera images.** H is sampled directly from the simulator on a grid centered on the character. The mixed-obstacle and dense-gap courses use a 1-D heightfield of 100 samples over 10 m. The winding balance beam uses a 32×32 map covering 3.5×3.5 m.
- **Progressive training (§9).** The networks first learn to imitate on flat ground with layers 5–7 only. The heightmap branch is then added, and training continues on irregular terrain.
- **Fusion and size.** Terrain features meet the state only once, by concatenation at layer 5. Without the heightmap branch, the humanoid network has roughly 0.74 M weights (197→1024→512→36) [estimate].
- **Not stated in the paper.** Convolution strides and padding, whether the 1-D heightfield uses 1-D convolutions, and how the new layer-5 input weights are initialized when the branch is added.

Robot-centric height scans concatenated with proprioception later became a common input for legged-robot RL [interpretation]. On hardware, the heightmap must be reconstructed from depth cameras or lidar, with noise and latency. DeepMimic reads it from the simulator.

## Why RSI and ET matter

- **RSI.** Each episode starts from a random frame of the reference. The policy sees the landing of a backflip before it can take off. With a fixed start state, a jump that cannot yet be landed lowers the return, so the policy has no reason to jump.
- **ET.** An episode ends when the torso or head touches the ground, and the remaining reward is zero. This removes the local optimum of "miming the motion while lying on the ground". It also keeps failed states from dominating the training data.
- **Table 5** (evaluated from a fixed start state without ET):

| Skill | RSI + ET | ET only | RSI only |
| --- | --- | --- | --- |
| Backflip | 0.791 | 0.730 | 0.379 |
| Sideflip | 0.823 | 0.717 | 0.355 |
| Spinkick | 0.848 | 0.858 | 0.358 |
| Walk | 0.980 | 0.981 | 0.974 |

**Caveat.** Without RSI, the backflip return looks close to the full method, but the policy never completes a flip. It only hops backward while staying upright. Return alone can hide a failed skill. Most statistics come from a single training run.

## Imitation plus a task

With both objectives, the strike policy hits 99% of targets and the throw policy 75% (Table 4). Imitation alone gives 19% and 5%. A task reward alone succeeds 55% and 93% of the time, but the motion looks unnatural. For example, the character runs toward the target holding the ball instead of throwing it.

The [main video](https://www.youtube.com/watch?v=vppFvq2quQ0&t=77s) shows the same effect for locomotion. Its "Humanoid: Run" clip is captioned "Without a reference motion, the policy develops a peculiar gait." In that clip, the character leaps forward in long strides with its arms raised and swinging, while the torso leans forward or stays nearly upright. The task is achieved, but the motion has the artifacts the introduction attributes to pure deep RL: extraneous upper-body motion, peculiar gaits and unrealistic posture. The reference clip specifies how to move, and the task reward specifies what to achieve.

## Combining multiple clips (§7, §10.2)

1. **Multi-clip reward.** Take the maximum imitation reward over k clips, r^I = max_j r^j, at every step. With one forward walk and four turning clips, a heading-following policy switches between turns and the forward walk (Figure 9). This works only for similar motions. When a sideflip and a frontflip are mixed, the policy imitates only some of the clips.
2. **Skill selector.** A one-hot goal selects which clip to imitate, and it is resampled at every cycle, so the policy has to learn every transition. The paper trains one policy on four flips and another on four jumps. Clips in a set are padded to the same period because they share one phase variable.
3. **Composite policy.** Train each skill separately. At the start of each cycle, sample the next skill with a Boltzmann distribution over the value estimates, p^i(s) ∝ exp(V^i(s)/T), with V normalized to [−1, 1] and T = 0.3. The same skill is never chosen twice in a row. Eight policies (flips, cartwheel, spinkick, roll, two get-ups) transition between each other without being trained to. After a fall, the system selects a get-up policy without any scripted switching. The value function acts as a feasibility check for the current state.

None of the three methods is evaluated quantitatively. The evidence is Figure 9 and the supplementary video, and the authors note that none has been tested on large motion libraries.

## Retargeting (§10.3)

- **Character.** The Atlas model's serial 1-DoF hip and shoulder joints are **merged into 3-DoF spherical joints**, so its topology matches the humanoid (12 vs. 13 links). Each frame's local joint quaternions are then copied from the humanoid to Atlas "without any further modification". A new policy is trained with Atlas mass (169.8 kg, about four times the humanoid), PD gains and torque limits. Atlas reaches 0.846 on run and 0.630 on backflip (Table 2). Humanoid policies applied directly to Atlas score 0.013 and 0.014.
- **Environment.** A flat-ground landing clip is adapted to a 2 m drop. A single running clip, combined with a heightmap input, crosses gaps, steps and walls. A forward walking clip follows a narrow winding beam. Atlas climbs irregular stairs, but its gait remains awkward.
- **Physics.** Spinkick and cartwheel are trained under moon gravity and reach returns of 0.792 and 0.688.

**Reading caveats.** Copying angles works only because the merged skeleton has the same topology as the humanoid. A real robot with serial joints and joint limits cannot be targeted this way. The paper does not say how root translation is handled across body sizes. The step from raw mocap to the humanoid is described only as "manually processed and retargeted". In the code, end-effector and CoM references come from forward kinematics on the target skeleton. The references are therefore self-consistent, and foot sliding or penetration is left for RL to absorb.

## Robustness and cost

- Pushes are applied to the pelvis for 0.2 s in the middle of a cycle, increasing in 10 N steps (Table 6). The run policy withstands 720 N forward pushes, and the spinkick policy withstands 690 N forward and 600 N sideways. No perturbations are used during training. The authors attribute the robustness mainly to exploration noise from the stochastic policy.
- A humanoid skill typically needs about 60 million samples, or about 2 days on an 8-core CPU, without a GPU (supplementary material). Each skill is trained separately.

## Limitations stated by the authors

- The phase advances linearly with time, so the policy cannot change the timing of the motion. This limits recovery.
- Multi-clip integration has not been shown on large motion libraries.
- PD gains need manual tuning for each character. The state-similarity metric and reward weights are also hand-designed.
- Training is slow and done skill by skill. All results are in simulation.

## How later work builds on this [interpretation]

- **Kept.** RSI, ET, exponential tracking rewards and PD targets as actions remain standard in trackers such as [BeyondMimic](https://arxiv.org/abs/2508.08241) and [SONIC](https://arxiv.org/abs/2511.07820).
- **Replaced.** Future reference frames or motion encoders replace the phase variable, and one general tracker replaces per-skill training. Retargeting methods that use IK and optimization, such as [GMR](https://arxiv.org/abs/2510.02252) and [OmniRetarget](https://arxiv.org/abs/2509.26633), replace angle copying. Time-warping methods ([STMR](https://arxiv.org/abs/2404.11557), [DTMR](https://arxiv.org/abs/2609.38617)) address the fixed-phase limitation.
- **Echoed.** The max-over-clips reward foreshadows [AMP](https://arxiv.org/abs/2104.02180)'s clip-agnostic style reward. Value-based skill selection resembles the learned gate in [StableMimic](stablemimic.md), except that StableMimic continuously blends expert actions.

## Check your understanding

Without RSI, the backflip policy reaches 0.730 of normalized return but never flips. Which reward terms can still score well during a small backward hop, and what metric would expose the failure?

## Related notes

- [Dynamics-aware vs. kinematic retargeting](dynamics-vs-kinematic-retargeting.md)
- [SuperMimic](supermimic.md), [StableMimic](stablemimic.md)
