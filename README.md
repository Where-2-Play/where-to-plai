# Where to PlAI

[![CI](https://github.com/Where-2-Play/where-to-plai/actions/workflows/validate-plugin.yml/badge.svg)](https://github.com/Where-2-Play/where-to-plai/actions/workflows/validate-plugin.yml)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey)](plugins/where-to-plai/NOTICE.md)
[![Release](https://img.shields.io/github/v/release/Where-2-Play/where-to-plai)](https://github.com/Where-2-Play/where-to-plai/releases)
[![SkillSpector](https://github.com/Where-2-Play/where-to-plai/actions/workflows/skillspector.yml/badge.svg)](https://github.com/Where-2-Play/where-to-plai/actions/workflows/skillspector.yml)
[![Built for Claude Code](https://img.shields.io/badge/Built%20for-Claude%20Code-blueviolet)](https://docs.claude.com/en/docs/claude-code)

A Claude Code plugin that guides startup and innovation teams through the Market Opportunity Navigator (Where-to-Play) as living project files.

## Table of Contents

- [Background](#background)
- [Install](#install)
- [Usage](#usage)
- [Documentation map](#documentation-map)
- [Repository layout](#repository-layout)
- [Status](#status)
- [Feedback](#feedback)
- [License](#license)

## Background

**Where to PlAI** carries the **Market Opportunity Navigator (MON) / Where-to-Play** methodology by **Sharon Tal & Marc Gruber** out of single chatbot prompts and into file- and project-based agentic work: your context stays as files in the project, reports land in your folder, and the three worksheets **breathe** — they are re-evaluated as you learn, not filled once. It is **not a strategy machine**: the plugin asks the cornerstone questions and gathers evidence, but your team makes every real decision — it never auto-aggregates scores or picks your market for you. The name is a play on words: *Where to Play* → *Where to **PlAI***.

## Install

```
/plugin marketplace add Where-2-Play/where-to-plai
/plugin install where-to-plai@where-to-plai
```

The Claude desktop app also works once you connect your project folder; see [Requirements](plugins/where-to-plai/README.md#requirements).

**Full edition.** Anthropic's plugin directory accepts only Markdown, text, JSON, YAML and images from community plugins, no scripts. That is why this edition leaves out two features that need scripts: the worksheet view (the filled worksheets as web pages in the look of the Where-to-Play web app) and the bundled multi-agent workflows. Both are in the full edition, [Where-2-Play/where-to-plai-plus](https://github.com/Where-2-Play/where-to-plai-plus), installed from its own marketplace.

Or test locally without installing:

```
claude --plugin-dir /path/to/where-to-plai/plugins/where-to-plai
```

## Usage

Start the guide, which sets up a `where-to-play/` workspace (plus a short workspace `CLAUDE.md` with the ground rules) in your project:

```
/where-to-plai:where-to-play
```

From there you work the three worksheets — Market Opportunity Set, Attractiveness Map, and Agile Focus Strategy — plus the supporting market-research, revisit, advisory-board and customer-discovery commands. The skills are also **auto-activating**: describe your intent in plain language and Claude Code selects the matching step. See [docs/usage.md](docs/usage.md) for the walkthrough and the [plugin README](plugins/where-to-plai/README.md) for the full command list.

## Documentation map

| Document | Purpose |
|---|---|
| [plugin README](plugins/where-to-plai/README.md) | Start here: what the plugin does, installation, requirements and troubleshooting. |
| [docs/usage.md](docs/usage.md) | Getting started and the day-to-day workflow through the worksheets. |
| [docs/methodology.md](docs/methodology.md) | The Market Opportunity Navigator / Where-to-Play methodology behind the plugin. |
| [docs/examples.md](docs/examples.md) | The bundled worked examples — Augury, Inergio, Ceal. |
| [docs/skills.md](docs/skills.md) | The 8 skills — the guide plus one per worksheet and the supporting steps. |
| [docs/templates.md](docs/templates.md) | The worksheet templates scaffolded into your project workspace. |
| [docs/agents.md](docs/agents.md) | The agent roster: 5 working agents (2 of them experimental personas) and the 4 experimental advisory-board advisors. |
| [docs/run-plans.md](docs/run-plans.md) | The three run plans (market research, advisory board, customer discovery) that Claude carries out with subagents, and the market-research tiers. |
| [docs/architecture.md](docs/architecture.md) | How skills, agents, run plans, and templates fit together. |
| [docs/development.md](docs/development.md) | How the plugin is built, checked and released. |
| [CHANGELOG](plugins/where-to-plai/CHANGELOG.md) | What changed in each version. |
| [PRIVACY](plugins/where-to-plai/PRIVACY.md) · [NOTICE](plugins/where-to-plai/NOTICE.md) | What happens to your data · what the license allows. |
| [CONTRIBUTING](CONTRIBUTING.md) · [SECURITY](SECURITY.md) · [CODE_OF_CONDUCT](CODE_OF_CONDUCT.md) | Feedback and pull requests · reporting a vulnerability · how we treat each other. |

## Repository layout

```
where-to-plai/
├── plugins/
│   └── where-to-plai/      # the installable plugin (skills with run plans, agents, templates, examples)
├── docs/                   # repository documentation (this map)
├── .github/                # CI (validate-plugin.yml) and issue templates
├── .claude-plugin/         # marketplace manifest
├── CODE_OF_CONDUCT.md      # Contributor Covenant 3.0
├── CONTRIBUTING.md         # feedback and contributions
├── SECURITY.md
└── LICENSE                 # CC BY-NC-SA 4.0
```

## Status

This is **version 1.2.1**. The `persona-*` agents (an optimist and a skeptic who debate an opportunity) and the `advisor-*` agents (four of the five advisory-board members; the fifth is the Score Examiner) are explicitly experimental "Framework plus": provocations, not verdicts. The thinker advisors are anonymous experts named by their function; none is presented as a real person.

## Feedback

Feedback and bug reports are welcome as [issues](https://github.com/Where-2-Play/where-to-plai/issues). Pull requests are possible after agreeing on them in an issue; see [CONTRIBUTING.md](CONTRIBUTING.md). For anything security-related, see the [security policy](SECURITY.md).

## License

© Sharon Tal & Marc Gruber. Licensed under **[CC BY-NC-SA 4.0](LICENSE)** (SPDX: `CC-BY-NC-SA-4.0`), the same license as the framework on [wheretoplay.co](https://wheretoplay.co/copyrights/). Free to use — also inside companies and in paid teaching or consulting — but not open source: selling the plugin or offering it as a paid product or service needs the authors' permission. Details, including the terms for the Where to Play logo: [NOTICE.md](plugins/where-to-plai/NOTICE.md). Plugin engineering by **Jörg Müller** ([co-intelligence.ai](https://www.co-intelligence.ai), GitHub [@codeeater](https://github.com/codeeater)), ghostwriter on behalf of the authors.
