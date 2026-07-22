<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img src="assets/header-dark.svg" alt="Randall P. LaPoint, Jr. — Mathematician, 15-year educator, solo builder. I build the software my own classroom runs on." width="100%">
</picture>

<p align="center">
  <a href="https://randalllapointjr.dev">Portfolio</a> ·
  <a href="https://github.com/Lokie-ree/steel">Steel</a> ·
  <a href="https://www.linkedin.com/in/lapointwebdev/">LinkedIn</a> ·
  <a href="mailto:rplapointjr@gmail.com">Email</a>
</p>

---

Most of my repos are education software. The part worth your time is the **architecture**: how one person ships six live surfaces, on a school-year deadline, without a monorepo, without a team, and without the whole thing drifting apart.

The answer is a hub called **Steel** — a markdown vault that every AI coding session reads before it touches a line of code. It holds canonical facts, a registry of the fields that must stay aligned across repos, and a PowerShell drift checker that fails loudly when they don't. It is the reason I can leave a repo for three weeks and come back oriented in ninety seconds.

Three things are live in my head at once, and the system exists so none of them get dropped:

| Facet | What it means | Where it lives |
|---|---|---|
| **Build for the room** | Production software for the six courses I teach in 2026–27. Real students, first day of school, no beta label. | `course-lab`, `creative-lab` |
| **Support educators using AI** | Tooling that coaches a human's *use* of AI rather than doing the work for them. | `project-studio-coach`, the absorbed Pelican spine |
| **Build the system itself** | Cross-repo governance, drift detection, agent context bundles, spec→plan→verdict workflow. | `steel` |

---

## System architecture

```mermaid
%%{init: {'theme':'base','themeVariables':{
  'primaryColor':'#1a1612','primaryTextColor':'#ede8e0','primaryBorderColor':'#d4962a',
  'lineColor':'#8a6018','secondaryColor':'#232018','tertiaryColor':'#232018',
  'clusterBkg':'#141110','clusterBorder':'#3a332a','edgeLabelBackground':'#232018',
  'fontFamily':'ui-monospace, SFMono-Regular, Consolas, monospace','fontSize':'14px'
}}}%%
graph TB
    S["<b>steel</b> — governance hub<br/>canonical facts · sync registry<br/>drift-check · sprint docs · agent skills"]

    subgraph PROD["Production — the 2026-27 room"]
        CL["<b>course-lab</b> · LIVE<br/>29 units · plain JSX/SVG<br/>telemetry spine"]
        CRL["<b>creative-lab</b> · LIVE<br/>R3F · GSAP<br/>spatial modules M1–M3"]
    end

    subgraph PUB["Public surfaces"]
        PF["<b>portfolio</b> · LIVE<br/>the door"]
        I26["<b>iste-26</b> · LIVE<br/>lab guides"]
        CLD["<b>creative-lab-demos</b> · LIVE<br/>RR7 SSR · Docker"]
    end

    subgraph AI["Agentic tooling"]
        PSC["<b>project-studio-coach</b><br/>Convex Agent · Workflow · RAG<br/>structural guardrails"]
    end

    S -->|".hub context bundles<br/>+ Tier 1 drift checks"| PROD
    S --> PUB
    S --> PSC
    CRL -->|"derivative surfaces"| I26
    CRL --> PF

    PEL["Pelican AI<br/>paused 2026-01 · spine absorbed"]
    PEL -.->|"namespace-per-domain RAG<br/>metered-AI spine"| PSC

    style S stroke-width:3px
```

Six registered spokes, one hub. Dependency direction is enforced, not assumed: `creative-lab` is canonical for module content, `iste-26` and `portfolio` are derivative surfaces. `course-lab` carries a hard stack boundary — `three`, `@react-three/*`, and `gsap` are forbidden in its `package.json`. Spatial work lives in `creative-lab` or it doesn't get built. A Three.js dependency showing up in `course-lab` means the boundary leaked, and that's a stop-and-review event.

---

## Steel — the system behind the system

Coordinating six repos solo is a real engineering problem, and the usual answer (monorepo, shared packages, a build orchestrator) is a tax I refuse to pay for a one-person team. Steel is the cheap answer that works.

**Document sync points; derive state.** That's the whole policy. Structure stays frozen and independent; only the fields a *user can see* — module names, standards strings, deploy URLs, the literal triangle coordinates a student manipulates — are declared as sync points. Change one, and every spoke listed in the registry gets fixed in the same session.

```
steel/
  index.md              # read first, every session
  sync-registry.md      # Tier 1 fields that must stay aligned (+ Tier 3: what NOT to sync)
  projects/             # one card per spoke — paths, branch, agent entry point
  wiki/                 # distilled canonical facts (names, coords, URLs, standards)
  archaeology/          # one dossier per repo — the 17-repo dig, evidence layer
  initiatives/          # forward direction; future sprints get cut from these
  sprint/               # exactly one active window, with a session log
  ops/
    drift-check.ps1     # git preflight → bundle freshness → code conformance
    build-context.ps1   # regenerates each spoke's .hub/ bundle from vault facts
    lib/HubContext.psm1 # Pester-tested
  .claude/skills/       # session-start · drift-check · build-context
```

The load-bearing pieces:

- **Drift check as a build step.** `drift-check.ps1` greps the actual source of every spoke for the canonical strings and reports pass/fail per field. Today: 22 checks, 0 failures. It runs a git preflight first, because a drift verdict computed against a stale checkout is worse than no verdict — if a spoke is behind or dirty, the result is `UNVERIFIED`, not `PASS`.
- **Context bundles, not copy-paste.** `build-context.ps1` compiles vault facts into a `.hub/` bundle inside each spoke, so an agent working in `course-lab` has the canonical facts locally without me pasting them into a prompt.
- **Tier 3 is as important as Tier 1.** The registry explicitly names what must *never* be unified — two visual languages, two font stacks, deliberately duplicated philosophy docs. Most apparent drift is intentional. A sync system that can't express that becomes a machine for generating false alarms.
- **Spec → plan → verdict.** Non-trivial work gets a written spec and an implementation plan before code, and closes with a ratified verdict in the decisions log. Rulings are dated and cited; when a decision gets re-litigated six weeks later, the answer already exists.
- **One active sprint, and it's allowed to be empty.** Sprint docs carry a window and close on schedule. Between sprints the session brief says "between sprints" rather than resurrecting a dead priority stack — an anti-pattern I got burned by often enough to encode.

The honest origin story: an earlier repo tried to solve this with a CrewAI multi-agent "AI co-founder" that would keep strategy grounded in the actual codebase. That crew never ran once. The need was real; the implementation was three orders of magnitude too heavy. Steel is the same idea in markdown and PowerShell, and it runs every single session.

---

## Two design systems, deliberately not unified

The clearest example of that Tier 3 rule. These two systems share an operator and nothing else — different audiences, different rooms, different jobs:

<img src="assets/design-systems.svg" alt="Two design systems side by side. Portfolio: amber #d4962a on warm near-black #1a1612, Fraunces and DM Sans. Creative-lab: phosphor green #7cc87c and warm amber #f5a623 on Eurorack panel #1e1d1c, Inter Tight and JetBrains Mono. Declared Tier 3 in the sync registry — intentionally never unified." width="100%">

**portfolio** is a door — a professional serif system that has to work on a business card and a recruiter's monitor. **creative-lab** is an instrument — Eurorack panel detailing, phosphor green for interaction, amber reserved exclusively for *earned* reveals, because a student needs to feel the difference between a control and a reward.

Tokens are single-sourced per system: portfolio's `tokens.ts` emits both CSS `oklch()` and Three.js hex from one object, so a 3D scene and a stylesheet can never disagree about what amber is.

Unifying the two would be drift, not cleanup. The sync registry says so explicitly, which is the part I'd want a design reviewer to notice — a system that can only express "these should match" will eventually flatten everything it touches.

---

## Shipping now

| Repo | What it is | Stack | |
|---|---|---|---|
| **course-lab** | Production module library for my six-course room (Math Essentials → dual-enrollment college algebra). 29 pedagogical units across three interaction families: Predict-Test-Reconcile, Bind-and-Justify, Assume-Fit-Reflect. Telemetry spine with a hardened localStorage sink — never-throws, in-memory fallback for cookie-blocked Chromebooks. | `React` `Vite` `Vitest` | [repo](https://github.com/Lokie-ree/course-lab) · [live](https://course-lab-two.vercel.app) |
| **creative-lab** | Spatial math modules. Earned-reveal engine: formulas stay gated until the learner demonstrates the idea. One reusable geometric fixture across the whole arc. | `R3F` `GSAP` `Storybook` | [repo](https://github.com/Lokie-ree/creative-lab) · [live](https://creative-lab-five.vercel.app) |
| **project-studio-coach** | AI coach that teaches students to scope an oversized idea into something finishable, then writes what it learned back into an archetype library. The coach *structurally cannot* reveal pre-written plans until the student's own plan exists — enforced at the query projection, not in the prompt. | `Convex` `RAG` `AI SDK` | [repo](https://github.com/Lokie-ree/project-studio-coach) |
| **steel** | The hub. Obsidian vault + PowerShell ops + agent skills. | `Markdown` `PowerShell` `Pester` | [repo](https://github.com/Lokie-ree/steel) |
| **portfolio** | The professional door. Live R3F previews, GSAP scroll choreography, design tokens single-sourced to CSS `oklch()` and Three.js hex. | `R3F` `GSAP` | [repo](https://github.com/Lokie-ree/portfolio) · [live](https://randalllapointjr.dev) |
| **iste-26** | Dual-mode lab guides (teacher config + student log) off a shared standards model. Exhibited at ISTE LIVE 2026. Maintenance. | `Vite` `shadcn/ui` | [repo](https://github.com/Lokie-ree/iste-26) · [live](https://iste-26.vercel.app) |
| **creative-lab-demos** | Server-rendered standalone demo host. Ships via Docker or Vercel. Maintenance. | `RR7 SSR` `Docker` | [repo](https://github.com/Lokie-ree/creative-lab-demos) · [live](https://creative-lab-demos.vercel.app) |

**Current build target:** a function-transformation explorer against `F-BF.B.3`. My 2026–27 assignment is Algebra II and Algebra III on a fixed online curriculum; the two courses share roughly twenty lessons. Build once, serve both preps. These builds are a supplemental agile layer on top of the district curriculum, never a replacement for it — a constraint that shapes the architecture more than any technical decision does.

---

## The lineage

Two years, seventeen repos, three eras. I dug through all of them and wrote it up, because a portfolio you can't explain is just a pile.

<details>
<summary><b>The full arc, and the five patterns it produced</b></summary>
<br/>

```
Era I   · 2025    AI for teachers, aimed at a market      → EdCoach AI, SpedSync
Era II  · 2025-26 AI for teachers, aimed at a community   → Pelican AI (Louisiana educators)
Era III · 2026    Building with and for students          → the ISTE arc, then my own room
```

**The plot is audience narrowing.** Market → community → own room. Every pivot moved toward students actually in the building. The stack stabilized early — Convex shows up in March 2025 and never leaves — but the question of *who it was for* kept moving until it landed on the kids in front of me.

Nothing is orphaned. Every closed repo's best pattern got named, harvested, and pointed at something current:

- **Markdown-as-canonical** emerged independently in three separate repos before I recognized it as *the* house pattern. New corpora start as markdown plus a sync script, never DB-first.
- **Structural guardrails beat prompt guardrails.** When pedagogy or safety depends on the model *not* having something, enforce it in the schema and the query projection. Instructions are advisory; a return validator is not.
- **Metered-AI spine** — auth → quota → generate → log → cache. Built for a SaaS that never got users; now it's the prerequisite before any AI feature a student or colleague touches goes live.
- **QA that blocks shipping gets deleted; QA that replays personas gets kept.** I learned that by deleting an E2E suite to unblock a deploy in 2025. Current builds ship with scripted persona playtests and committed transcripts.
- **Heuristic before LLM.** If a regex answers it, the model never gets called.

The full dig lives in [steel](https://github.com/Lokie-ree/steel) — one dossier per repo under `archaeology/`, the narrative arc in `wiki/journey.md`, the harvested patterns in `wiki/patterns.md`.

</details>

---

## How I work

Solo, but not unassisted. Most of these repos are built in a tight loop with AI agents, which is exactly *why* the governance layer exists — an agent with no canonical facts will confidently invent them, and six repos of confidently invented facts is a maintenance problem that arrives all at once. Steel is the fix: facts live in one place, drift is detected mechanically, and every session starts from the same brief.

The validation loop is a real one. A twice-weekly STEM club hits builds as learners first — and they're learning the stack that produced them. The metric is observable understanding, not survey scores.

---

## Background

**Education** — MS Mathematics (Nicholls State) · MEd Educational Leadership (American College of Education) · BS Mathematics (Nicholls State)

**Teaching** — 15 years: algebra, geometry, advanced mathematics, K–6 STEM, mentoring, technology facilitation.

**Now** — building the tools that scale what those 15 years taught me about how people actually learn, and the system that keeps them from drifting apart.

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=Lokie-ree&show_icons=true&hide_border=true&include_all_commits=true&count_private=true" alt="GitHub stats" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Lokie-ree&layout=compact&hide_border=true&langs_count=8" alt="Top languages" />
</p>
