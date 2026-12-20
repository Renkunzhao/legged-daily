[English](../README.md) | **中文**
# 腿足机器人研究索引

一个面向 **腿足机器人** 领域的 curated index 与知识库，**既支持人类在 GitHub 上直接阅读浏览，也可作为结构化资源库供 AI 调研与编程 Agent 检索使用**，重点提供：
- 通过 master lists 进行长期检索
- 通过日期日志进行每日发现
- 兼顾人类阅读与 Agent 检索的清晰 Markdown 结构

本仓库用于支持从事腿足运动及相关方向的学生、研究者和 AI Agent 进行 **研究发现、方向定位、工具/数据集选型和长期参考**。

> 本仓库是 curated index 与知识库，不是 benchmark、ranking 或 evaluation。
> 条目基于公开信息整理，目标是在 GitHub 中保持有用、可读、可维护。

---

## Master Lists

- [papers.md](papers.md) — 长期 curated 论文列表
- [repos.md](repos.md) — 长期 curated 仓库和工具列表
- [datasets.md](datasets.md) — 长期 curated 数据集列表（机器人动作、人体动捕、动物动捕、视频、优化生成、实机采集、物理参数）
- [labs.md](labs.md) — 实验室、教授和相关研究者来源网络
- [jobs.md](jobs.md) — 活跃或 watchlist 状态的学术/工业机会列表

## 每日日志

- [legged-daily/](legged-daily/) — 按日期记录的每日更新和新发现

## 阅读笔记

- [notes/](notes/README.md) — 精选论文的详细阅读笔记（内容概括、结果、注意事项）；每篇论文在 [papers.md](papers.md) 中另有简短条目

## 供 AI Agent 使用

本仓库可直接作为研究 Agent、社区其他用户 Agent 以及编程 Agent 的外部资源库：

- **Research / Web Agent（`llms.txt`）**：先读取 [`llms.txt`](../llms.txt)（或远程原始文件 `https://raw.githubusercontent.com/Renkunzhao/legged-daily/main/llms.txt`），即可获取紧凑的分类导航、原始文件链接和检索规范。
- **便携式 Agent Skill（[`skills/legged-robotics-kb/SKILL.md`](../skills/legged-robotics-kb/SKILL.md)）**：
  - **跨平台 / 社区安装**：运行 `npx skills add Renkunzhao/legged-daily`，或将 `skills/legged-robotics-kb` 软链接到 `~/.claude/skills/` 或 `~/.agents/skills/`。
  - **Antigravity 全局跨项目复用**：在 `~/.gemini/config/skills.json` 中添加 `{ "path": "/path/to/legged-daily/skills" }`（在本仓库内会通过 [`.agents/skills.json`](../.agents/skills.json) 自动发现）。
- **本地克隆 / 工作区直连**：阅读 [`AGENTS.md`](../AGENTS.md) 的 Agent 在回答研究或工程问题时会自动进入 **只读检索模式**，优先检索根目录英文主列表并跳过 `zh/` 与 `drafts/` 中的重复内容。

## 搜索策略

发现来源按以下层级展开：

1. **优先会议/期刊** — arXiv, IROS, ICRA, RA-L, RSS, IJRR, Science Robotics, T-RO, CoRL, CVPR, ICCV, ECCV, NeurIPS, ICLR, AAAI；图形学/动画：ACM TOG（SIGGRAPH、SIGGRAPH Asia）、SCA、Eurographics。
2. **已跟踪实验室和研究者** — 记录在 [labs.md](labs.md) 中的主页、GitHub、X、Google Scholar、YouTube、Bilibili 等渠道。
3. **聚合来源** — 非实验室、非会议期刊的信息流，例如 arXiv category RSS、curator accounts、industry media、community channels，维护在 [source-watchlist.md](../source-watchlist.md)。
4. **相邻高信号来源** — 仅在与腿足机器人明确相关时纳入。

## 模板与草稿

本仓库依据 [AGENTS.md](../AGENTS.md) 借助 Agent 维护。[templates/legged-daily-template.md](templates/legged-daily-template.md) 定义每日输出格式，[drafts/](drafts/) 存放正式发布前可推送到 GitHub 预览的工作草稿。

---

## 仓库工作方式

### 每日日志

每日日志记录新发现的：
- 论文
- 仓库
- 数据集
- 实验室 / 教授信号
- 招聘信号

每日文件保存于：
- `legged-daily/YYYY-MM-DD.md`

### Master lists

Master lists 只保留值得长期检索的信息。

- `papers.md`、`repos.md` 和 `datasets.md` 是 curated reference lists
- `labs.md` 是持续增长的 source network
- `jobs.md` 跟踪活跃或 watchlist 状态的机会

---

## 当前范围

本仓库关注腿足机器人及相邻主题，包括：
- 四足、人形、双足和多足系统
- 运动、全身控制和 MPC
- 强化学习、模仿学习和机器人学习
- 感知、地形适应和 sim-to-real 迁移
- 相关实验室、教师团队、开源项目和招聘信号
