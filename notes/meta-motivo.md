**English** | [中文](../zh/notes/meta-motivo.md)
# Zero-Shot Whole-Body Humanoid Control via Behavioral Foundation Models

Andrea Tirinzoni, Ahmed Touati, Jesse Farebrother, Mateusz Guzek, Anssi Kanervisto, Yingchen Xu, Alessandro Lazaric, Matteo Pirotta

[ICLR 2025](https://arxiv.org/abs/2504.11054) · 2025-04-15 · [Code](https://github.com/facebookresearch/metamotivo)

**Reading status** — Checked the model, Figure 2 and evaluation setting in the [paper](https://arxiv.org/html/2504.11054v1).

## What does a demonstration teach?

A reward can specify a travel speed while leaving posture and arm swing open. Many gaits earn the same score. Meta Motivo uses unlabeled motion clips to favor behaviors that resemble those of people. The controller still needs an instruction that selects which behavior to perform.

## Reading Figure 2

1. **Forward-backward representations (FB).** Imagine choosing an action and then following a particular behavior. The forward map $F$ helps describe which states the agent will visit over time. The backward map $B$ encodes candidate states. Their inner product approximates discounted occupancy relative to a sampling distribution. See the [original FB paper](https://arxiv.org/abs/2103.07945).
2. **Behavior vector $z$.** The policy sees the current observation and a vector selecting a behavior. Encoding a desired pose, aggregating a moving window of poses, and weighting states by a reward provide different ways to specify a task.
3. **Conditional policy regularization (CPR).** Encode a demonstration to obtain a behavior vector. A discriminator compares demonstrated and policy-generated states together with the associated vector. This encourages the policy to produce motion appropriate for that particular instruction. A discriminator looking only at states could reward a natural walk even when the instruction calls for running.

## What the results cover

The authors report reward optimization, goal reaching and motion tracking without a new training run per task. The humanoid is a simulated character with an SMPL skeleton. AMASS supplies motion examples. The result concerns reuse across tasks on this character. Transferring human poses to a robot with different joints raises a separate correspondence problem.

**Reading check.** Can a controller look human while ignoring a command? Yes. That is why the conditioning variable in Figure 2 matters. Continue with [BFM-Zero](bfm-zero.md) to see what changes on a physical robot.
