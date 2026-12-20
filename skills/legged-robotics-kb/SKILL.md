---
name: legged-robotics-kb
description: >-
  Use this skill when researching legged robotics literature, comparing
  locomotion/WBC/MPC/RL/retargeting toolkits and simulators, checking motion or
  field datasets and their licenses, or finding legged-robotics research labs,
  authors, and job openings using the legged-daily knowledge base.
---

# Legged Robotics Knowledge Base

Query the curated `legged-daily` index as a structured, read-only resource for
humanoids, quadrupeds, bipeds, and wheeled-legged systems.

## 1. Data Location Resolution

Resolve the repository's English Markdown files in this order:

1. **Workspace / Local Clone (Preferred)**:
   - If the current workspace contains `papers.md` and `repos.md` at its root,
     read directly from `./<file>`.
   - If this skill is loaded from `<repo>/skills/legged-robotics-kb/SKILL.md`,
     resolve `<repo>` as two directories above `SKILL.md` (`../../<file>`).
2. **Remote Fallback (Standalone Skill Install)**:
   - If no local checkout exists, fetch `llms.txt` first, then pull only the
     needed master lists from GitHub raw URLs:
     `https://raw.githubusercontent.com/Renkunzhao/legged-daily/main/<file>`
   - Canonical files: `llms.txt`, `papers.md`, `repos.md`, `datasets.md`,
     `labs.md`, `jobs.md`, and optionally `source-watchlist.md` or dated logs
     under `legged-daily/YYYY-MM-DD.md`.

## 2. Master Lists & Category Map

Use the exact top-level `<summary>` sections below to jump straight to relevant
blocks:

- **`papers.md`** — Curated papers & books:
  `Basics` | `Learning-based Simulation` | `Physics-based Character Animation` |
  `Human Motion Reconstruction and Priors` | `Humanoid Locomotion` |
  `Quadruped Locomotion` | `Data-driven Optimization` |
  `Dexterous Manipulation` | `Datasets and Benchmarks` |
  `Surveys and Reviews` | `Surveys and Collections` |
  `Legged State Estimation and Dynamics` |
  `Humanoid Navigation and Loco-Manipulation` |
  `Wheeled-Legged and Transformable Robots` |
  `July 2026 Daily Additions` | `October 2026 Daily Additions`
- **`repos.md`** — Curated repositories, simulators, and web viewers:
  `Websites and Viewers` | `Control, Kinematics, Dynamics, and Optimization` |
  `Simulators and Models` | `Body Models and Dataset Tooling` |
  `Motion Generation, Retargeting, and Editing` | `Reinforcement Learning` |
  `Humanoid Whole-Body Control` | `MPC and Model-Based Control` |
  `Robot Operation and Loco-Manipulation Toolkits` |
  `Humanoid MPC and Watchlists` | `July 2026 Daily Additions` |
  `October 2026 Daily Additions`
- **`datasets.md`** — Motion clips, field logs, and calibration data:
  `Robot-Ready Motion Data` | `Human Motion Capture` |
  `Animal Motion Capture` | `Video and Video-Derived Motion` | `Optimization-Generated Acrobatics` |
  `Robot Field Datasets` | `Physical Parameters and Calibration`
- **`labs.md`** — Faculty, labs, source channels, and student representative works:
  `North America` | `Europe` | `Asia` | `Additional Source Signals` |
  `Additional Lab and Collaboration Signals`
- **`jobs.md`** — Academic and industry openings:
  `Academic Opportunities` | `Industry Opportunities` |
  `Watching / Early Signals` | `Additional Opportunities`

## 3. Token-Efficient Search Rules

- **English root files only**: Read `papers.md`, `repos.md`, `datasets.md`,
  `labs.md`, and `jobs.md`. Skip `zh/` (duplicate translations), `drafts/` and
  `zh/drafts/` (unconfirmed daily drafts), and `backup.md` unless Chinese prose
  or unmerged drafts are explicitly requested.
- **Read-only retrieval**: Do not run repository maintenance (`git pull`, draft
  creation, or master-list edits) when answering research or engineering
  queries.
- **Targeted search first**: For large files (`papers.md`, `repos.md`,
  `labs.md`), locate sections with `rg -n` on `<summary>`, `### `, `- Topics:`,
  `- Robot Type:`, `- Simulator:`, `- Subject:`, or `- Access:`, then read only
  the matching line ranges.

## 4. Role Playbooks

### Research Agent (Primary)
1. Search `papers.md` by topic, robot morphology, or `<summary>` section.
2. Cross-reference related implementations in `repos.md`, datasets in
   `datasets.md`, and research groups/students in `labs.md`.
3. Only check `legged-daily/YYYY-MM-DD.md` when recent chronological findings
   are needed beyond the master lists.
4. State clearly what comes directly from verified repository entries versus
   what was inferred or fetched from external links.

### Coding Agent
1. Filter `repos.md` by `- Category:`, `- Robot Type:`, `- Simulator:`, and
   `- Deploy:` (e.g., `MuJoCo`, `Isaac Lab`, `Unitree G1`, `humanoid`, `quadruped`).
2. Filter `datasets.md` by `- Subject:`, `- Format:`, `- Access:`, and
   `- License:`.
3. **Always verify license & access before recommending datasets**: check both
   the stated license and any upstream license caveats noted in the entry (for
   example AMASS, LAFAN1 CC BY-NC-ND, or BONES-SEED commercial thresholds).

### Lab & Opportunity Discovery
1. Search `labs.md` for PIs, lab links, key topics, and `Students and
   Representative Works` entries.
2. Search `jobs.md` for `- Status: active` (or `watching`), `- Type:`,
   `- Deadline:`, and `- Location:`.

## 5. Schema & Legacy Compatibility

- Canonical templates (`templates/legged-daily-template.md`) define `### `
  headings and optional cross-link fields (`Code`, `Project`, `Dataset`,
  `Paper`, `Link`).
- Transitional legacy patterns still exist in current master lists until
  historical migration is run:
  - Older `papers.md` items may embed repository or project URLs inside
    `- Notes:` instead of standalone `- Code:` / `- Project:` fields.
  - Existing `labs.md` entries use nested
    `- <details><summary><strong>Name — Institution</strong></summary>` blocks
    instead of `### ` headings.
  - Existing `jobs.md` entries may include the posting URL inside `- Source:`.
- Match both canonical and legacy field patterns when grepping or parsing.
