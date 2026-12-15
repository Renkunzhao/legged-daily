**English** | [中文](../zh/notes/nablamimic.md)
# Reading Notes: ∇Mimic (NablaMimic)

- Paper: *∇Mimic: Ultra-Efficient Humanoid Control with Differentiable Simulation*
- Authors: Weyl Lu, Yubei Chen (UC Davis)
- Link: https://arxiv.org/abs/2610.41654 (v1 2026-10-30; notes based on v2, 2026-11-27)
- Project: https://sailab.ai/nablamimic/
- Code: https://github.com/sailab-ai/NablaMimic and https://github.com/sailab-ai/NablaEngine
- Master-list entry: [papers.md](../papers.md)
- Reading status: abstract, introduction, related work, and the engine, method-overview, experiment and limitation sections skimmed with a focus on the simulator; appendix B (engine details) read.

## One-paragraph summary

∇Mimic trains a humanoid motion tracker with **exact gradients of the simulator itself**, not with a learned world model. Its reading of [SuperMimic](supermimic.md) is that the gain comes from using derivatives at all, and the world model is the price paid to make them bounded and cheap. Exact contact gradients have two obstacles: rare unbounded samples (contact dynamics is not differentiable everywhere) and cost (the adjoint has to replay the contact solve). ∇Mimic bounds the samples with per-sample median-relative clipping and regression onto action targets; a custom engine, NablaEngine, removes the cost.

## The simulator: NablaEngine

- **Custom, single-robot engine**: it is a GPU re-implementation of MuJoCo's dynamics specialized to the mjlab Unitree G1 model (free base, 29 actuated hinge joints, 31 bodies, 502 contact pairs among capsules, spheres and the floor, self-collision included).
- **Physics follows MuJoCo**: recursive Newton–Euler and composite rigid-body algorithms; soft-constraint contact (`solref`/`solimp`) with **pyramidal** friction cones; joint limits, dof friction loss, actuator force limits; Newton solver with exact line search (10 iterations); `implicitfast` integrator; 4 × 5 ms substeps per 20 ms control step; PD position actuators. Per-world foot friction and torso center-of-mass offsets support domain randomization.
- **Kernel design**: the kinematic tree, contact pairs and actuator layout are fixed at compile time. One world maps to one GPU warp, with state in shared memory and registers; the forward step is two fused kernels per substep, and the adjoint of a whole control step is a single megakernel that replays a compact tape.
- **Hand-derived adjoint**: kinematics, collision, constraint solve and integration are differentiated by hand. The constraint solve is differentiated through its optimality conditions with the discrete decisions (contact set, active constraints, actuator clamps) held fixed, so the gradient is the exact derivative of the step almost everywhere, not a smoothed gradient across contact changes.
- **Defined where the derivative is not**: near vanishing self-contact distance and nearly parallel capsules (below about 1 mm / 2°), geometric derivatives are frozen; on force-saturated actuators the damping term is kept.
- **Accuracy**: forward step matches float64 MuJoCo to $8.5\times10^{-7}$; gradients match float64 finite differences to $10^{-5}$ median relative error; the forward pass is bitwise deterministic.
- **Speed** (4096 G1 worlds, one RTX PRO 6000): forward step 1.23 ms (5.0× faster than MuJoCo Warp); step plus gradient 1.78 ms (11.8× faster than the open pull request that adds an adjoint to MuJoCo Warp).

Forward time per control step for other engines, as reported (4096 G1 worlds, forward only):

| Engine | ms / control step | Full contact gradient? (per the paper) |
| --- | --- | --- |
| NablaEngine | 1.23 | yes |
| MuJoCo Warp | 6.2 | not in any release; adjoint in an open pull request |
| Isaac Lab + Newton | 12.9 | differentiable mode holds the contact normal fixed |
| Isaac Lab + PhysX | 27.5–54.1 | no |
| MuJoCo C (16-thread CPU) | 34.7 | finite differences only |
| MJX | 255 | forward-mode only on this model |

## Method in brief

- **Diagnosis**: on the same trajectories, exact and world-model gradients agree on the bulk of each batch and differ only in the largest samples, where the exact derivative can be unbounded (single samples up to $6.5\times10^{24}$ times the median without the engine's rules). One such sample dominates a batch-mean gradient; this is why prior first-order methods such as SHAC explode on whole-body control.
- **Per-sample median-relative clipping** at every step of the backward pass bounds those samples while keeping direction (9–21% of samples rescaled per update).
- **Multistep regression onto gradient-derived action targets**: the policy regresses onto improved actions whose step size is fixed in physical units (radians), so each target is bounded regardless of gradient scale, and each costly simulated window is reused.

## Results (as reported; LAFAN1, 40 clips, one policy, one RTX PRO 6000, scored on MuJoCo Warp)

| Method | Result |
| --- | --- |
| ∇Mimic | 0.866 (SuperMimic's reported 3-hour score) in 5.3 min; plateau 0.929 at 78 min; no seed falls on any clip from 57 min |
| SuperMimic official code, trained in NablaEngine physics | plateaus at 0.838 |
| InstantTrack (open-source world-model tracker), same physics and GPU | plateau 0.890 after 2.6 h; ∇Mimic reaches it in 17 min |
| PPO, BeyondMimic configuration | 0.721 after 6 h; below 0.82 in three 13–17 h runs |
| SHAC | stops on exploding gradients within minutes; 0.820 after 3 h with guards relaxed |

- **Engine vs algorithm**: running ∇Mimic on the MuJoCo Warp adjoint pull request gives overlapping curves per update; NablaEngine is 4.7× faster per hour. The engine changes speed, not learning.
- **Hardware**: two earlier-recipe policies ran unchanged on a G1, playing five training clips (a walk, three dances, a fighting sequence; 9–35 s) in seven trials without a fall; 3.9° RMS joint error; a slack safety strap was used.

## Reading caveats

1. **The SuperMimic comparison is in ∇Mimic's physics.** SuperMimic's official code was retrained in NablaEngine physics (self-collision, pyramidal cones) and reached 0.838, below SuperMimic's own reported 0.866; the gap may reflect the changed setup or reproduction details.
2. **Small scale**: LAFAN1 only (about 2.45 h of motion); larger libraries such as BONES-SEED are not yet trained.
3. **Hardware evidence is limited**: training clips only, earlier recipes, no highly dynamic motions.
4. **Single robot, flat ground**: a new robot needs its own compile-time specialization and hand-derived adjoint; uneven terrain needs height fields and more collision types.
5. **Gradients across contact changes are not smoothed**: discrete decisions are held fixed, so behavior near frequent contact switching depends on the clipping heuristic.

## Related notes

- [SuperMimic](supermimic.md): surrogate gradients through a learned world model.
- [MorphMimic](morphmimic.md): SuperMimic shared across several humanoids.
