---
name: market-research
description: "This skill should be used to gather market evidence for a Worksheet 2 factor of the Market Opportunity Navigator — the 'deep research' support for the Attractiveness Map. Triggers include 'research this market', 'market research for worksheet 2', 'how big is this market', 'find evidence for market volume', 'research the competition', 'TAM SAM SOM for this opportunity', 'validate this assumption with research', 'who are the competitors', 'deep research this factor', 'summarise our desk research for a factor'. Use it to run focused, cited market research per opportunity/factor and write the evidence into the workspace with confidence flags."
argument-hint: "<opportunity> [factor: e.g. market-volume | economic-viability | external-risk] [--deep | --wtp]"
---

# Market Research (Worksheet 2 support)

Gather **cited, uncertainty-flagged** market evidence to inform Worksheet 2 scoring. This skill collects evidence; it **does not set scores** — the team scores on Worksheet 2 using this evidence.

## Three research tiers

Pick the tier by the factor:

- **Tier 3** (the plugin's own WtP research run, `references/run-plan.md`) for **exactly two factors — Market volume and Economic viability**; its number cross-checking is built for these.
- **Tier 2** (the built-in deep research of this surface) for every other factor (Time to revenues, Implementation obstacles, External risks) and every broad or open question (competitor landscape, general context). If this session offers no built-in deep research, use Tier 1 for these.
- **Tier 1** (the bundled `market-research` subagent) for a single focused question, and as the fallback for Tier 2.
- Explicit flags override the default: **`--deep` → Tier 2**, **`--wtp` → Tier 3**.
- **Where subagents are missing**, research the question yourself by `references/research-guide.md`. Never let a missing tool block the research. Tell the team in one plain sentence, without tool or tier names — e.g. *"I can't call research helpers here, so I'll do the research myself, step by step — same goal, fewer cross-checks."*

For Tier 2 or 3, give the team a **one-line qualitative heads-up, then proceed** — no confirm-gate, no cost/time estimate. E.g. *"Running a WtP-tuned deep research pass that cross-checks every figure and flags confidence; I'll write the cited evidence into the workspace."*

### Tier 1 — Bundled subagent
Start the plugin's `where-to-plai:market-research` agent as a subagent and pass it the opportunity, the factor/assumption and the constraints (segment, geography, horizon). Brief it like this:

> Research ‹factor› for the opportunity ‹opportunity›. Constraints: ‹segment / geography / horizon›. Return findings each with its source and a 🔴/🟠/🟢 evidence colour, plus an open-questions list. Evidence only — no score, no factor-level confidence.

It returns a source-cited summary from an isolated context; for several independent questions, start one subagent per question in parallel.

### Tier 2 — Built-in deep research (broad rigor)
Where this session offers a built-in deep-research capability (Claude Code does), hand it the question in one line: *‹opportunity› — ‹factor›: ‹the specific market question, with segment/geography/horizon›*. It is part of Claude, not of this plugin. Generic deep research (scope → parallel search → fetch → verify → cited synthesis): strong breadth and verification, but **not** WtP-tuned.

### Tier 3 — WtP research run (factor-tuned, numbers cross-checked)
`references/run-plan.md` fixes the steps, prompts, lenses and the shape of each answer.

1. Read `references/run-plan.md` in full.
2. Collect the inputs: `opportunity`, `factor`, `constraints` (segment / geography / horizon).
3. Run the five steps with subagents as the plan says. Keep its steps, prompts, lenses and shapes as they are; the number cross-checking is the point of this tier, so don't drop or merge steps. Running it is what the team asked for when they asked for this research.
4. If a step fails, repeat it once; if it fails again, go on with what you have and say what is missing from the result.

You split the factor into falsifiable sub-questions (top-down + bottom-up for sizing) and fan out one search subagent per sub-question. Then **every number is checked through three lenses** (source credibility / recency / scope match, one subagent per figure and lens, majority rule, downgrading confidence on figures that fail), and a fresh subagent acts as **completeness critic** for gaps. The result carries 🔴/🟠/🟢 flags, ranges where sources disagree, and prioritised open questions — **evidence only, never a score**.

## What to do (any tier)

1. **Frame the question.** Name the opportunity and the factor / assumption that needs evidence. Pull open assumptions from `where-to-play/assumptions.md` when present, and **research the riskiest one first** — the one that, if wrong, would sink the opportunity (for a fresh map usually the compelling reason to buy).
2. **Pick the tier** per the rules above; for Tier 2/3, give the heads-up and proceed.
3. **Demand honesty about uncertainty.** Distinguish evidenced from inferred or unknown, and researchable risk from irreducible uncertainty — there is no crystal ball, so name what more searching cannot settle rather than papering over it. **Flag low-confidence claims rather than assert them.** Treat any unsourced number as an assumption, not a fact.
4. **Write evidence into the workspace.** Append findings to the factor section of `where-to-play/02_attractiveness-map/<opportunity>.md`, each with its source link and an evidence colour per claim (🔴 none / 🟠 some / 🟢 significant). Leave the factor's Score and Confidence fields to the team. Keep desk research and synthetic-persona output (from `customer-discovery`) apart and labelled by kind — synthetic output is a directional assumption to validate with real people, never "research". Add still-open questions to `where-to-play/assumptions.md`. Before handing back, check that every appended finding carries its source and colour.
5. **Hand back.** Summarise what is evidenced vs. still assumed, **showing each finding's source (inline link or short citation) by default**, not only on request, and name the kind of evidence (desk research, synthetic personas, the team's own customer conversations). You may propose a factor-level confidence colour with a one-line reason, as a separate question from the score — the team sets it. Then return to the `attractiveness-map` skill so the team can (re)score with this evidence.

## Boundaries

- Evidence in; scores and factor-level confidence colours are set **by the team** — research never "decides" a factor, in any tier.
- Prefer primary and recent sources; cross-check figures across ≥2 independent sources before treating them as solid.
- Market figures drift and sources disagree — present ranges and disagreements honestly, not a single confident number.

## Additional resources

- `references/research-guide.md` — how to brief the engine per factor, source-quality and cross-checking rules, the evidence colours, the "surface uncertainty, don't bluff" (I-CALM) principle, and tier-selection guidance.
- `references/run-plan.md` — the Tier 3 research run: steps, prompts, verification lenses and the shape of each answer.
