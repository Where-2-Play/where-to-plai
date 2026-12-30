# Run plans

Three skills run work that one plain pass cannot do well: several reviewers or interviewees that
must not see each other's answers, and numbers that are checked one by one. Each of these skills
carries a **run plan**: a Markdown page in the skill's `references/run-plan.md` that fixes the
steps, the prompts and the shape of each answer. Claude reads the plan and carries it out with
subagents, in parallel where the plan says so.

> **Why there are no scripts in the plugin.** Anthropic's plugin directory currently accepts
> code (including workflow scripts) only from Verified organizations. Versions up to 1.0.4 shipped
> three pre-built workflow scripts; 1.1.0 shipped blueprints from which Claude wrote a
> workflow at run time. Since 1.1.1 the plugin neither ships scripts nor has Claude write or run
> any: the same steps are a run plan that Claude follows directly.

A run plan is never the entry point. The **skill** is: it picks the question, fills the plan's
inputs, runs the steps and writes the result into the `where-to-play/` workspace.

## How a skill runs its plan

1. The skill reads its `references/run-plan.md` in full.
2. It fills the plan's inputs from the team's request and the worksheets.
3. It runs the steps in order. Steps marked "you" are done by Claude in the session; the others
   go to subagents, all subagents of one step started in one turn so they run in parallel.
4. Each subagent is asked to answer in the JSON shape the plan gives for that step. The shape is
   requested in the prompt; nothing validates it at run time.
5. If a step fails, the skill repeats it once, then goes on with what it has and says what is
   missing from the result.

Because Claude follows the plan instead of a script, a run is less deterministic than a scripted
one: steps, prompts and shapes are fixed, the handling around them is not.

## Market research (Tier 3)

Where-to-Play-tuned deep research for a **Worksheet 2 factor** — the evidence engine behind the
Attractiveness Map. It gathers and cross-checks market evidence but **never assigns a score**; the
team scores. A shared framing block goes into every subagent prompt so each stays on-method
(evidence only, sourced fact vs. inference, the red/orange/green confidence scale).

Five steps:

1. **Scope** — Claude splits the factor into 2–5 *falsifiable* market sub-questions. Where the
   factor involves sizing, it produces both a top-down sub-question (analyst/industry reports) and
   a bottom-up one (customer counts × spend) so the estimates can be triangulated.
2. **Search** — one `market-research` subagent per sub-question, **in parallel**, each searching
   breadth-first, then fetching credible primary sources, dating every figure, and returning
   findings with sources, a confidence flag and an `is_quantitative` flag.
3. **Verify** — the quantitative claims are de-duplicated and capped (at 12), then each claim is
   checked through **three lenses**: *source credibility*, *recency/validity* and *scope match*,
   one subagent per figure and lens (up to 36, in batches if needed). A figure that fails the
   majority of its lenses has its confidence downgraded a notch (green→orange, orange→red) and
   carries the concerns forward. Three *different* lenses, not N identical refuters, because a
   market number can be wrong in three distinct ways.
4. **Synthesize** — Claude merges semantic duplicates, drops the unsupported and unsourced, and
   writes a distilled cited summary: a one-line headline state-of-evidence (no score),
   consolidated findings with confidence flags and ranges, and a prioritised open-questions list.
5. **Critique** — a fresh subagent acts as completeness critic and names what is still missing (an
   unanswered sub-question, a single-sourced number, an un-searched angle); those gaps go into the
   open-questions list.

Run by the **[`market-research`](skills.md)** skill as **Tier 3** — see the tier model below.

## Advisory board

Convenes the experimental "Framework plus" advisory board over the team's **Worksheet 2 and/or
Worksheet 3**. The board *provokes* — it surfaces agreements, disagreements and assumptions to
test — but **never scores or picks a market**. Its inputs are the worksheet (`ws2` / `ws3` /
`both`), the `workspace` path, an optional `focus`, and optionally a subset of the five members.

Three steps:

1. **Digest** — Claude reads the worksheet files and writes a faithful, compact digest (each
   opportunity's Overall Potential / Overall Challenge / zone / key assumptions, plus the
   Primary/Backup/Growth choices if Worksheet 3 is present). If it finds no populated worksheets,
   it stops with a clear "fill in the worksheets first" message — the board reviews an existing
   analysis, it does not create one.
2. **Board** — every board member reviews **in parallel**, each as its own subagent, through its
   own lens, returning strengths, concerns and assumptions to test. The board is five members,
   each labelled "Name — lens": Tal & Gruber — method fidelity, Score Examiner — evidence check
   (`score-examiner`), Jobs Analyst — jobs to be done / disruption, Beachhead Strategist —
   beachhead / whole product, Risk Inverter — inversion / risk. A subset can be convened on
   request; the synthesis names members by the same labels. The thinker lenses are anonymous
   experts; none is presented as a real person.
3. **Synthesis** — Claude, as the chair, merges semantically-equivalent findings into a
   **consensus tally** (how many *distinct* advisors independently raised each concern — a
   weight-of-agreement signal on findings, explicitly *not* a score or a ranking of
   opportunities), plus agreements, disagreements (naming who diverges), the top assumptions to
   test, and blind spots no advisor raised.

The independence of each advisor's subagent context is what makes the tally meaningful: recurrence
across separate lenses carries weight because none saw the others' answers.

Run by the **[`advisory-board`](skills.md)** skill.

## Customer discovery

Runs **synthetic, skeptical customer discovery** for a Worksheet 2 opportunity and proposes a
**DRAFT score for Factor 1 (Compelling reason to buy)**. Explicitly synthetic and directional — a
provisional draft to prep real interviews, never a substitute for getting out of the building.
Its inputs are the `opportunity`, plus optional `application`, `customer`, `value_prop` and
`workspace`.

Three steps:

1. **Personas** — one subagent with web search derives 4–6 **diverse** personas, searching for the
   real segment roles, pains, incumbents and budget realities. Diversity is required: it separates
   the economic **buyer** from the **user**, and includes a **skeptic**, an **incumbent-loyalist**
   and a **laggard** — not only the eager early adopter. If no personas can be derived, the skill
   stops and asks for at least an opportunity description.
2. **Interviews** — one subagent **per persona, in parallel**, role-plays a realistic interview.
   The prompt explicitly tells it to resist LLM sycophancy: voice real objections, status-quo
   inertia and switching costs, the "I already have a good-enough solution" reflex, and budget
   reality — and to call the reason to buy compelling only if it genuinely would be.
3. **Synthesis** — Claude distils a `draft_score` (Low / Mid / High / Super High) the human may
   accept or override, a **proposed, honestly judged** red/orange/green confidence colour the team
   accepts or changes (synthetic-only is typically orange), the rationale, the load-bearing
   assumptions to validate with real customers, and a 5–8-question **Mom-Test interview kit**
   about the customer's world and past behaviour. The result is stamped with a SYNTHETIC /
   directional-only note: persona output is an assumption to validate with real people, never
   research. The skill saves the full interviews to
   `02_attractiveness-map/<opportunity>-customer-interviews.md` by default.

Run by the **[`customer-discovery`](skills.md)** skill. There are no bundled customer-persona
agents — the personas are derived per opportunity.

## Where subagents are missing

The run plans need subagents, which Claude Code and other surfaces with an Agent tool offer. Where
a surface has none, the skill goes through the same steps itself, one after another, and tells the
team so in one plain sentence, without tool names. The plugin never blocks on a missing tool.

- **`advisory-board`** — Claude takes the five lenses in turn. The views then share one context
  and are less independent.
- **`customer-discovery`** — Claude derives the personas and role-plays each interview in turn.
  Shared-context role-play gives less persona independence and is treated as lower rigor.
- **`market-research`** — Claude researches the question itself by the skill's research guide,
  with fewer cross-checks.

### Market research: the three tiers

The `market-research` skill picks its tier by the **factor**:

1. **Tier 1 — bundled subagent.** The `market-research` agent, started as a subagent. For a single
   focused question, and the fallback for Tier 2.
2. **Tier 2 — built-in deep research.** The broad, verified web research that the surface itself
   offers (Claude Code does); it is part of Claude, not of this plugin. The default for broad or
   open questions and for the factors that are not number-heavy (Time to revenues, Implementation
   obstacles, External risks, competitor landscape, general context). Where a surface has no
   built-in deep research, the skill uses Tier 1.
3. **Tier 3 — the Where-to-Play research run.** Factor-tuned, cross-checks every number through the three
   lenses, carried out from the skill's run plan. It applies to **exactly two factors — Market
   volume and Economic viability**.

The `--wtp` flag forces Tier 3 and `--deep` forces Tier 2.

## See also

- [skills.md](skills.md) — the skills that carry these run plans and the entry points
- [agents.md](agents.md) — the subagents the run plans fan out to
- [architecture.md](architecture.md) — how the pieces fit together
