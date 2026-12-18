**English** | [中文](../zh/notes/dynamics-vs-kinematic-retargeting.md)
# Reading Notes: Dynamics-Aware vs. Kinematic Motion Retargeting

- Scope: Comparative synthesis of 20 arXiv papers and 1 open-source reproduction (`blinkReactor`) examining when dynamics-aware motion retargeting improves over kinematic retargeting for humanoid, quadruped, and dexterous-hand tracking.
- Status: Compiled 2026-12-18 from published arXiv PDFs and the `blinkReactor` README. All numbers and quoted phrases come from the cited sources; cross-paper groupings, comparisons, and methodological caveats are marked as **[inference]** where they reflect reader synthesis rather than authors' claims.

## Conventions

- **Own reference**: tracking error measured against the reference produced by the retargeter itself, rather than against the human motion or a shared reference.
- **Kinematic retargeters** referenced as baselines across the corpus: GMR, PHC, OmniRetarget, PhySINK, SoMa-RT, and Unitree's LAFAN1 retarget.

## 1. Corpus overview (21 sources)

| Source | Type | Robots / Simulator | Key reported result | Main reading caveat |
| --- | --- | --- | --- | --- |
| [DDR](https://arxiv.org/abs/2605.23762) | Task-space CEM-MPC | H1-2, G1, R1 / MuJoCo (Hydrax), Isaac Lab | Contact mismatch 17.9% → 8.1% vs. GR (Table III); ACCAD pelvis <10 cm 55.8% vs. 31.1% vs. IDR-J (Table II) | Headline compares two dynamic methods; on G1 kung-fu GR beats DDR (63.7 vs. 75.4 mm, Table IV); no success/fall rate or torque stats |
| [DTMR](https://arxiv.org/abs/2609.38617) | Dense MPPI + per-step timing | G1, R1, H1-2, T1, Go1 / MuJoCo Warp | −13.4% median tracking error vs. SoMa-RT across 4 humanoids (Table III); ~19× faster than STMR | Own reference on training clips; no dynamics-without-retiming ablation **[inference]**; 80–100× clip duration on RTX 4090 |
| [ReActor](https://arxiv.org/abs/2605.06593) | Bilevel RL + target offsets | G1, Lima, ANYmal D / Isaac Sim | 0.00 self-/ground-penetration; 97.45% G1 downstream RL success vs. 89.93% GMR (Table 4); ~6.5 h on 1 GPU | Uses residual root force during retargeting; own reference in Table 4 with no closeness-to-human metric |
| [SMR](https://arxiv.org/abs/2610.29169) | RL physics experts → causal Transformer | G1 / mjlab (eval) | Closed-loop success 97.0% vs. 90.0% GMR on 400 motions (Table 3); E-MPJPE 0.080 vs. 0.115 m | On GMR targets alone, physics adds 1.5–3 pts **[inference]**; all 400 test motions were in expert training pools; distillation reintroduces 1.79% self-collision |
| [NMR](https://arxiv.org/abs/2603.22201) | Clustered RL experts → CNN–Transformer | G1 / MuJoCo (collision), BeyondMimic | 0 joint jumps >0.5 rad (vs. 56 GMR); self-collision 0.87% vs. 1.91% (Table III); higher short-clip success (Table IV) | Joint jumps already drop 56 → 2 without RL physics **[inference]**; Table IV omits `NMR w/o RL`; test set stated as 82 in text vs. 92 in Table IV |
| [RoboForge](https://arxiv.org/abs/2603.17927) | Human diffusion + kinematic repair + annealed sampling PD | G1 / physics sim (unnamed) | Frozen BeyondMimic success 89.51% → 90.14% → 93.75% (kinematic) → 96.20% (+ dynamics) (Table 3) | Dynamics adds 2.45 pts after kinematic repair; own reference; no human-deviation metric or sampling compute cost reported |
| [SPARK](https://arxiv.org/abs/2603.11480) | Skeleton calibration + KTO/ID/KDTO | G1 (+ 4 humanoids for IK) / Isaac Lab | IK error 9.37 → 1.60 cm on G1 vs. GMR (Table I); faster convergence on edited jump & side flip (Figs. 7–8) | Dynamics evidence is learning curves on 2 motions, 1 robot, no table/seeds/solve times; baseline for flip is KTO |
| [OmniTrack](https://arxiv.org/abs/2602.23832) | Privileged RL rollouts → deployable tracker | G1 / Isaac Lab, MuJoCo | Penetration 20.3%/67.7% → 0.0% (Table I); 40-clip LAFAN1 push success 88.18% → 92.57% scored vs. raw ref (Table A.8); 17 consecutive real side flips | Stage 2 adds rollout-derived contact/smoothness rewards **[inference]**; unseen KIT gain is small (96.88% vs. 96.52–96.56%, Table II) |
| [TrackBack](https://arxiv.org/abs/2612.16392) | Backprop through frozen tracker + world model | G1 / MuJoCo (eval) | EMDB G-MPJPE 344.40 (geometry-only) → 316.85 mm (−27.54 mm, Table 1); 2.17 ms/clip | Simulation only; completion counts barely change (492 → 500 of 541 EMDB; 1,942 → 1,944 of 2,232 LaFAN1); gains taper over 20–30 s |
| [STMR](https://arxiv.org/abs/2404.11557) | Constrained spatial + Bayesian temporal opt. | A1, Go1, Go2, AlienGo, B2 / MuJoCo, Isaac Gym | 48.7 mm DTW tracking error vs. 88.4 mm without retiming & 154.2 mm spatial only (Fig. 6); enables B2 backflip | Source motions elongated 2× beforehand; foot sliding removed by kinematic stage (73.92 → 0.34 mm, Table IV); max 3 time segments |
| [HuMBLE](https://arxiv.org/abs/2610.10489) | Kinematic retarget + Froude time scale + RL teacher | Atlas R1/D1, G1 / Isaac Lab, MuJoCo | Deploys steerable locomotion across 3 humanoids using kinematic retargets scaled by `1/sqrt(scale)` | Retargeting not evaluated standalone; time-scaling benefit asserted without ablation |
| [Dexify](https://arxiv.org/abs/2611.41056) | Differentiable world model policy | XHAND, Sharpa Wave (hands) / MuJoCo Warp | 69.4% train / 51.0% zero-shot conversion in 15.3 GPU-h vs. 49.4% for SPIDER in 111 GPU-h (Table 2) | Non-legged; main results use 4× finger torque limits; at real limits zero-shot drops to 31.0% vs. 42.4% SPIDER (Table 17) |
| [blinkReactor](https://github.com/RoboticsResearchHubVN/blinkReactor) | ReActor + differentiable world model | G1 / mjlab, MuJoCo Warp | 11,296 AMASS clips (42 h) in 8.5 h on 1 RTX 5090; adding friction/self-collision cuts self-penetration 26.8% → 0.6% | No kinematic baseline in tables; retains residual root wrench (removing it collapsed training); sim only |
| [GMR](https://arxiv.org/abs/2510.02252) | Kinematic (Mink IK) | G1 / Isaac Sim, MuJoCo | 14/21 LAFAN1 clips >98% success across all kinematic retargeters; Unitree ≥99.83%, GMR ≥98.63% on 19/21 (Table I) | Compares kinematic retargeters only; single-clip policies on 1 robot and 1 dataset |
| [PHUMA](https://arxiv.org/abs/2510.26236) | Physics-aware curation + PhySINK (constrained IK) | G1, H1-2 / Isaac Sim (hardware) | PHUMA Test success: IK 52.8%, GMR 61.7%, SINK 76.2%, PhySINK 79.5% (Table 3); Humanoid-X filtering 50.6% → 87.0% (Table 2) | Shape-adaptive IK accounts for most of the gain (61.7% → 76.2%) over physical terms (76.2% → 79.5%) **[inference]**; residual artifacts remain |
| [OmniRetarget](https://arxiv.org/abs/2509.26633) | Kinematic interaction mesh (Drake) | G1 (+ H1, T1 retarget) / Drake + RL | Robot–object success 82.20% vs. 50.83% GMR; robot–terrain 94.73% vs. 78.94%; LAFAN1 100% for both Unitree & OmniRetarget (Table II) | Kinematic only; delegates dynamics to RL (wall flip required relaxing termination threshold to 0.5 m) |
| [SuperMimic](https://arxiv.org/abs/2610.28480) | Differentiable world-model tracker | G1 / MuJoCo Warp | 25 failures on 129,514 training clips in 3 h (1 GPU) and 0 in 9.8 h (2 GPUs) on G1-retargeted BONES-SEED (Table A.8) | Training coverage without DR/noise; no end-effector termination; paper does not state how the BONES-SEED G1 retarget was generated |
| [DynaRetarget](https://arxiv.org/abs/2602.06827) | Incremental-horizon sampling TO | G1 + objects / MuJoCo, mjlab | Refinement success 76.8% vs. 37.9% SPIDER on 285 clips (Table III); downstream RL 97.09% vs. 79.41% OmniRetarget on 8 clips (Table V) | Body keypoint error unchanged (3.67 vs. 3.57 cm) — gain is in object tracking **[inference]**; ~20 s per motion-second on 112-core CPU |
| [SPIDER](https://arxiv.org/abs/2511.09484) | Physics-in-the-loop sampling opt. | 9 embodiments (hands + humanoids) / Isaac Gym, Genesis, MuJoCo Warp | Humanoid open-loop AMASS error 6.2° → 0.75° vs. GMR (Table 2); enables humanoid box grasp where kinematic policy fails (Fig. 7) | Humanoid comparison is open-loop rollout error (own reference **[inference]**); hardware demos are arm–hand only |
| [KDMR](https://arxiv.org/abs/2603.09956) | Multi-contact whole-body TO (CasADi/Pinocchio) | G1 / MJLab (BeyondMimic) | Global body error −38.1% (walk) and −46.8% (twist) vs. GMR over 100 rollouts (Table I) | Only 2 force-plate motions; own reference; 88.6–282.4 s per 800 frames vs. 7–10 s GMR; no GRF comparison in results despite abstract |
| [IKMR](https://arxiv.org/abs/2509.15443) | Graph-conv dual AE + RL fine-tuning | G1 / physics sim (unnamed) | ~5,000 fps throughput (Table I); fine-tuning cuts joint acc 30.20 → 29.15 rad/s² and jerk 456.60 → 435.37 rad/s³ (Table II) | Smoothness changes are −3.5% / −4.6% **[inference]**; named artifacts unmeasured; no downstream tracking comparison |

## 2. Claimed benefits of dynamics-aware retargeting

Grouping of sources under each benefit and selection of the strongest evidence reflect reader synthesis **[inference]**; numbers and table/figure citations are the authors' own.

| # | Claimed benefit | Sources claiming it | Strongest reported evidence | Main caveat |
| --- | --- | --- | --- | --- |
| 1 | Removes kinematic artifacts (penetration, floating, foot sliding, self-collision, joint jumps) | ReActor, OmniTrack, SMR, NMR, DDR, STMR, RoboForge, KDMR, IKMR, blinkReactor | ReActor Table 4: self-penetration 0.07 / 0.12 → 0.00, foot slide 1.25 / 2.00 → 0.17 cm/s. OmniTrack Table I: penetration 20.3% / 67.7% → 0.0%. SMR Table 2: self-collision 3.53% → 0.01% (expert). DDR Table III: contact mismatch 17.9% → 8.1%. | Follows from simulating rigid contact and only for modeled constraints (`blinkReactor`: 26.8% self-penetration until self-collision boxes were added). Constrained kinematic methods achieve similar reductions (OmniRetarget Table II; STMR Table IV: 73.92 → 0.34 mm). Artifacts reappear after distillation (SMR student 1.79%), and sliding stays non-zero (ReActor; `blinkReactor` 6.5 cm/s). |
| 2 | Dynamic feasibility (torques, contact forces, momentum, flight time) | SPARK, KDMR, STMR, DTMR, RoboForge, OmniTrack, DDR, HuMBLE | STMR: B2 backflip stretches from 1.48 s to 2.18 s; AlienGo (48.4% less power/mass than Go1) jumps 2.95% lower in sim and 3.77% on hardware. DTMR: runs stretched 1.13–1.42×, jumps 0.96–1.03×. `blinkReactor`: residual force 0.42% of weight; highest jump drops 40 → 25 cm with joint friction. | **[inference]** Almost no paper tabulates torque, contact-force, power, or momentum quantities. Feasibility is inferred from producing a simulator rollout, sometimes with residual root wrenches (ReActor, `blinkReactor`), 4× torque limits (Dexify), or no domain randomization (OmniTrack Stage 1, ReActor). |
| 3 | Higher downstream tracking success or lower tracking error | All dynamics-aware sources | OmniTrack Table A.8 (40 clips, scored against raw reference): 88.18% → 92.57%, 51.02 → 44.64 mm. RoboForge Table 3: 93.75% → 96.20% for dynamics stage. SMR Table 3: 90.0% → 93.0% → 97.0%. ReActor Table 4: 89.93% / 95.51% → 97.45%. DTMR Table III: median −13.4%. | Often scored against the method's own reference (explicit in DTMR, ReActor, RoboForge, KDMR; **[inference]** also STMR, SPARK), often on training clips without seeds. When isolated, the dynamics increment is modest: +2.45 pts (RoboForge), **[inference]** +1.5 to 3 pts (SMR), +0.3 pts on unseen clips (OmniTrack Table II). |
| 4 | Faster policy training | SPARK, NMR, RoboForge, KDMR, DynaRetarget, DTMR, OmniTrack | SPARK Fig. 8: KTO plateaus ~500 iterations on side flip. KDMR Fig. 5: 3 runs. DTMR Sec. VI-F: final reward 40.8 → 42.5 and 38.9 → 41.7 on two dances. | Mostly curves with few tabulated numbers and single runs. Rewards are evaluated against each method's own reference (DDR notes such returns are "not comparable across methods"). SMR's curves do not favor one method overall. |
| 5 | Real-robot execution | DDR, DTMR, ReActor, SMR, RoboForge, SPARK, OmniTrack, STMR, KDMR, DynaRetarget, IKMR | STMR: 28.0–42.2 mm keypoint error across 3 quadrupeds. OmniTrack: 17 consecutive G1 side flips. DDR: H1-2 walk contact mismatch 3.7% sim vs. 9.4% hardware. | **[inference]** No source reports a controlled, quantified hardware comparison between a kinematic and a dynamic reference. Kinematic-reference papers also demonstrate acrobatic hardware transfers (SuperMimic flips, OmniRetarget wall flip). |
| 6 | Executed motion ends closer to the human | DDR, TrackBack, SMR | TrackBack Table 1: 345.12 → 316.85 mm (−27.54 mm, 95% CI [−34.34, −20.23]) vs. identical geometry-only control. DDR Table IV: H1-2 policy error ~25% lower than GR. SMR Table 3: 0.115 → 0.080 m. | Before execution, kinematic references are closer to the human (DDR Table I: 52.0 vs. 76.9 mm). After execution, gains are mixed on G1 (DDR Table IV kung-fu: 63.7 vs. 75.4 mm), sim-only (TrackBack), or measured against own landmark targets (SMR) **[inference]**. |
| 7 | Robot-specific timing for flight phases and power/size differences | STMR, DTMR, HuMBLE, SPARK | STMR Fig. 6: 48.7 mm vs. 88.4 mm for dynamics without retiming. DTMR Table V: −55.1% on dynamic clips vs. segment-wise STMR. | STMR pre-elongated benchmark clips by 2×. DTMR lacks a dynamics-without-retiming row **[inference]**. HuMBLE reports no time-scaling ablation. |
| 8 | Extra supervision from rollouts (contact masks, torque references) | OmniTrack, SPARK, DynaRetarget, SPIDER | SPARK Fig. 8: adding a torque-tracking reward converges fastest on the side flip. | **[inference]** Not ablated separately from the reference trajectory itself in OmniTrack or DynaRetarget. |
| 9 | Robustness to noisy inputs | DDR, NMR, OmniTrack, RoboForge, IKMR, TrackBack, STMR | RoboForge Table 4: corrupted-input success 62.46% → 94.32%. DDR Fig. 7: tracking a degraded reference inherits at least 0.6 of its added error. | Gains rely heavily on learned priors, smoothing, or human-space repair (NMR Sec. IV-D; RoboForge Stage 1). Open-loop sampling-based dynamics completes only 4.6–10.7% of unseen video clips (PHUMA Table 11). |
| 10 | Scale at acceptable compute | ReActor, blinkReactor, Dexify, DTMR, DDR | ReActor: AMASS in ~6.5 h on 1 GPU. `blinkReactor`: 42 h AMASS in 8.5 h on 1 RTX 5090. Dexify: 15.3 GPU-h. TrackBack: 2.17 ms/clip inference. | Per-clip optimizers remain slow: DDR 45 s–3 min/motion-s, DTMR 80–100× clip duration, KDMR 88.6–282.4 s vs. 7–10 s GMR. Coverage is partial: SMR accepts 89,686/145,933 candidates, DynaRetarget refines 76.8%, Dexify converts 69.4% / 51.0%. |

## 3. Where the dynamics step is isolated [inference]

Only five designs hold the tracker fixed or score against a shared/human reference: **OmniTrack Table A.8**, **RoboForge Table 3**, **SMR Table 3**, **DDR Table IV**, and **TrackBack Table 1** (with RoboForge still scoring against its own refined reference). Across all 21 sources, none reports a direct flight-time, take-off-velocity, or impulse comparison between a kinematic and a dynamic retarget of the same jump; the closest results are STMR's cross-robot jump height/duration, DTMR's retiming ratios, `blinkReactor`'s 40 → 25 cm jump under joint friction, and SPARK's edited jump curves.

## 4. Claims with weak or missing evidence [inference]

1. **"Dynamically feasible" without dynamic quantities**: DDR, DTMR, RoboForge, OmniTrack, NMR, SMR, IKMR, and DynaRetarget tabulate no torque, contact-force, power, or momentum statistics; SPARK outputs torques without tabulating them.
2. **KDMR ground-reaction forces**: listed as an evaluation dimension in the abstract, but no force comparison appears in the results section.
3. **IKMR smoothness**: "significantly mitigates" reflects 30.20 → 29.15 rad/s² (−3.5%) and 456.60 → 435.37 rad/s³ (−4.6%, Table II); foot sliding, self-penetration, and floating are named but unmeasured.
4. **HuMBLE time scaling**: degrading tracking on flight phases without time scaling is stated without an ablation.
5. **Faster convergence**: NMR (Fig. 4), RoboForge (Fig. 5), SPARK (Figs. 7–8), DynaRetarget (Fig. 7), and OmniTrack (Fig. 4) present curves mostly without seeds or with single runs; DTMR tests two dances; SMR (Fig. 7) notes SMR has the longest episodes while NMR has the highest mean reward.
6. **NMR physics attribution**: joint jumps drop 56 → 2 before physics data (Table III); Table IV lacks an `NMR w/o RL` row; test-set size is 82 in the text vs. 92 in Table IV and the appendix.
7. **SPARK dynamics stage**: two motions on one robot, learning curves only, comparing KDTO against KTO rather than plain IK.
8. **Real-robot advantage**: KDMR, SMR, NMR, and RoboForge describe hardware differences qualitatively without trial counts.
9. **OmniTrack consistency**: baseline torque saturation is stated without measurements; "Success rates remain stable at around 92.6%" sits alongside 98.11%, 94.09%, and 92.57% in Table A.8.
10. **ReActor assist force and faithfulness**: physical plausibility uses a residual root wrench shown only in Fig. 8; Table 4 reports no closeness-to-human metric.
11. **TrackBack mechanism**: changes in ground contact and whole-body momentum are asserted without measurement.
12. **`blinkReactor` opening claim**: the README critiques kinematic retargeting, but its tables compare only physics-aware variants.
13. **STMR temporal benchmark**: the backflip ablation is a single motion, and benchmark clips were elongated 2× beforehand.
14. **RoboForge Table 1**: the tracker is unnamed, its GMR baseline (70.2%) differs from Tables 2–3 (89.51%), and "±" is undefined.

## 5. Evidence that kinematic retargeting can suffice

Selection is reader synthesis **[inference]**; quotes and figures are from the sources.

1. **SuperMimic**: 25 failures out of 129,514 G1-retargeted BONES-SEED clips in 3 h (1 GPU) and 0 in 9.8 h (2 GPUs); a geometric feasibility filter removes only 153 clips (0.11%, Table A.7–A.8; evaluated on training clips without DR/noise or end-effector termination).
2. **GMR**: 14 of 21 LAFAN1 clips exceed 98% success across every tested kinematic retargeter; Unitree retarget reaches ≥99.83% with DR (Table I). Authors hypothesize that with reward engineering and DR, "the artifacts caused by retargeting can be mostly mitigated or removed".
3. **OmniRetarget**: "we use RL to bridge the gap to dynamics"; both Unitree retarget and OmniRetarget reach 100% downstream success on LAFAN1 (Table II); "the violations are minimal and can be efficiently fixed by RL".
4. **DDR**: "GR has the lowest errors, since it ignores the dynamics"; "policy training may compensate for part of its dynamic infeasibility"; on G1 kung-fu, GR achieves lower policy error than DDR (63.7 vs. 75.4 mm, Table IV).
5. **SPARK**: when standing phases are added to a jump, "All three variants reach similar final tracking errors" (Fig. 7).
6. **KDMR**: "kinodynamic retargeting may not be necessary for every type of motion"; "Both policies can be transferred without real-world fine-tuning."
7. **DTMR**: easy quartile (Q25) improves only −1.8% on average, with kinematic SoMa-RT marginally ahead on R1 and H1-2 (Table III).
8. **OmniTrack**: unseen KIT motions show 96.88% vs. 96.52–96.56% (Table II).
9. **RoboForge**: kinematic repair yields the larger step (90.14% → 93.75%) compared with adding dynamics (93.75% → 96.20%, Table 3).
10. **SMR**: adding physics on GMR targets raises success from 90.0%/91.5% to 93.0% (Table 3), and GMR-conditioned experts were accepted as often as semantic-target experts (106,019 vs. 105,634, Appendix A.4).
11. **STMR**: foot sliding is eliminated by the kinematic stage (Table IV); notes AMP "can partially circumvent the need for dynamically feasible reference motions".
12. **DynaRetarget**: notes RL "has proven to be a robust and effective approach for generating dynamically feasible motions from retargeted kinematic trajectories"; body keypoint error is effectively unchanged (3.67 vs. 3.57 cm, Table V).
13. **HuMBLE**: deploys kinematic retargeting + Froude time rescaling + RL teacher on three humanoids.
14. **TrackBack**: on GMR-retargeted LaFAN1, completed windows move only from 1,942 to 1,944 of 2,232 (Table 3).
15. **`blinkReactor`**: ~30 cm root drift occurs "even on robot-to-robot data where the reference is perfectly feasible, so it comes from the tracking policy rather than the retarget".
16. **PHUMA**: SPIDER's sampling-based dynamic stage completes only 4.6% (from GMR) to 10.7% (from PhySINK) of unseen video clips open loop (Table 11) and still depends on a kinematic initialization.

## 6. Verification notes

- Unprinted or unverified details in the source PDFs include: physics-stage simulator names for SMR, NMR, RoboForge, and IKMR; RL simulators for DTMR and OmniRetarget; the trajectory-optimization solver in SPARK; ReActor Fig. 8 numeric force values; RoboForge's "±" definition; seed counts in DDR Table IV and DTMR Tables III–IV; and how the G1 BONES-SEED retarget used by SuperMimic was generated.
- STMR, HuMBLE, PHUMA, OmniRetarget, SPIDER, and the Dexify supplement were checked selectively on retargeting-relevant sections and main tables; project videos were not audited.
- `blinkReactor` numbers reflect its `main` branch README as of 2026-12-18 (commit hash not pinned).

## Related notes

- [SuperMimic reading notes](supermimic.md)
- [DynaMimic reading notes](dynamimic.md)
- [Reading queue for humanoid motion retargeting](README.md#reading-queue-for-humanoid-motion-retargeting)
