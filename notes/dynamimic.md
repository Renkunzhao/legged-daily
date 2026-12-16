**English** | [中文](../zh/notes/dynamimic.md)
# Reading Notes: DynaMimic

- Paper: [DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking](https://arxiv.org/abs/2611.32944v2)
- Authors: Chaoyue Xing, Linyi Huang, Yiting He, Yixuan Yin, Siqi Hou, Yi Zhang, Liyuan Pan, Miaomiao Liu, Daqi Liu
- Status: arXiv preprint, v2 dated 2026-12-13
- Resources: [Project](https://xccyue.github.io/DynaMimic-site/) · [Code](../repos.md#dynamimic) · [A3 data and licensing](../datasets.md#dynamimic-a3) · [Paper index](../papers.md#dynamimic-a-physics-informed-world-model-for-humanoid-motion-tracking)
- Reading status: Checked §§3–4 and Appendices A–C against the A3 implementation at commit `635a385`.

## What does the network learn?

In the paper’s A3 comparison, [SuperMimic](supermimic.md) predicts 35 velocity increments. **DynaMimic predicts forces and uses rigid-body dynamics to compute the resulting motion.** This gives the network a direct training signal for how the load shifts between links during a change of support. The physical A3 runs only the tracking policy. The authors demonstrate getting up from the floor, a cartwheel and a box vault.

[Figure 2 and §3](https://arxiv.org/pdf/2611.32944v2#page=4) separate three stages.

1. **Collect.** MuJoCo Warp records states, actions and contact labels in 2,048 parallel environments. Each 20 ms control period contains four 5 ms simulator steps.
2. **Fit the world model.** Starting from a replay state, predict seven transitions under recorded actions. Supervise the predicted states and contact wrenches at each transition.
3. **Train the actor.** Freeze the world-model weights and let the policy choose actions for 32 imagined steps (0.64 s). Gradients of the return flow through the integrator and force predictor to the actions. The critic estimates the remaining return.

## Where do the contact labels come from?

The [recorder](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/tasks/phys_contacts.py) measures the net ground contact on each of 15 links, including the wrists, knees and torso. Each label contains a 3D force and a 3D moment. Move the moment from the contact point $c$ to the link origin $p_b$ before comparing it with the prediction. Links without contact have zero targets.

$$
n_b^\star=n_c^\star+(c-p_b)\times F^\star,\qquad
\mathcal L_{\rm WM}=\mathcal L_{\rm state}+\mathcal L_{\rm wrench}+10^{-3}\mathcal L_{\rm res}.
$$

The [loss implementation](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/learners/phys_learner.py#L50-L74) combines state error, direct wrench supervision and a penalty on the residual generalized force. Force and moment errors are normalized by $mg$ and $0.1\,\mathrm{m}\cdot mg$, respectively. The 35 residual components have no separate labels. The penalty averages their squares after dividing each by 5.

One network call produces $4\times15\times6+35=395$ values. The four sets of wrenches can vary within the control period. The residual stays fixed. [Equation (3)](https://arxiv.org/pdf/2611.32944v2#page=4) enforces nonnegative vertical force and limits horizontal force by $\mu F_z$. The bound uses world vertical, which matters on slopes.

## How does the GPU advance thousands of trajectories?

For the floating base and 29 actuated joints, each sample requires a $35\times35$ solve. [The training script](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/train.sh#L36-L40) uses batches of 1,024 for fitting the model and 2,048 for the policy. Trajectories run in parallel. Successive steps of each trajectory depend on the preceding state.

- [Rigid-body terms](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/phys_backend/dynamics.py#L202-L330). Forward kinematics processes links at the same tree depth together. Subtree sums assemble composite inertias, bias forces and the generalized effect of contact. The [Triton tree kernel](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/phys_backend/tree_ops.py) accumulates from children to parents. Its backward pass propagates gradients from parents to children.
- [Integration](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/phys_backend/model.py#L259-L316). Express moments about a common origin, then average wrench samples 1–2 and 3–4 separately. Each pair drives one semi-implicit Euler update with $\Delta=10$ ms. The following notation matches the implementation of Eq. (5).

$$
A=M+\Delta B,\qquad
b=\tau_{\rm act}+\tau_{\rm pass}+\sum_j J_j^\top\bar\lambda_j+\tau_{\rm res}-h,\qquad
Ax=b.
$$

The mass matrix $M$ couples the base and joints. Each $J_j^\top$ maps the mean wrench $\bar\lambda_j$ on link $j$ into generalized forces. The bias $h$ includes gravity and velocity-dependent forces. $B$ accounts for passive damping and the velocity feedback of unsaturated actuators. Use the solved acceleration $x$ to update $v^+=v+\Delta x$, then advance the configuration with $v^+$.

**One factorization serves both substeps.** [Appendix B.2](https://arxiv.org/pdf/2611.32944v2#page=12) specifies that the second update recomputes actuator forces using the new state, while reusing the initial kinematics, $M$, $h$, Jacobians and actuator saturation mask. This approximation lets both solves share the Cholesky factor of $A$. Rapid changes in configuration or saturation are useful cases for checking its accuracy.

## Why does the gradient survive `A.detach()`?

The [integrator](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/phys_backend/model.py#L296-L311) computes $L$ from a detached copy of $A=LL^\top$ and also passes the original $A$ to a custom autograd operation. Differentiating $Ax=b$ gives $A\,dx=db-(dA)x$. For an incoming gradient $g=\nabla_x\mathcal L$, the backward pass solves one adjoint system and returns a symmetric matrix gradient.

$$
A^\top u=g,\qquad
\nabla_b\mathcal L=u,\qquad
\nabla_A\mathcal L=-\tfrac12(ux^\top+xu^\top).
$$

Because $A$ is symmetric positive definite, the adjoint solve reuses $L$. The gradient returned for $A$ reaches the configuration through $M(q)$. See the [PyTorch implementation](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/phys_backend/spd_solve.py) for the algebra. The [CUDA FP32 path](https://github.com/AgibotTech/Dynamimic/blob/635a38501fbf0ee56e60ded9a1ee4f780cbbfa11/supermimic/src/supermimic/phys_backend/fixed_spd.py) uses one Triton program per 35-dimensional system and fuses the adjoint solve with the matrix gradient. PyTorch performs the Cholesky factorization.

## What improved, and at what cost?

[Appendix C.3](https://arxiv.org/pdf/2611.32944v2#page=13) estimates **5 hours for DynaMimic and 4 hours for SuperMimic** on one H800 for 40,000 LAFAN1 training cycles. That works out to about 450 and 360 ms per cycle, or 25% more elapsed time. The world models have 2.755M and 8.745M parameters, respectively. These estimates cover the full training loop. They do not isolate the solver cost or measure time to equal accuracy.

| Evaluation | SuperMimic | DynaMimic |
| --- | ---: | ---: |
| [Table 1](https://arxiv.org/pdf/2611.32944v2#page=7), 60 full LAFAN1 motions, global MPJPE | 1,284.42 mm | 1,045.39 mm |
| Same motions, pelvis-relative MPJPE | 41.52 mm | 39.62 mm |
| [Table S5](https://arxiv.org/pdf/2611.32944v2#page=14), full motions, global MPJPE over three seeds (mean ± sample SD) | 1,263.62 ± 102.67 mm | 1,149.00 ± 49.34 mm |
| Table S4, step 32 prediction error under identical A3 SONIC actions | 70.70 mm | 33.57 mm |

- **Metric and sample choice matter.** The abstract’s 18.6% reduction comes from Table 1. The reduction computed from the three-seed means is about 9.1%. Global MPJPE includes accumulated path drift across 14 tracked links. Subtracting pelvis position gives a smaller gap. The 15 candidate contact links serve a different purpose.
- **Prediction and tracking answer different questions.** Table S4 compares each model with the simulator on 920 windows completed by SONIC. It controls the action sequence. Lower prediction error alone does not establish accurate policy gradients.
- **[Ablations and terrain](https://arxiv.org/pdf/2611.32944v2#page=8).** On short LAFAN1 segments, MPJPE rises from 240.63 mm to 248.64 mm without wrench supervision and to 277.50 mm without forward dynamics. With matching local height maps, DynaMimic reduces MPJPE by 14.9% on A3 Parkour and 10.8% on GRAIL. Both evaluations use the training reference libraries.
