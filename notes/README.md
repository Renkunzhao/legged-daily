**English** | [中文](../zh/notes/README.md)
# Reading Notes

Detailed reading notes for selected papers: summaries, key concepts, reported results, and reading caveats. Each paper also has a short entry in [papers.md](../papers.md); these notes hold the longer discussion.

> Notes record what each paper states and our reading of it. Reported numbers are the authors' own results unless stated otherwise.

## Humanoid whole-body tracking and differentiable learning

| Note | Paper | Status |
| --- | --- | --- |
| [deepmimic.md](deepmimic.md) | DeepMimic: Example-Guided Deep Reinforcement Learning of Physics-Based Character Skills (SIGGRAPH 2018) | §§3–11 read, reward checked against official code |
| [imitating-animals.md](imitating-animals.md) | Learning Agile Robotic Locomotion Skills by Imitating Animals (RSS 2020) | §§IV–VIII and appendix tables read |
| [supermimic.md](supermimic.md) | SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model (CoRL 2026) | main text read |
| [stablemimic.md](stablemimic.md) | StableMimic: Smooth Human-Like Recovery for Humanoid Motion Tracking (arXiv 2026) | gate inputs, recovery rewards and evaluation checked |
| [dynamimic.md](dynamimic.md) | DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking (arXiv 2026) | contact supervision, GPU differentiation and training cost checked |
| [morphmimic.md](morphmimic.md) | MorphMimic: Morphology-Conditioned World Model and Policy Sharing Across Humanoids (technical report draft) | Section III in progress, data and hardware checked |
| [canonmimic.md](canonmimic.md) | CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids (arXiv 2026) | method, data and ablations checked |
| [nablamimic.md](nablamimic.md) | ∇Mimic: Ultra-Efficient Humanoid Control with Differentiable Simulation (arXiv 2026) | simulator and main results read |

## From human demonstrations to robot control

Read the first two notes for the data flow, then the next two for the mathematics. Each note ends with a question to check your understanding.

| Order | Note | Where to look | Question |
| --- | --- | --- | --- |
| 1 | [Workhorse](workhorse.md) | §IV-C.1 | Why does a five-pose command still involve a 14-link style target? |
| 2 | [RoboGhost](roboghost.md) | Figure 2 and §3.3 | Which references can the teacher see that the deployed student never receives? |
| 3 | [Meta Motivo](meta-motivo.md) | Figure 2 | How does the discriminator distinguish natural movement from movement appropriate for a particular command? |
| 4 | [BFM-Zero](bfm-zero.md) | §§2–3 and Figure 3 | How can one policy respond to a pose, a motion or a reward? Where do the G1 states come from? |

For background, read [AMP](https://arxiv.org/abs/2104.02180) for style rewards, [ASE](https://arxiv.org/abs/2205.01906) for selecting skills and [the original FB paper](https://arxiv.org/abs/2103.07945) for discounted state occupancy. Compare [CanonMimic](canonmimic.md) for online IK, [SuperMimic](supermimic.md) for dynamics prediction and [TrackBack](https://arxiv.org/abs/2612.16392) for reference correction.

**Withdrawal notice.** The authors withdrew [Beyond Retargeting](https://arxiv.org/abs/2610.07891) on 2026-11-09 pending data-use permission and internal open-source compliance review. The index retains the record for historical context only.

## Cross-paper syntheses

| Note | Scope | Status |
| --- | --- | --- |
| [dynamics-vs-kinematic-retargeting.md](dynamics-vs-kinematic-retargeting.md) | Dynamics-aware vs. kinematic motion retargeting (20 arXiv papers + `blinkReactor`) | comparative evidence, caveats, and isolation audit compiled |

## Reading queue for humanoid motion retargeting

Start with the [SuperMimic notes](supermimic.md) and the [dynamics-vs-kinematic retargeting synthesis](dynamics-vs-kinematic-retargeting.md) for background. The first four papers are core reading. The final two cover trajectory optimization baselines.

1. [TrackBack](https://arxiv.org/abs/2612.16392) — Read equations (4)–(5) and Table S5. Which targets stay fixed, and do smaller execution errors improve completion?
2. [Trust What Repeats](https://arxiv.org/abs/2611.27648) — Compare predicted return changes with simulator measurements across gradient magnitudes.
3. [NMR](https://arxiv.org/abs/2603.22201) — Identify the cost of training the clustered experts separately from the cost of running the student.
4. [SMR](https://arxiv.org/abs/2610.29169) — Trace the path from human landmarks to executed training examples and check the causal input window.
5. [SPARK](https://arxiv.org/abs/2603.11480) — Locate where dynamics and torque profiles enter the three optimization stages.
6. [DynaRetarget](https://arxiv.org/abs/2602.06827) — Examine how the sampling horizon advances through long interactions.

See [Roto](../repos.md#roto) for a whole-trajectory kinematic baseline and [the paper index](../papers.md#trackback-improving-humanoid-motion-executability-via-closed-loop-execution-feedback) for authors and links.

## Conventions

- One file per paper, named by a short lowercase slug (`notes/<slug>.md`), with a Chinese mirror at `zh/notes/<slug>.md`.
- Start with paper metadata (title, authors, link, venue or status, project, reading status), then a summary, key concepts, results, caveats, and related notes.
- Separate verified facts from interpretation, and mark unverified points explicitly.
