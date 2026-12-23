<a id="readme-top"></a>

<div align="center">

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Claude Code Agent Team — a battle-tested multi-agent delivery pipeline for Claude Code. You approve at two gates; a team-lead orchestrator, the sole git owner, drives specialists that build, review, wire and document. 200+ production releases, 9 specialized agents, 6 pipeline stages, 2 human approval gates, 4 commit checkpoints.">
</picture>
</p>

**Turn Claude Code into a coordinated AI dev team.**<br>
Nine specialized sub-agents, a six-stage delivery pipeline, agent memory, and review protocols —
extracted from a real production system that shipped **200+ releases** this way.

[**Quick start**](#quick-start) &nbsp;·&nbsp;
[**How it works**](#how-it-works) &nbsp;·&nbsp;
[**Features**](#features) &nbsp;·&nbsp;
[**The team**](#the-team) &nbsp;·&nbsp;
[**Playbook**](playbook/) &nbsp;·&nbsp;
[**FAQ**](#faq) &nbsp;·&nbsp;
[**اقرأ بالعربية ←**](README.ar.md)

[![verify](https://github.com/alikwan/claude-code-agent-team/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/alikwan/claude-code-agent-team/actions/workflows/verify.yml)
[![Made for Claude Code](assets/badges/badge-claude.svg)](https://docs.anthropic.com/en/docs/claude-code)
[![Docs — EN | AR](assets/badges/badge-docs.svg)](README.ar.md)
[![PRs welcome](assets/badges/badge-prs.svg)](CONTRIBUTING.md)
[![License: MIT](assets/badges/badge-license.svg)](LICENSE)

</div>

> **You don't need to be a specialist to build real software — you need to direct a team that is.**
> This playbook is that team, and the discipline that keeps it honest.
>
> — 200+ production releases &nbsp;·&nbsp; 1 person &nbsp;·&nbsp; 9 agents &nbsp;·&nbsp; a live Arabic-first platform

A production-proven playbook for multi-agent software development in Claude Code. A `team-lead`
orchestrator drives backend, frontend, QA, integration, security-review, migration-review, UI/UX,
and documentation sub-agents through a six-stage pipeline with commit checkpoints and verdict
protocols. Agents accumulate knowledge in a per-agent memory system, recurring bugs feed a
pattern library, and standing routine prompts keep quality from drifting. It ships with a
`CLAUDE.md` constitution template, a meta-prompt that generates one for your project, and a
complete worked Laravel + React example — all documented in English and Arabic.

## How it works

One session — the **orchestrator** — reads your project constitution, presents a plan, waits for
your approval, then drives the work through six stages by spawning specialist sub-agents. Every
reviewer ends with a verdict the orchestrator branches on, and every stage leaves a commit you
can inspect or roll back to.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" width="100%" alt="Six-stage pipeline diagram: a team-lead orchestrator drives Plan, parallel Build, Review, Integrate, Version and Document, and Release — with two human approval gates (G1 plan, G2 version), four commit checkpoints (A–D), and the exact verdict strings each reviewer must emit">
</picture>
</p>

Three ideas carry the weight. If you remember nothing else from this repo, remember these — the
full rationale is in [playbook/00-overview.md](playbook/00-overview.md).

<table>
<tr>
<td width="33%" valign="top">

`01` **A&nbsp;single&nbsp;git&nbsp;owner**

Only the orchestrator runs `git`/`gh`; commits happen at four named checkpoints. Merge conflicts between agents become structurally impossible, and history stays legible.

</td>
<td width="33%" valign="top">

`02` **Verdicts&nbsp;are&nbsp;contracts, not&nbsp;prose**

Every reviewer ends with an exact string (`QA APPROVED ✅`) the orchestrator branches on — so "it looks mostly fine," the classic soft failure of AI reviewing AI, is not a possible output.

</td>
<td width="33%" valign="top">

`03` **Judges&nbsp;don't&nbsp;hold&nbsp;pens**

Reviewers have no write tools; the one agent that *can* write during verification does not judge. Separating judgment from repair is what makes an approval mean something.

</td>
</tr>
</table>

> [!NOTE]
> **Not every change needs six stages.** A small fix that meets every box on a strict eligibility
> checklist takes the three-stage **hotfix lane** — Plan → Build + Review → Document + Release.
> Full mechanics: [playbook/01-pipeline.md](playbook/01-pipeline.md).

## Features

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/features/team.svg" width="40" height="40" alt="">

**Nine&nbsp;scoped&nbsp;agents**<br>
An orchestrator, parallel builders, read-only judges, a wiring agent, and a docs auditor — each a drop-in sub-agent file with its own tools, model tier, and verbatim report format. [`agents/`](agents/)

</td>
<td width="33%" valign="top">

<img src="assets/features/memory.svg" width="40" height="40" alt="">

**Persistent&nbsp;agent&nbsp;memory**<br>
A small, versioned notebook per agent: read at session start, appended before finishing. Six months in, a QA memory reads like a map of exactly where your codebase bites. [Chapter 06](playbook/06-memory-system.md)

</td>
<td width="33%" valign="top">

<img src="assets/features/patterns.svg" width="40" height="40" alt="">

**Bug&nbsp;patterns&nbsp;+&nbsp;phantom checks**<br>
Five recurring failure modes distilled from ~30 real review blockers, plus eight grep recipes that catch features built but never wired. [Chapters 04](playbook/04-bug-patterns.md) · [05](playbook/05-phantom-checks.md)

</td>
</tr>
</table>

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/features/routines.svg" width="40" height="40" alt="">

**Standing&nbsp;review&nbsp;routines**<br>
Scheduled prompts that sweep what per-change review cannot see: a daily code review, a recurring-pattern sweep, and a four-surface security sweep. [`prompts/`](prompts/)

</td>
<td width="33%" valign="top">

<img src="assets/features/constitution.svg" width="40" height="40" alt="">

**Constitution&nbsp;generator**<br>
A meta-prompt explores your repo, asks at most six questions, and writes a complete `CLAUDE.md`. Templates cover agent memory, API contracts, PR bodies, permissions, and CI. [`templates/`](templates/)

</td>
<td width="33%" valign="top">

<img src="assets/features/levers.svg" width="40" height="40" alt="">

**Cost&nbsp;levers&nbsp;built&nbsp;in**<br>
A three-stage hotfix lane for small fixes, model tiering that runs procedural reviewers on a cheap model, and conditional reviewers spawned only when the diff calls for them. [FAQ](docs/faq.md#how-much-does-a-pipeline-run-cost)

</td>
</tr>
</table>

## Quick start

Three copy-paste steps. Full walkthrough: [**docs/getting-started.md**](docs/getting-started.md)

**1 — Copy the agent templates into your project:**

```bash
npx degit alikwan/claude-code-agent-team/agents .claude/agents --force
rm .claude/agents/README.md      # docs, not an agent definition
rm -r .claude/agents/optional    # keep only if you want the optional test-engineer
npx degit alikwan/claude-code-agent-team/templates .claude/pipeline-templates --force
```

**2 — Generate your project constitution.** Open Claude Code at your repo root and paste the
meta-prompt from [`templates/generate-your-claude-md.md`](templates/generate-your-claude-md.md) —
it explores your repo, asks you at most 6 questions, and writes a complete `CLAUDE.md`.

**3 — Fill the placeholders and run your first task:**

```bash
# replace the {{PLACEHOLDER}} tokens per docs/placeholders.md, then verify —
# must return nothing (${{ ... }} in CI templates is GitHub Actions syntax, not a placeholder):
grep -rnE '\{\{[A-Z][A-Z0-9_]*\}\}' .claude/ CLAUDE.md

claude --agent team-lead   # the orchestrator IS your main session
                           # (or pick team-lead from the agent selector)
```

Give it a real task. It will read your constitution, present a plan, wait for your approval,
and drive the team.

## The team

| Agent | Stage | Job | Access | Tier |
| :--- | :---: | :--- | :--- | :--- |
| `team-lead` | 1, 6 | Plans, orchestrates, owns **all** git, opens the PR — and must delegate everything else | git&nbsp;only | strong |
| `ui-ux-designer` | 1.5 | Design specs before code (optional) — RTL/Arabic-first aware | specs&nbsp;only | strong |
| `backend-dev` / `frontend-dev` | 2 | Build in parallel against a shared API contract — never run git | write&nbsp;code | strong |
| `qa-engineer` | 3 | Reviews the diff, runs tests + lint, exercises the flow — judges can't hold pens | read-only | strong |
| `security-reviewer` | 3 | 10-category security checklist (conditional) | read-only | fast |
| `migration-reviewer` | 3 | Database migration safety (conditional) | read-only | fast |
| `integration-agent` | 4 | Finds and fixes "phantom features" — built but never wired; connects, never judges | writes&nbsp;code | strong |
| `documentation-agent` | 5 | Blocking docs audit — CHANGELOG always, no PR until COMPLETE | docs&nbsp;only | fast |

Plus an optional tenth, [`test-engineer`](agents/optional/test-engineer.md), for accumulated test
debt. Why each role exists: [playbook/02-roles.md](playbook/02-roles.md).

> [!TIP]
> **Don't need all nine?** Start with **three** — orchestrator + one builder + `qa-engineer`.
> That keeps the two properties that matter most (plan-before-code, independent review). Add
> `integration-agent` as wiring surface grows, the conditional reviewers when you have a
> database and an attack surface, and `documentation-agent` when you have users. The full
> growth path: [playbook/02-roles.md](playbook/02-roles.md#scaling-the-team-down-and-up).

## What's in the box

| Asset | Where | What it is |
| :--- | :--- | :--- |
| <img src="assets/icons/playbook.svg" width="26" height="26" alt=""> **The playbook** | [`playbook/`](playbook/) | The methodology in 9 chapters: pipeline, roles, protocols, bug patterns, phantom checks, memory, routines, field notes |
| <img src="assets/icons/agents.svg" width="26" height="26" alt=""> **9 agent templates** (+1 optional) | [`agents/`](agents/) | Claude Code sub-agent files, fully parameterized — copy, find-replace, run |
| <img src="assets/icons/prompts.svg" width="26" height="26" alt=""> **Standing review routines** | [`prompts/`](prompts/) | Daily code review, recurring-pattern sweep, 4-surface security sweep — schedule and forget |
| <img src="assets/icons/templates.svg" width="26" height="26" alt=""> **Templates** | [`templates/`](templates/) | CLAUDE.md constitution + generator meta-prompt, agent memory, API contract, PR bodies, permissions, CI |
| <img src="assets/icons/examples.svg" width="26" height="26" alt=""> **A complete worked example** | [`examples/laravel-react/`](examples/laravel-react/) | Every generic file made concrete for a Laravel 12 API + React SPA monorepo — including the authentic Arabic production review prompts |
| <img src="assets/icons/docs.svg" width="26" height="26" alt=""> **Guides** | [`docs/`](docs/) | Getting started, the placeholder registry, the case study, and the FAQ — with Arabic twins in [`docs/ar/`](docs/ar/) |

## Is it for you?

> [!TIP]
> **For you if:** you run Claude Code against a real, long-lived codebase — solo or in a small
> team — and you want AI-built changes to arrive planned, reviewed, integrated, documented, and
> committed with discipline instead of sprayed into your working tree.

<!-- -->

> [!CAUTION]
> **Not for you if:** you want a fully autonomous agent swarm (look at CrewAI / AutoGen —
> different shelf), you use a non-Claude-Code toolchain (the *method* transfers, the agent-file
> format won't), or your project is a weekend throwaway where a 6-stage pipeline costs more than
> it protects. See [when *not* to use the full pipeline](docs/faq.md#when-should-i-not-use-the-full-pipeline).

## How is this different from other agent repos?

- **Not a prompt collection.** Every file interlocks: agents cite the pipeline, the pipeline
  cites the verdict protocol, CI enforces the vocabulary. It's an integrated methodology, not
  snippets.
- **Not an autonomous framework.** This is human-in-the-loop by design — two approval gates,
  git discipline, and receipts at every stage. The goal is trustworthy changes to a codebase
  you care about, not maximum autonomy.
- **Earned, not invented.** Every rule traces to something that actually broke in production.
  The [bug-pattern library](playbook/04-bug-patterns.md) came from ~30 real review blockers;
  the [field notes](playbook/08-field-notes.md) document our failures, including the ones this
  pipeline's v1.1 fixes.

## The story

> *The kind of system that normally employs a team. There was no team. There was Claude Code.*

One developer, one large Arabic-first collections platform, and the discovery that a single AI
session writing code unsupervised produces exactly the bugs you'd expect from a developer with
no memory, no reviewer, and no fear. The pipeline condensed out of fixing that — release after
release, for 200+ releases. Read the honest version, including what still doesn't work:
[docs/case-study.md](docs/case-study.md).

هذه المنهجية موثّقة بالكامل بالعربية أيضًا — [ابدأ من هنا](README.ar.md).

## FAQ

<details>
<summary><b>Does this only work with Claude Code?</b></summary>

The **agent-file format** is Claude Code's, so the templates install as-is only there. The
**method** — single git owner, judge/fixer separation, verdict contracts, memory, the pattern
library — transfers to any environment that supports sub-agents or multiple coordinated sessions.

</details>

<details>
<summary><b>Does it work with stacks other than Laravel?</b></summary>

Yes — that's the design. The core files are framework-agnostic with a
[registered placeholder table](docs/placeholders.md); Laravel + React is just the worked example.
A Django, Rails, or Go adaptation is a find-replace plus stack-specific wording in two agents.

</details>

<details>
<summary><b>How much does a pipeline run cost?</b></summary>

More than a single session, less than the bug it prevents — roughly 3–5× the tokens of asking one
session to do it. The hotfix lane, model tiering, and conditional reviewers are the three levers
that control it.

</details>

<details>
<summary><b>Why can't the team-lead write files? It would be faster.</b></summary>

Until it isn't. An orchestrator that can "quickly fix" things stops delegating, accumulates
context from doing everyone's job, and degrades into the single overloaded session this whole
design escapes. The tool restriction is the discipline.

</details>

More answers — minimal subsets, targeted tests, why there is no deploy agent:
[docs/faq.md](docs/faq.md).

## Contributing

Contributions are welcome — especially `examples/<your-stack>/` adaptations and evidence-backed
bug patterns: [CONTRIBUTING.md](CONTRIBUTING.md). For security and data-sanitization reports,
see [SECURITY.md](SECURITY.md).

---

<div align="center">

[Getting started](docs/getting-started.md) &nbsp;·&nbsp;
[Playbook](playbook/) &nbsp;·&nbsp;
[Agents](agents/) &nbsp;·&nbsp;
[Prompts](prompts/) &nbsp;·&nbsp;
[Templates](templates/) &nbsp;·&nbsp;
[Examples](examples/) &nbsp;·&nbsp;
[Case study](docs/case-study.md)

[MIT](LICENSE) © 2026 [Ali Kwan](https://alikwan.com) &nbsp;·&nbsp; If this playbook saved you a bad merge, a ⭐ helps others find it.

[⬆ Back to top](#readme-top)

</div>
