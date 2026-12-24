# Changelog

All notable changes to this repository are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> [!NOTE]
> This file is itself an example of the changelog convention the playbook teaches
> (see [templates/CLAUDE.md.template](templates/CLAUDE.md.template), Versioning section):
> one heading per release, reverse-chronological, and every change ships with a
> changelog entry — no exceptions.

---

## [0.3.0] — 2026-12-24

### Changed

- **README redesigned (EN + AR) as a GitHub-native landing page.** One masthead
  replaces the stacked logo, title, tagline, badges, and banner. The page now
  runs: how it works (pipeline diagram + the three load-bearing ideas as
  side-by-side cards) → a six-card features grid → quick start → the team
  table (now with stage, access, and model tier) → what's in the box (now
  including `docs/`) → fit, comparison, story → a collapsible FAQ. The
  separate repository-map code block and the collapsed table of contents are
  folded into those sections; quick-start commands are unchanged.
- **All README art follows the reader's GitHub theme.** The hero and the
  pipeline diagram ship as light/dark pairs served through `<picture>`, drawn
  on GitHub's own neutrals with the existing brand palette. They are sized for
  the README column (960-unit canvas, so text renders near 1:1 instead of
  shrinking to ~10px) and set an explicit system font stack — the previous
  banner carried no `font-family`, so GitHub rendered it in a serif fallback.
- **New hero**: the logo's orchestrator-and-builders tree, expanded into the
  real team — you (two approval gates) → `team-lead` → build / review /
  wire-and-document agents, with optional and conditional roles dashed — over
  a five-figure stat band. A brief signal animation runs three times and
  stops; it is disabled under `prefers-reduced-motion`, and the static frame
  is complete without it.
- **Pipeline diagram redrawn** as a 3 × 2 grid: each stage card names its
  agent and the exact verdict string it must emit, with both human gates,
  the commit checkpoints A–D, their commit types and conditions, and the
  hotfix lane.
- Section icons (`assets/icons/`) use translucent tiles so they sit correctly
  on dark themes; this also applies wherever the section READMEs show them.
- README badge row trimmed to five, led by a live `verify` workflow badge. The
  static production / agents / pipeline badges moved into the hero stat band
  (their files remain in `assets/badges/`).

### Added

- `assets/features/` — six theme-adaptive feature icons; `assets/icons/docs.svg`.

### Removed

- `assets/hero-banner.svg` and `assets/pipeline-diagram.svg`, superseded by
  `assets/hero-{light,dark}.svg` and `assets/pipeline-{light,dark}.svg`.

### Fixed

- Callouts in the Arabic README render as GitHub alerts again. GitHub only
  converts `> [!NOTE]`-style blocks at the top level of a document; inside the
  `<div dir="rtl">` wrapper they had been showing as plain quotes with the
  literal marker text since 0.2.0. The wrapper now closes around each alert.

## [0.2.0] — 2026-07-15

### Changed

- **Full documentation redesign.** Restructured README (EN + AR) with a centered
  identity header, quick-nav links, GitHub alert callouts, and a consistent
  footer; every section README (`playbook/`, `agents/`, `prompts/`,
  `templates/`, `examples/`) now opens with its section icon and a breadcrumb
  back to the root, and closes with cross-section navigation.
- **New original visual identity**, hand-drawn as vector art in a single
  palette (blue `#2563EB`, orange accent `#F97316`, slate neutrals): logo mark
  (orchestrator-and-builders tree), typographic hero banner with an inline
  6-stage pipeline strip, a redrawn pipeline diagram (stages, both human gates,
  commit checkpoints A–D, hotfix-lane legend — bilingual labels), five section
  icons, and a bilingual social-preview card. Replaces the AI-generated art
  from 0.1.0.
- `agents/README.md` gained a full team table (role, write access, model tier).
- Docs pages (`docs/`, `playbook/` chapters) carry breadcrumb headers and
  prev/next navigation footers.
- README (EN + AR) opens with a positioning line: you don't need to be a
  specialist to build real software — you need to direct a team that is. The
  stat line reads "1 person" rather than "1 developer".

### Fixed

- Arabic typography in the visual assets: a corrupted combining mark
  (U+0673 in place of the shadda) was garbling four words across the hero
  banner, pipeline diagram, and social-preview card. Corrected.

## [0.1.1] — 2026-07-14

### Changed

- The source production project is now fully unnamed throughout the repository
  (case study, its Arabic twin, and the example's provenance note), and its git
  history was rewritten to match — the experience transfers; the project's
  identity does not.
- Increased the worked example's fictional distance from its origin: domain
  strings that were byte-identical to the source project (doc filenames, a
  module path, service names, a setting key, table names) were renamed to
  fiction-preserving equivalents.

### Fixed

- SVG assets carry explicit intrinsic `width`/`height` again — without them,
  GitHub READMEs collapse the images (icons rendered at 15px).
- Component icons moved inline into the asset table's text cells — a dedicated
  icon column gets crushed when GitHub shrinks an overflowing table.

## [0.1.0] — 2026-07-13

### Added

- Initial public release: the complete multi-agent development methodology
  extracted from a production system (200+ releases shipped through it).
- `playbook/` — 9 methodology chapters: operating model, the 6-stage pipeline
  (v1.1), agent roles, communication protocol, the recurring-bug pattern
  library, phantom-feature checks, the agent memory system, standing review
  routines, and field notes from production.
- `agents/` — 9 generic Claude Code sub-agent templates (+1 optional
  test-engineer), fully placeholder-parameterized.
- `prompts/` — 3 standing review routines (daily code review,
  recurring-patterns sweep, security sweep) + sub-agent spawn templates.
- `templates/` — CLAUDE.md constitution template, a meta-prompt that generates
  a project-specific CLAUDE.md, agent memory scaffold, API contract format,
  PR body templates, known-failures ledger, pipeline state file, permissions
  settings template, and CI workflow templates.
- `examples/laravel-react/` — a complete worked adaptation for a
  Laravel 12 API + React SPA stack, including the three authentic Arabic
  production review prompts (sanitized).
- Bilingual documentation: full Arabic twins of the README, getting-started
  guide, methodology overview, and case study.
- Repository self-CI: sensitive-token sweep, placeholder-registry consistency,
  markdown lint, EN/AR parity, agent frontmatter lint, link checker, and
  release consistency checks.
- Visual identity (AI-generated vector art, Recraft V4.1 via Higgsfield, with
  provenance signatures retained): logo mark, hero banner, five component
  icons, and a bilingual social-preview card composited locally.
