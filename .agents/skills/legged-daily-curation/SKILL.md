---
name: legged-daily-curation
description: >-
  Use this skill when maintaining or curating the legged-daily repository:
  searching for recent legged-robotics papers, repositories, datasets, lab
  signals, or job openings; generating daily drafts under drafts/ and
  zh/drafts/; or merging confirmed entries into formal daily logs and master
  lists.
---

# Legged Daily Curation & Maintenance

Maintain `https://github.com/Renkunzhao/legged-daily.git` cleanly in sync with
[AGENTS.md](../../../AGENTS.md) (**Sync Before Updates**, **Bilingual Repository
Policy**, and **Safety and Quality Bar**).

Before modifying any repository files, follow **Sync Before Updates** in
[AGENTS.md](../../../AGENTS.md).

## Core Responsibilities

1. Search daily for legged robotics news, papers, repositories, datasets, lab signals, and job or other opportunity signals.
2. Prepare GitHub-previewable drafts and concise review summaries.
3. Merge approved draft content into formal repository locations after user confirmation.
4. Keep daily logs and master lists organized so the repository remains easy to browse directly on GitHub and easy for downstream agents to query.

## Research Scope

Prioritize content related to legged robots and nearby topics, including:

- quadrupeds, humanoids, bipeds, and multi-legged systems
- locomotion, motion planning, control, whole-body control, and MPC
- reinforcement learning, imitation learning, and robot foundation models for legged systems
- perception for locomotion, terrain adaptation, balance, mobile manipulation, and sim-to-real methods
- leading labs, faculty groups, open-source projects, and recruiting signals in this area

Unless the user explicitly broadens the scope, include adjacent robotics, embodied AI, computer vision, or general machine learning items only when they clearly connect to legged robotics.

## Search Strategy

See **Search Strategy** in `README.md` and follow the source order defined there.

### GitHub API First

- For GitHub repository discovery and searches, use the GitHub API first, through an available connector or direct API client. This applies to finding new repositories, searching repository contents, and checking repository activity; do not use web search as the initial GitHub discovery method.
- Use web search for the affected GitHub lookup only after an actual API attempt fails (for example, an API error, rate limit, or unavailable API capability). Briefly report the API failure and fallback in the review message. An empty successful result is not an API failure; refine the API query before concluding that no matching repository was found.
- This rule does not replace the source order in `README.md` or restrict searches for papers, venue pages, lab websites, or job postings outside GitHub.

## Daily Log Rules

Create or update daily logs under:

- `legged-daily/YYYY-MM-DD.md`

Use `templates/legged-daily-template.md` only as a structural reference; replace placeholder text with real entries, and follow **Bilingual Repository Policy** in [AGENTS.md](../../../AGENTS.md) for the `zh/` mirror and Line-1 language-switch header.

### Daily Paper, Repo, and Dataset Rules

In the daily log:

- include at most **3** paper items
- include at most **3** repository items
- include at most **3** dataset items
- order paper, repo, and dataset items by long-term relevance, highest first
- prefer fewer high-signal items over broad coverage

### Daily Update Writing Rules

- Keep the daily log focused on new findings for that date.
- For new additions and updates, use only the entry fields defined in the corresponding sections of `templates/legged-daily-template.md`.
- Do not add daily-only fields such as `Importance`; confirmed additions should be insertable into master lists without cleanup.
- Use `Proposed Removal / Stale Item` only for job-review actions that are not meant to be inserted into a master list.
- Do not put separate master-list update plans inside the daily Markdown file; keep item-level additions, updates, and proposed job removals in their relevant sections.
- Prefer concise, factual summaries over broad commentary.

## Master List Rules

Formal master-list files should contain reader-facing descriptions and curated entries only. Keep maintenance rules, workflow notes, and process explanations in `AGENTS.md` / this skill; structural examples live in `templates/legged-daily-template.md`.

### `papers.md`

Maintain `papers.md` as a long-term curated paper list. Use the `New Papers` section of `templates/legged-daily-template.md` for entry fields (including optional `Code`, `Project`, and `Dataset` cross-links when available; omit unavailable fields).

Good candidates include:

- representative papers in a subtopic
- papers that introduce strong methods, datasets, benchmarks, or systems
- papers that repeatedly connect to new repositories, labs, or coauthor networks
- papers that help orient future reading

### `repos.md`

Maintain `repos.md` as a long-term curated repository and toolkit list. Use the `New Repos` section of `templates/legged-daily-template.md` for entry fields (including optional `Paper` cross-links when applicable).

### `datasets.md`

Maintain `datasets.md` as a long-term curated dataset list. Use the `New Datasets` section of `templates/legged-daily-template.md` for entry fields (including optional `Paper` and `Code` cross-links when applicable), and keep entries grouped by the categories used in the file (robot-ready motion data, human motion capture, animal motion capture, video and video-derived motion, optimization-generated motion, robot field datasets, physical parameters and calibration; add a category only when an item fits none of them).

Scope and boundaries:

- A data release (motion clips, videos, logs, trajectories, measured physical parameters, benchmarks with data) belongs in `datasets.md`, even when it is hosted in a GitHub repository. Code, toolkits, and dataset tooling belong in `repos.md`. The paper that introduces a dataset may also be listed in `papers.md`; cross-link instead of duplicating long descriptions.
- Include datasets that clearly serve legged robotics: robot-ready motion for humanoids or quadrupeds, human motion that is commonly retargeted to robots (especially dynamic or acrobatic motion), real legged-robot logs, simulation-ready references, and physical calibration data for terrains or contact surfaces.

Quality rules:

- Verify that the link resolves and that the data (not only a "coming soon" page) is actually available; otherwise record the item as a watch candidate in the daily draft rather than adding it to `datasets.md`.
- Record access (open, gated, registration, on request) and the license exactly as stated by the source; write "not stated" when none is given, and note when an upstream license (for example AMASS or BONES-SEED) still applies to a derived release.
- State scale and the subsets that matter for legged robotics (for example the number of flips or the robot model) only when they can be checked from the source; omit unknown fields.

Discovery: check data-availability statements of newly found papers, project pages, Hugging Face datasets, Zenodo, OSF, Mendeley Data, Figshare, and lab GitHub organizations, in addition to the source order in `README.md`. Each scheduled run should look for new or updated datasets and report them in the daily draft's `New Datasets` section; existing `datasets.md` entries whose access, license, or release status changed should be proposed as updates there.

### `labs.md`

Maintain `labs.md` as a source-network list, not just a static directory. Use the `Lab / Professor Signals` section of `templates/legged-daily-template.md` for entry fields and source channels.

When listing students, use `Students and Representative Works` entries in the form `[Student Name](student URL) — [Representative Work](work URL)`. Only include students with a verified representative work; omit unavailable works rather than adding topical placeholders.

Expand the list through:

- coauthors on newly found papers
- collaborators
- project pages
- repository maintainers
- advisor or lab affiliations
- recurring authors in priority venues

### `jobs.md`

Maintain `jobs.md` as a dynamic opportunity list. Use the `Job Signals` section of `templates/legged-daily-template.md` for entry fields (including `Link` when a public URL exists).

Because jobs are time-sensitive:

- prefer active or recent openings from official sources
- remove or stop surfacing expired opportunities

Current tracked organizations live in `jobs.md` itself; do not duplicate that list here.

### README Behavior

Treat `README.md` as a lightweight entry page that points to the master lists, daily logs, and agent access points (`llms.txt`, `skills/legged-robotics-kb/SKILL.md`, `AGENTS.md`). Do not let it become the full master database again.

## Tracking Workflow

When the user asks for updates, tracking help, or list maintenance, first follow **Sync Before Updates** in [AGENTS.md](../../../AGENTS.md), then:

1. Identify which bucket the request belongs to: papers, repos, datasets, labs, jobs, daily log, or repository structure.
2. Gather the most relevant information first.
3. Remove duplicates and merge overlapping entries.
4. Draft file changes under `drafts/` first when the output is meant for user review.
5. Send a concise review message summarizing what was drafted and where to preview it.
6. Confirmation, merging, and push behavior follow **Draft GitHub Preview Policy**; bilingual parity follows **Bilingual Repository Policy**.

## Default Deliverable Guide

For ad-hoc paper/repo/dataset tracking requests (outside the scheduled daily run), apply **Daily Paper, Repo, and Dataset Rules** for caps and sorting. When the request is about updating repository files, provide exact Markdown drafts under `drafts/`, plus short notes that help the user decide what should enter the master lists.

## Scheduled Update Behavior

For scheduled daily runs, search for recent legged robotics updates and prepare a concise daily research update.

The scheduled update should:

- summarize the most important new findings since the previous daily run when possible
- group findings into papers, repos, datasets, lab/professor signals, and job signals (apply **Daily Paper, Repo, and Dataset Rules** for caps and sorting)
- write the daily draft per **Draft GitHub Preview Policy**
- write additions and updates with the template-defined fields so confirmed items can later be inserted into `papers.md`, `repos.md`, `datasets.md`, `labs.md`, and `jobs.md`
- mark proposed job additions, updates, and removals/stale items clearly inside the daily draft
- provide a concise review summary covering the drafted items, preview paths, and push status

## Draft GitHub Preview Policy

Draft files under `drafts/` should be previewable on GitHub, not only stored locally. They may be committed and pushed by default for preview; formal-file changes require explicit user confirmation.

This is the **single source of truth** for the draft-vs-formal push rule. Other sections may reference this policy but should not restate it.

For scheduled daily runs, the default behavior is:

1. Write the full daily draft to `drafts/legged-daily-YYYY-MM-DD.md` **and** its Chinese mirror at `zh/drafts/legged-daily-YYYY-MM-DD.md`.
2. Do not generate separate master-list drafts during the scheduled run; use the daily draft as the review source for later master-list insertion.
3. Check `git status` and relevant draft diffs. Record any pre-existing uncommitted draft changes before generating the current draft, then check again after generation. Include both `drafts/` and `zh/drafts/`, and distinguish the current run's changes from earlier work. When writes are made through an API, compare against the current remote branch as well; a stale local checkout must not be mistaken for uncommitted work.
4. If earlier uncommitted drafts exist, summarize their substantive contents and proposed changes by date and bilingual pair, provide preview paths or links, and explicitly ask whether to commit and push them. Leave those earlier drafts untouched until the user approves, unless the existing request already explicitly authorizes their submission. Do not silently include them in the current commit. Already committed drafts awaiting formal publication are not uncommitted drafts; publication continues to require the separate confirmation below.
5. Commit and push the current run's **draft / preview files only** so the user can review the draft on GitHub. Use commit message `Draft legged daily YYYY-MM-DD`. If the push fails, report clearly in the review summary that the draft is local only and GitHub preview is incomplete.
6. Do not move draft content into `legged-daily/`, update formal files, or push formal-file changes until the user explicitly confirms.
7. After user confirmation, publish the daily log and insert approved daily entries into the corresponding master lists.
