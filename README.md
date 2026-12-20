**English** | [中文](zh/README.md)
# Legged Robotics Research Index

A curated index and knowledge base for **legged robotics**, designed **both for direct human browsing on GitHub and as a structured resource for AI research and coding agents**, focused on:
- long-term retrieval through master lists
- daily discovery through dated logs
- clean Markdown structure for direct reading and agent lookup

This repository is intended to support **research discovery, orientation, toolkit/dataset selection, and long-term reference** for students, researchers, and AI agents working on legged locomotion and related areas.

> This repository is a curated index and knowledge base, not a benchmark, ranking, or evaluation.
> Entries are based on publicly available information and are intended to be useful, readable, and maintainable in GitHub.

---

## Master Lists

- [papers.md](papers.md) — long-term curated paper list
- [repos.md](repos.md) — long-term curated repository and toolkit list
- [datasets.md](datasets.md) — long-term curated dataset list (robot motion, human mocap, animal mocap, video, optimization-generated, field logs, physical parameters)
- [labs.md](labs.md) — source network for labs, professors, and related researchers
- [jobs.md](jobs.md) — dynamic list of active or watchlisted academic and industry opportunities

## Daily Logs

- [legged-daily/](legged-daily/) — dated daily updates and new findings

## Reading Notes

- [notes/](notes/README.md) — detailed reading notes for selected papers (summaries, results, caveats); each paper also has a short entry in [papers.md](papers.md)

## For AI Agents

This repository can be used directly as an external knowledge base by research agents, community users' agents, and coding agents:

- **Research / Web Agents (`llms.txt`)**: Start with [`llms.txt`](llms.txt) (or its raw GitHub URL: `https://raw.githubusercontent.com/Renkunzhao/legged-daily/main/llms.txt`) for a compact category map, raw file links, and retrieval rules.
- **Portable Agent Skill ([`skills/legged-robotics-kb/SKILL.md`](skills/legged-robotics-kb/SKILL.md))**:
  - **Cross-platform / Community install**: Run `npx skills add Renkunzhao/legged-daily`, or symlink `skills/legged-robotics-kb` into `~/.claude/skills/` or `~/.agents/skills/`.
  - **Antigravity across local workspaces**: Add `{ "path": "/path/to/legged-daily/skills" }` to `~/.gemini/config/skills.json` (auto-discovered inside this repo via [`.agents/skills.json`](.agents/skills.json)).
- **Direct Workspace / Clone**: Agents reading [`AGENTS.md`](AGENTS.md) default to **read-only retrieval mode** when answering research or engineering questions, querying the canonical English master lists while skipping `zh/` and `drafts/` duplicates.

## Search Strategy

Discovery layers through these source categories:

1. **Priority venues** — arXiv, IROS, ICRA, RA-L, RSS, IJRR, Science Robotics, T-RO, CoRL, CVPR, ICCV, ECCV, NeurIPS, ICLR, AAAI; graphics / animation: ACM TOG (SIGGRAPH, SIGGRAPH Asia), SCA, Eurographics.
2. **Tracked labs and researchers** — channels (homepage, GitHub, X, Google Scholar, YouTube, Bilibili, etc.) recorded in [labs.md](labs.md).
3. **Aggregator sources** — non-lab, non-venue feeds (arXiv category RSS, curator accounts, industry media, community channels) maintained in [source-watchlist.md](source-watchlist.md).
4. **Adjacent high-signal sources** when clearly relevant to legged robotics.

## Templates & Drafts
This repo is curated with agent assistance per [AGENTS.md](AGENTS.md). [templates/legged-daily-template.md](templates/legged-daily-template.md) defines the daily output format, while [drafts/](drafts/) holds working drafts that may be pushed for GitHub preview before formal publication.

---

## How This Repository Works

### Daily logs
Daily logs capture newly discovered:
- papers
- repositories
- datasets
- lab / professor signals
- job signals

Each daily file is stored under:
- `legged-daily/YYYY-MM-DD.md`

### Master lists
Master lists keep only the information worth preserving for long-term retrieval.

- `papers.md`, `repos.md`, and `datasets.md` are curated reference lists
- `labs.md` is a growing source network
- `jobs.md` tracks active or watchlisted opportunities

---

## Current Scope

This repository focuses on legged robotics and nearby topics, including:
- quadrupeds, humanoids, bipeds, and multi-legged systems
- locomotion, whole-body control, and MPC
- reinforcement learning, imitation learning, and robot learning
- perception, terrain adaptation, and sim-to-real transfer
- related labs, faculty groups, open-source projects, and recruiting signals
