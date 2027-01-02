# Architecture & Design Principles

How the plugin is built and *why* — the decisions that make it a **workspace** for the Market
Opportunity Navigator rather than a "strategy machine". This page covers the repository layout, how
skills and agents are discovered and wired together with the run plans, the tiered market-research
design, what is portable versus Claude-Code-only, and the human-in-the-loop stance that governs all of it.

## Single-plugin marketplace layout

The repository is a **self-hosted Claude Code marketplace that ships exactly one plugin**. Two manifests
sit at two levels:

- **Repo root — `.claude-plugin/marketplace.json`.** Declares the marketplace `where-to-plai` and lists a
  single plugin whose `source` is `./plugins/where-to-plai`. This is what `/plugin marketplace add
  Where-2-Play/where-to-plai` reads.
- **Plugin — `plugins/where-to-plai/.claude-plugin/plugin.json`.** The plugin manifest: name
  `where-to-plai`, version `1.2.2`, license `CC-BY-NC-SA-4.0`, © Sharon Tal & Marc Gruber.

The important structural choice is that the plugin lives in the **`plugins/where-to-plai/` subfolder, not
at the repo root**. Only that subfolder is the plugin `source`, so **only it enters the install cache**
when a user installs. Everything that supports the project but should not travel with the installed
plugin — `docs/`, the repo-root license files, and community/contribution files — stays **outside the
installable footprint**. Users get the skills (with the run plans), agents, templates and worked examples; they do
not get the documentation tree or repo scaffolding bloating their plugin cache.

```
where-to-plai/                   (repo root — github.com/Where-2-Play/where-to-plai)
├── .claude-plugin/
│   └── marketplace.json         marketplace manifest → source: ./plugins/where-to-plai
├── docs/                        this documentation (NOT installed)
└── plugins/
    └── where-to-plai/           ← the installable plugin (this subfolder is the cache)
        ├── .claude-plugin/plugin.json
        ├── README.md · CHANGELOG.md · LICENSE · NOTICE.md · PRIVACY.md
        ├── skills/              8 skills (3 with a run plan in references/)
        ├── agents/              9 agents
        └── assets/templates/    worksheet templates + workspace CLAUDE.md scaffolded into a project
```

> Worked examples (Augury, Inergio, Ceal) are **not** under `assets/` — they live beside the skills that use them, under `skills/<skill>/references/examples/`. See [examples.md](examples.md).

Install: `/plugin marketplace add Where-2-Play/where-to-plai` then
`/plugin install where-to-plai@where-to-plai`. To test without installing, point Claude Code at the plugin
folder directly: `claude --plugin-dir /path/to/where-to-plai/plugins/where-to-plai`.

## Auto-discovery: skills and agents

The plugin declares **no explicit component lists** in `plugin.json` — the manifest carries only metadata
(name, version, description, author, links, license, keywords, and the listing icon `./.claude-plugin/icon.png`). Components are picked up by **convention-based
auto-discovery** from their directories:

- **`skills/`** — one subfolder per skill, each with a `SKILL.md` (plus optional `references/`). The `SKILL.md` frontmatter `description` is what makes
  a skill **auto-activating**: describe intent in plain language ("score this opportunity") and Claude Code
  matches it, so users don't have to memorize the `/where-to-plai:*` commands. **8 skills** ship — the
  `where-to-play` guide, one per worksheet (`opportunity-set`, `attractiveness-map`, `agile-focus`), plus
  `market-research`, `revisit`, `advisory-board` and `customer-discovery`.
- **`agents/`** — one Markdown file per subagent, discovered by filename. **9 agents** ship: 5 working
  (`opportunity-discovery`, `market-research`, `score-examiner`, and the experimental `persona-optimist`, `persona-skeptic`)
  and 4 experimental advisory-board `advisor-*` agents.

The plugin ships **no scripts** and does not have Claude write or run any: the three multi-step runs come
as Markdown run plans inside their skills (`references/run-plan.md`); see [run-plans.md](run-plans.md) for why.

## Component wiring: skills call agents and follow run plans

Skills are the orchestration layer. They read and write the `where-to-play/` workspace files and, when a
step needs heavier lifting, delegate to agents:

- **Skill → agent.** A skill starts a bundled agent as a subagent, e.g. the `market-research` skill
  (Tier 1) starts `where-to-plai:market-research`, and the working WS1/WS2
  agents (`opportunity-discovery`, `score-examiner`, `persona-*`) run in isolated context and hand back a
  distilled result. See [agents.md](agents.md).
- **Skill → run plan.** The `market-research` (Tier 3), `advisory-board` and `customer-discovery` skills
  each read their `references/run-plan.md` and carry out its steps: some by Claude in the session, the
  others by subagents started in parallel. The plan fixes the steps, prompts and the shape of each answer.

## The tiered market-research design

The `market-research` skill picks its tier by the **factor** being researched:

1. **Tier 1 — bundled subagent.** The `market-research` agent, started as a subagent. For a single focused
   question, and the fallback for Tier 2. **Portable** — it runs on any surface with subagents.
2. **Tier 2 — built-in deep research.** The broad, verified web research the surface itself offers
   (scope → parallel search → fetch → verify → cited synthesis); Claude Code has one. The
   default for broad/open questions and for the non-quantitative factors. Where a surface has none, the
   skill uses Tier 1.
3. **Tier 3 — the Where-to-Play research run, carried out from the skill's run plan.** Factor-tuned; scopes into
   falsifiable sub-questions, then checks **every number** through its own three-lens panel (source / recency /
   scope) plus a completeness critic. Applies to
   exactly the two quantitative factors — **Market volume** and **Economic viability**.

The `--wtp` / `--deep` flags let the team override the default explicitly. Whatever the tier, the
output is the same shape: findings with their sources and a 🔴/🟠/🟢 evidence colour per claim, plus an
open-questions list; the factor-level confidence colour stays the team's call. **The plugin never hard-depends
on one surface.** Where subagents are missing, the three skills go through the same steps themselves, one
after another, and tell the team so in one plain sentence, without tool names.

## Portability: what runs where

| Component | Runs on any Agent Skills surface | Needs more |
|---|---|---|
| Skills (8) | ✅ | |
| Agents (9) | ✅ | |
| Run plans (3) | ✅ step by step | parallel, independent runs need subagents |
| Built-in deep research (Tier 2) | | ✅ a surface that offers it (Claude Code does) |

**Skills and agents are portable** — they are plain Markdown and run wherever the Agent Skills spec is
supported. **Only the parallel subagent runs and the built-in deep research depend on the surface**,
and every skill that uses them degrades gracefully where they are absent.

## Human-in-the-loop: the governing stance

Every design decision above serves one principle: **this is not a strategy machine.** The plugin asks the
cornerstone questions and gathers evidence; **the team makes every real decision.**

- **Scoring stays with humans.** The `market-research` engines return *evidence only* and are explicitly
  forbidden from assigning or implying a factor score or factor-level confidence colour — the team sets
  both on Worksheet 2, as two separate decisions. The plugin **never auto-aggregates scores**.
- **The focus choice stays with humans.** The plugin **never picks the market** on Worksheet 3; it lays out
  Primary / Backup / Growth options, roles and investment levels with a proposal each, and writes only what
  the team decided.
- **Helpers are offered, not run.** Research, simulated interviews, the evidence check, debates and the
  advisory board are offered in one plain sentence at the step where they help, and started only on a yes.
  Synthetic-persona output is labelled as a directional assumption, never as research.
- **Provocations, not verdicts.** The `persona-*` and `advisor-*` agents are experimental "Framework plus".
  They surface diverse lenses, disagreements and assumptions to test — they do **not** score or decide, and
  the thinker lenses are anonymous experts, never presented as a real person.
- **Longitudinal "breathing".** The worksheets are **living files** in the project, not a one-off snapshot.
  The `revisit` skill re-opens them as new evidence arrives and prompts re-evaluation instead of silently
  overwriting prior judgement.
- **File- and project-based.** Context lives as files in `where-to-play/`, and outputs land in the folder —
  so the team's knowledge accrues in the workspace rather than evaporating in a chat. At setup the guide also
  writes a short workspace `CLAUDE.md` (from `assets/templates/workspace-CLAUDE.md`; an existing one is never
  overwritten), so the ground rules hold even when no Navigator skill is active.

## See also

- [run-plans.md](run-plans.md) — the three run plans and the tiered research design
- [skills.md](skills.md) — the eight skills and how they orchestrate a session
- [agents.md](agents.md) — the working agents and the experimental advisory board
