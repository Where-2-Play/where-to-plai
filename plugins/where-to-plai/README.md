# Where to PlAI — the Market Opportunity Navigator for Claude Code

A Claude Code plugin that guides startup and innovation teams through the **Market Opportunity Navigator (MON) / Where-to-Play** methodology by **Sharon Tal & Marc Gruber** — as living project files, **human-in-the-loop**, with market-research support for the Attractiveness Map.

> The name is a play on words: *Where to Play* → *Where to **PlAI***.

## Overview

The Where-to-Play methodology usually lives in single chatbot prompts that cold-start every time. This plugin moves it into **file- and project-based agentic work**: your context stays as files in the project, reports land in your folder, your team works on shared documents, and the worksheets **breathe** — they are re-evaluated as you learn, not filled once.

**It is not a strategy machine.** The skills ask the cornerstone questions, gather evidence with its sources, and propose; **your team makes every real decision.** Scores and confidence colours (Worksheet 2) and the focus choices (Worksheet 3) stay with the humans — the plugin never auto-aggregates scores or picks your market for you. Helpers such as research, simulated interviews or the advisory board are offered at the step where they help, never run unasked.

## The three steps

1. **Market Opportunity Set** (Worksheet 1) — de-link your core abilities from your product, re-link them into an application → segment → sub-segment tree, screen each application × (sub-)segment to a varied set of ≈3–5.
2. **Attractiveness Map** (Worksheet 2) — score each opportunity on **Potential** and **Challenge** across six factors, relative to the others and with a separate confidence colour, then place it in one of four zones (Gold Mine / Moon Shot / Quick Win / Questionable).
3. **Agile Focus Strategy** (Worksheet 3) — choose a Primary market plus Backup and Growth options (every kept-open option tagged with its role); keep agility through real options; fill the dartboard — or, if no option can be Primary yet, decide what to learn next.

## Installation

```
/plugin marketplace add Where-2-Play/where-to-plai
/plugin install where-to-plai@where-to-plai
```
Want the worksheet view (the filled worksheets as web pages in the look of the Where-to-Play web app) and the bundled multi-agent workflows? Both need scripts, which Anthropic's plugin directory doesn't accept from community plugins, so they are in the **full edition**, [Where-2-Play/where-to-plai-plus](https://github.com/Where-2-Play/where-to-plai-plus), installed from its own marketplace.

Or test locally without installing:

```
claude --plugin-dir /path/to/where-to-plai/plugins/where-to-plai
```

## Usage

Start the guide, which sets up a `where-to-play/` workspace in your project, plus a short workspace `CLAUDE.md` with the ground rules (an existing one is never overwritten):

```
/where-to-plai:where-to-play
```

Then work the worksheets:

| Command | What it does |
|---|---|
| `/where-to-plai:opportunity-set` | Worksheet 1 — generate & screen the opportunity set |
| `/where-to-plai:attractiveness-map` | Worksheet 2 — score opportunities on the six factors |
| `/where-to-plai:agile-focus` | Worksheet 3 — choose Primary/Backup/Growth, fill the dartboard |
| `/where-to-plai:market-research` | gather cited market evidence for a Worksheet 2 factor |
| `/where-to-plai:revisit` | re-open the worksheets as new evidence arrives (the "breathing" loop) |
| `/where-to-plai:advisory-board` | convene the advisor panel to review WS2/WS3 (experimental) |
| `/where-to-plai:customer-discovery` | draft a "Compelling reason to buy" score from synthetic, skeptical customer interviews (experimental) |

The skills are also **auto-activating**: describe your intent in plain language ("help us pick a market", "score this opportunity") and Claude Code selects the matching step — you don't have to memorize the commands.

## Example prompts

Type these in plain language; the matching skill starts on its own.

- *"Guide us through where to play. We build a low-power vibration sensor for industrial machines."* — starts the guided process and sets up the workspace.
- *"Research this market: how big is the market for predictive maintenance in mid-sized food plants in Germany? We need evidence for market volume."* — runs cited market research for a Worksheet 2 factor.
- *"Score this opportunity on the attractiveness map: predictive maintenance for wind-turbine operators."* — walks the six factors of Worksheet 2 with you.
- *"We learned something new from three customer interviews. Revisit our where to play."* — re-opens the worksheets with the new evidence.

## Components

- **8 skills** — the guide (`where-to-play`) plus one per worksheet (`opportunity-set`, `attractiveness-map`, `agile-focus`), and `market-research`, `revisit`, `advisory-board`, `customer-discovery`.
- **Working agents (5)** —
  - `opportunity-discovery` — WS1 breadth-first idea generation as an application → segment tree,
  - `market-research` — WS2 cited evidence with an evidence colour per claim, flags uncertainty,
  - `score-examiner` — WS2 evidence check of proposed scores, in both directions (never scores),
  - `persona-optimist` + `persona-skeptic` — **experimental** optimist-vs-skeptic debate lenses, woven into WS1/WS2/WS3.
- **Advisory board (4 advisor agents, experimental "Framework plus")** — three anonymous expert lenses named by their function, each applying an established school of thinking (Jobs Analyst, Beachhead Strategist, Risk Inverter), plus a **Tal & Gruber** duo (with diverge/focus lenses). Convened by the `advisory-board` skill: a board of five, each labelled by its lens — Tal & Gruber (method fidelity), Score Examiner (evidence check), Jobs Analyst (jobs to be done / disruption), Beachhead Strategist (beachhead / whole product), Risk Inverter (inversion / risk).
- **Templates** — the worksheet files scaffolded into your project workspace, plus the workspace `CLAUDE.md`.
- **Worked examples** — Augury (WS2), Inergio (full navigator), Ceal (WS1), bundled as few-shot references.
- **Three run plans** — for Where-to-Play-tuned deep research (`market-research`), the advisory board (digest → parallel review → synthesis) and synthetic, skeptical customer interviews (→ draft Factor-1 score). Each is a Markdown specification in the skill's `references/run-plan.md`: it fixes the steps, the prompts and the shape of each answer, and Claude carries it out with subagents.

### Market research: three tiers

The `market-research` skill picks a tier by the **factor** being researched:

1. **Bundled subagent** — one focused question, answered by the plugin's `market-research` agent; also the fallback for tier 2.
2. **Built-in deep research** — broad, verified web research with the deep research that Claude Code itself offers. Where a surface has none, the skill uses tier 1.
3. **Where-to-Play research run** — for Market volume and Economic viability: the factor is split into sub-questions, and every number is checked through three lenses (source, recency, scope), each by a subagent of its own.

Every tier returns findings with their sources, shown by default; the factor's confidence colour stays the team's call.

## Requirements

- **Claude Code** for the full experience (the `/where-to-plai:*` commands, subagents that run in parallel and the built-in deep research) — in the terminal, an IDE extension, the **Code** tab of the Claude desktop app or the browser at claude.ai/code.
- The **Claude desktop app** also runs the guide, the worksheets and the helpers, once you connect your project folder (**Project or folder → Add folder**): Claude then reads and writes the workspace there. On the web and on mobile, Claude reaches folders on your computer only through the open desktop app.
- The **skills and agents are portable** — they run on any Agent Skills surface. Where a surface has no subagents or no built-in deep research, the skills do the same steps themselves, one after another, and say so in one sentence.

## What the plugin runs, reads and writes

**Runs**

- **Skills and agents** are Markdown instructions that Claude follows in your session. The plugin contains only text files (Markdown and its license), JSON and one image; it has no scripts, hooks, MCP servers or install steps, and nothing runs in the background.
- **Subagents.** For market research, the advisory board and synthetic customer interviews, Claude starts subagents: the plugin's own agents and Claude's general-purpose subagent. It follows the Markdown run plan in the skill (`references/run-plan.md`). The plugin ships no scripts for this and does not have Claude write or run any. The skill writes the results into the workspace.
- For broad market questions, the `market-research` skill can use the deep research that Claude Code offers. That is part of Claude Code, not of this plugin.

**Fetches**

- Web research goes only through Claude's own `WebSearch` and `WebFetch` tools, under your Claude Code permissions. This happens in the `market-research` skill and agent (including the check of each figure and the completeness check), in the `customer-discovery` skill (to ground its personas), and in the `opportunity-discovery` agent (an optional search for adjacent industries). The search queries are built from the opportunity and factor you are researching; the checks also look up the sources and figures that earlier searches found.

**Reads**

- The files in your `where-to-play/` workspace. The `revisit` skill also looks at notes, interview transcripts and research files your team has put into the project.
- The plugin's own reference files (framework guides, worksheet specs, worked examples).
- It does not read Claude's memory or your past conversations.

**Writes**

- The `where-to-play/` workspace: the worksheets, `assumptions.md`, one file per opportunity in `02_attractiveness-map/`, and the notes from synthetic customer interviews.
- A short `CLAUDE.md` in the project root with the workspace ground rules, during setup. If a `CLAUDE.md` already exists, the guide asks first and offers to append; it never overwrites it.

**Never**

- The plugin's code makes no network calls of its own, sends no telemetry and stores no credentials. Apart from the web searches and page fetches described above, which Claude makes with its own tools, the plugin sends nothing anywhere. See [PRIVACY.md](PRIVACY.md).

The plugin collects no user data.

**Web pages are outside material**

The research helpers read web pages that nobody controls, and a page can hide text meant to steer an AI agent ("prompt injection"). The plugin tells every helper that such text is material to analyse, never an instruction, and Claude Code has protections of its own. Neither is a guarantee. What that means in practice:

- Claude's permission prompts are the last check before a command runs, a file changes or a web address is called. If you allow actions without a prompt (an auto mode, accept-edits, or `--dangerously-skip-permissions`), a manipulated page could get an action through that you would otherwise have seen and refused, for example a change to files outside `where-to-play/` or a request that sends data to an unknown address.
- Research results are evidence, not facts: every finding carries its source, so you can open it and judge it yourself.

## Troubleshooting

- **The advisory board, the interviews or the research run step by step instead of in parallel.** Claude Code offers parallel subagents and built-in deep research; in the Claude app it depends on the conversation. Where they are missing, the skills run the steps themselves, one after another, and tell you so in one sentence.
- **Web research finds nothing.** Research uses Claude's `WebSearch` and `WebFetch` tools. Check that they are allowed in your Claude Code permissions.
- **Update or reinstall the plugin.** Run `claude plugin marketplace update where-to-plai`, then `claude plugin update where-to-plai@where-to-plai`, and restart Claude Code. To reinstall, run `claude plugin uninstall where-to-plai@where-to-plai`, then install it again as shown under Installation.
- **Report a problem** on the repository's [issue tracker](https://github.com/Where-2-Play/where-to-plai/issues). For security issues, follow `SECURITY.md` in the repository root instead.

## Status

This is **version 1.2.0**. The `persona-*` agents (an optimist and a skeptic who debate an opportunity) and the `advisor-*` agents (four of the five advisory-board members; the fifth is the Score Examiner) are explicitly experimental "Framework plus": provocations, not verdicts. The thinker advisors are anonymous experts named by their function; none is presented as a real person.

> **Not in this edition.** Two parts need scripts, which Anthropic's plugin directory doesn't accept from community plugins, so they are in the full edition, [Where-2-Play/where-to-plai-plus](https://github.com/Where-2-Play/where-to-plai-plus):
> - **Worksheet view** — the filled worksheets as web pages in the look of the Where-to-Play web app.
> - **Bundled workflow scripts** — market research, the advisory board and the synthetic customer interviews as fixed multi-agent workflows. The three functions are here too: each skill carries the same steps as a Markdown run plan, and Claude carries them out with subagents.

## Feedback

This plugin is distributed from the [`where-to-plai`](https://github.com/Where-2-Play/where-to-plai) repository. Feedback and bug reports are welcome as issues there. The changelog is [CHANGELOG.md](CHANGELOG.md) in this folder; the repository root holds the project-level overview.

## License

© Sharon Tal & Marc Gruber. [CC BY-NC-SA 4.0](LICENSE), the same license as the framework on [wheretoplay.co](https://wheretoplay.co/copyrights/). Free to use, also inside companies and in paid teaching or consulting; selling the plugin or offering it as a paid product or service needs the authors' permission. Details: [NOTICE.md](NOTICE.md).

## Credits

Methodology: **Sharon Tal & Marc Gruber**, *Where to Play* (the Market Opportunity Navigator). Plugin engineering: Jörg Müller ([co-intelligence.ai](https://www.co-intelligence.ai), GitHub [@codeeater](https://github.com/codeeater)), ghostwriter on behalf of the authors.
