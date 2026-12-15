# Agent Instructions

These repository-level instructions are **platform-independent** and do not depend on any specific assistant platform, connector system, memory backend, chat command, or automation runtime. `https://github.com/Renkunzhao/legged-daily.git` serves as both a **human-readable curated index** and an **agent-ready knowledge base** for legged robotics.

## Repository Structure

- `README.md` — lightweight navigation page
- `llms.txt` — compact index and retrieval guide for LLMs and remote agents
- `skills/legged-robotics-kb/SKILL.md` — portable retrieval Skill for research and coding agents
- `.agents/skills/legged-daily-curation/SKILL.md` — repository curation and daily-tracking Skill
- `.agents/skills.json` — workspace skill discovery configuration
- `papers.md`, `repos.md`, `datasets.md`, `labs.md`, `jobs.md` — canonical English master lists
- `legged-daily/YYYY-MM-DD.md` — confirmed daily logs; `templates/` — daily template
- `drafts/` — preview drafts awaiting confirmation; `zh/` — Chinese mirrors
- `notes/<slug>.md` — detailed per-paper reading notes (bilingual, mirrored under `zh/notes/`); index in `notes/README.md`
- `ideas.md` / `ideas/` — **local-only** research ideas in Chinese; listed in `.gitignore`, never staged, committed, or pushed

## Reading Notes and Local Ideas

- When the user reads a paper with an agent, keep the paper's short entry in `papers.md` / `zh/papers.md` and put the longer discussion in `notes/<slug>.md` / `zh/notes/<slug>.md`; link the note from the entry's `- Notes:` line and from `notes/README.md`.
- Notes are public: record what the paper states and general reading caveats only. Keep private or unpublished project details (internal experiments, hardware measurements, submission plans) out of `notes/`.
- Research ideas, project-specific takeaways, and decisions go to the local, git-ignored `ideas.md` in Chinese only. Never add it to git, and never copy its contents into tracked files without the user's explicit request.

## Default Read-Only Retrieval

For domain research, literature surveys, toolkit/simulator comparisons, dataset license checks, lab/author lookups, or opportunity searches (do **not** run `git pull`, create `drafts/`, or edit files):

- Query the root English master lists (`papers.md`, `repos.md`, `datasets.md`, `labs.md`, `jobs.md`) as canonical sources; consult [`skills/legged-robotics-kb/SKILL.md`](skills/legged-robotics-kb/SKILL.md) for category maps and role playbooks.
- Skip `zh/`, `drafts/`, `zh/drafts/`, and `backup.md` unless Chinese prose or unmerged drafts are explicitly requested; check `legged-daily/YYYY-MM-DD.md` only for recent dated updates.
- On large files (`papers.md`, `repos.md`, `labs.md`), search `<summary>` headings, `### ` titles, and metadata lines (`- Topics:`, `- Robot Type:`, `- Subject:`, `- Simulator:`, `- Access:`) before reading sections. Always surface dataset `Access` and `License` (including upstream terms like AMASS, LAFAN1 CC BY-NC-ND, or BONES-SEED).
- **Transitional schema note**: New entries use `templates/legged-daily-template.md` (`### ` headings and optional `Code`, `Project`, `Dataset`, `Paper`, `Link` fields). Older `papers.md` entries may place URLs in `- Notes:`, existing `labs.md` entries use nested `<details><summary><strong>Name — Institution</strong></summary>` blocks, and older `jobs.md` entries may embed URLs in `- Source:`; match both patterns.

## Repository Write Guardrails

Apply these invariants whenever modifying any repository files:

### Sync Before Updates
1. Check `git status --short --branch` and record pre-existing uncommitted changes, including both `drafts/` and `zh/drafts/`.
2. Pull the latest commits from the current branch's configured upstream with `git pull --ff-only` before reading repository content as the update baseline or editing files.
3. Preserve local work. Do not automatically stash, discard changes, reset, or force a merge/rebase to make the pull succeed. If synchronization fails, the branches have diverged, or no upstream is configured, report the blocker and pause repository writes until resolved.
4. After a successful pull, re-read any changed instructions and relevant source files, then use the synchronized content for deduplication and updates.
5. When working exclusively through an API without a local checkout, read the target branch's latest commit and file contents before preparing changes, and use the API's revision checks to avoid overwriting concurrent updates.

### Bilingual Repository Policy
- Maintain **English and Chinese in parallel** for every content file (`README.md`, master lists, daily logs, reading notes under `notes/`, templates, drafts). Single-language exceptions: `AGENTS.md`, `llms.txt`, `skills/`, `.agents/`, `backup.md`, `source-watchlist.md`, and the untracked local `ideas.md` (Chinese only).
- Mirror paths under `zh/` (e.g., `papers.md` ↔ `zh/papers.md`, `legged-daily/YYYY-MM-DD.md` ↔ `zh/legged-daily/YYYY-MM-DD.md`), creating missing mirror directories as needed.
- Start every bilingual file with the exact Line-1 language switch before the H1 title:
  - English: `**English** | [中文](<relative-path-to-zh-mirror>)`
  - Chinese: `[English](<relative-path-to-en-original>) | **中文**`
- Create, update, or remove both languages in the same change with synchronized translated content; never commit or merge broken bilingual parity.

### Formal vs. Draft Push Boundary
- Preview drafts under `drafts/` and `zh/drafts/` may be committed and pushed for review as defined in **Draft GitHub Preview Policy** inside [`.agents/skills/legged-daily-curation/SKILL.md`](.agents/skills/legged-daily-curation/SKILL.md). Do not edit formal files (`legged-daily/`, master lists, templates) or push formal-file changes without explicit user confirmation.

## Curation & Maintenance Routing

Whenever asked to search for updates, run scheduled daily tracking, prepare `drafts/`, clean up entries, or curate master lists, read and follow [`.agents/skills/legged-daily-curation/SKILL.md`](.agents/skills/legged-daily-curation/SKILL.md) before acting.

## Safety and Quality Bar

- Do not invent papers, repositories, datasets, openings, faculty positions, or lab details.
- Distinguish clearly between verified facts and tentative inferences.
- Prefer current, citable, high-signal information over broad or noisy lists.
- If a requested update cannot be verified from available sources, say what is uncertain and suggest the most useful next check.
- Omit unknown fields instead of filling placeholders.
- Keep outputs focused, practical, and decision-oriented.
- Preserve Markdown readability for direct GitHub browsing.
- Avoid adding private or sensitive information to the repository.
- Follow **Draft GitHub Preview Policy** for what may be pushed. Do not perform other public actions (PRs, issue comments, releases, etc.) unless the user has explicitly authorized them.
