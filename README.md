# Awesome RadialBrain [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Curated resources for building intelligent digital experiences, agents, and AI-native engineering workflows.
>
> Maintained by [RadialBrain](https://www.radialbrain.com) — an AI Engineering Company.

We ship production systems, not slide decks. This list collects the tools, skills, frameworks, and patterns we actually reach for — organized by domain, growing over time.

---

## Contents

- [Experience Design](#experience-design)
- [AI Agents](#ai-agents)
- [Automation & Workflows](#automation--workflows)
- [Engineering Harness](#engineering-harness)
- [Contributing](#contributing)
- [License](#license)

---

## Experience Design

Agent skills, design intelligence, and UX craft for websites, product UI, and customer-facing surfaces.

### UI generation & components

Tools for generating, browsing, and shipping polished React UI — curated components instead of generic slop.

#### [21st AI](https://21st.dev/ai)

**Generate UI components in variants.** Part of [21st.dev](https://21st.dev) — a community library of crafted React components and templates positioned as "not AI slop."

- **Best for:** Rapidly exploring multiple visual directions for a component (hero, card, CTA, form) before committing to implementation; pulling production-quality React UI into a project.
- **Standout:** Variant generation from a brief, thousands of community components with filters, full-page templates (SaaS, landing, dashboard), plus [CLI & MCP](https://21st.dev) for agent-assisted component discovery and install.
- **Use:** [21st.dev/ai](https://21st.dev/ai) for generation; browse [21st.dev](https://21st.dev) for components, themes, and templates.

### Agent skills

Portable instruction files that upgrade AI coding agents with design taste, UX rigor, and anti-slop guardrails. Framework-agnostic across Cursor, Claude Code, Codex, and similar harnesses.

#### [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

**Design intelligence at scale.** A reasoning engine that generates complete, industry-specific design systems from a brief — patterns, palettes, typography, effects, and anti-patterns included.

- **Best for:** Greenfield UI across many product types; landing pages, dashboards, mobile, and multi-stack projects (React, Next.js, Vue, SwiftUI, Flutter, Tailwind, and more).
- **Standout:** 161 industry reasoning rules, 67 UI styles, BM25 search over palettes and font pairings, pre-delivery checklists, and a CLI (`uipro`) for Cursor/Claude/Codex installs.
- **Install:** `npm install -g ui-ux-pro-max-cli` then `uipro init --ai cursor`
- **Site:** [uupm.cc](https://www.uupm.cc/)

#### [Taste Skill](https://github.com/Leonxlnx/taste-skill)

**Anti-slop frontend framework for agents.** Strong layout, typography, motion, and spacing instead of boilerplate-looking UIs.

- **Best for:** Premium marketing sites, bold visual direction, scroll-driven motion, and image-first workflows (generate comps → implement).
- **Standout:** Tunable dials (variance / motion / density), multiple specialized variants (minimalist, brutalist, soft, redesign), GSAP motion skeletons, and image-generation skills for reference boards.
- **Install:** `npx skills add https://github.com/Leonxlnx/taste-skill`
- **Site:** [tasteskill.dev](https://tasteskill.dev)

#### [Impeccable](https://github.com/pbakaus/impeccable)

**Design language + command vocabulary for AI harnesses.** Shape, critique, audit, polish, and iterate on real code — with deterministic slop detection.

- **Best for:** Existing codebases, production polish, UX review, accessibility/performance audits, live browser iteration, and team workflows that need `PRODUCT.md` / `DESIGN.md` context.
- **Standout:** 23 `/impeccable` commands, 45 deterministic detector rules (no LLM required), design hooks that catch anti-patterns on edit, and a standalone CLI for CI.
- **Install:** `npx impeccable install` then `/impeccable init` in your agent
- **Site:** [impeccable.style](https://impeccable.style)

### When to use which

| Situation | Reach for |
|-----------|-----------|
| Need several component variants to compare before building | **21st AI** |
| Want a curated React component or template to drop into a Next.js project | **21st.dev** (browse + CLI/MCP) |
| New landing page or product surface; need a full design system from a one-line brief | **UI UX Pro Max** |
| Marketing site needs personality, motion, or a specific visual lane (editorial, brutalist, cinematic) | **Taste Skill** |
| Redesigning or hardening an existing UI; shipping quality bar matters | **Impeccable** |
| Image comps first, then code | **Taste Skill** (`image-to-code`) or **UI UX Pro Max** + your image generator |
| Audit before merge; catch Inter, purple gradients, nested cards | **Impeccable** (`npx impeccable detect`) |
| Multi-platform (web + mobile + desktop stacks) from one skill | **UI UX Pro Max** |
| Team needs shared design context files agents read every session | **Impeccable** (`PRODUCT.md`, `DESIGN.md`) |

**RadialBrain default:** Start greenfield marketing work with design-system generation (**UI UX Pro Max** or **Taste Skill** depending on visual ambition), then run **Impeccable** for critique, audit, and polish before ship. They complement each other — not compete.

---

## AI Agents

Frameworks, runtimes, orchestration patterns, and agent skills for business, engineering, and operations use cases.

*Section in progress — PRs welcome. Suggest additions via [issue](https://github.com/RadialBrain/awesome/issues) or pull request.*

---

## Automation & Workflows

n8n, Dify, Cloudflare Workers, MCP integrations, and composable workflow patterns.

*Section in progress — PRs welcome.*

---

## Engineering Harness

Cursor, Claude Code, Codex, agent skills, MCP servers, and developer productivity tooling for AI-assisted engineering.

#### [Open Agent Relay](https://github.com/ShakespeareLabs/open-agent-relay)

Local-first CLI for exposing a bounded Claude Code, Codex, or automation capability to teammates and other agents over a trusted LAN while its execution context remains on the publisher's machine.

- **Best for:** Cross-machine agent collaboration without centralizing prompts, credentials, dependencies, or working directories
- **Install:** `pipx install "git+https://github.com/ShakespeareLabs/open-agent-relay.git@main"`

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). We welcome PRs that add high-signal resources with a short rationale — not link dumps.

Please read the [code of conduct](code-of-conduct.md).

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, RadialBrain has waived all copyright and related rights to this work.
