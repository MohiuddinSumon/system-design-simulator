# Quorum: Repository Analysis

Source: https://github.com/elianiva/quorum (shallow clone of `main`, HEAD commit dated 2026-12-03, analysed 2026-12-04).
GitHub API at analysis time: 82 stars, 12 forks, 3 open issues, repo created 2026-10-17, last push 2026-12-03.

Purpose: decide whether to build our own "scale only when you have to" game, fork Quorum, or contribute to it.

## 1. What it is

An incremental systems-design game for software engineers. The player starts with one VM in a garage and grows a company to billions of users and an IPO by fixing one bottleneck at a time. It runs in the browser (the Board needs WebGL), has no accounts, and stores each Company in the browser (IndexedDB, exportable as text). Free, no ads, one main developer plus contributors, Ko-fi donations.

## 2. Scale of the project

- ~2,300 files, about 20k lines of TypeScript/Rust/qm code counted by a rough scan (excluding prose).
- 34 Architecture Decision Records in `docs/adr/`.
- Wiki in English, Spanish and Japanese (patterns, components, guides); game UI in en, es, fr, ja, zh-CN.
- 38 Components (`packages/simulation/content/components/*.qm`), 60 Sandboxes, 32 guides (including "design a URL shortener", "design a chat system", "cut the cloud bill", "stop a retry storm"), 17 design-doc chapters plus a "Reality check" page.
- Only one commit is visible in the shallow clone, so history size is unknown.

## 3. Architecture

| Area | Choice |
|---|---|
| Repo | pnpm + Turborepo monorepo: `apps/web`, `apps/wiki`, `apps/backend`; `packages/simulation`, `qmc`, `rpc`, `ui`, `agent`, `styled-system` |
| Hosting | Cloudflare Workers + D1, deployed with Alchemy (infra as code) |
| UI | Effect UI, PandaCSS, PixiJS (WebGL board) |
| Simulation | Pure TypeScript package; the heavy "solve" runs in a Rust solver compiled to WebAssembly (ADR 0025). The browser plays it and the API Worker can replay it. |
| Content | Catalog written in a custom Lisp-like DSL (`.qm` files) compiled by `qmc` to TypeScript and Rust (ADR 0030/0031) |
| Determinism | Simulation uses only exact IEEE-754 operations, no `sin/exp/pow`, so replays match across browsers |
| Testing | vitest, Bombadil fuzzing of the game and wiki, a `verify` script, accessibility checklist |
| Extras | Agent access via a remote MCP server (ADR 0020), anonymous multiplayer rooms (ADR 0019), Sentry |

## 4. Game design (the part that matters for us)

- **Core loop:** the simulation is a flow network. At any moment one node limits revenue and the board marks it with the reason (CPU, credits, RAM, workers, connections). Each fix moves the bottleneck.
- **Stacks, not tiers:** each App Server picks a runtime (mod_php, PHP-FPM, Puma, Node, Gunicorn, Go, Tomcat/JVM, Kestrel, BEAM, Tokio) with real behaviours (GIL, event-loop stalls, JVM warmup, GC pauses).
- **Eight Eras:** Garage (leave at 1,000 users), Pre-seed (5k), Seed (25k), Series A (150k), Series B (1M), Series C (10M), Pre-IPO (50M + IPO), Public (endless). Each Era adds request kinds and a new failure mode.
- **Economy:** Cash (from served requests, weighted by Apdex), Insight (research currency), Dev Hours (engineers), Equity (funding rounds), Legacy (prestige). Cloud prices use real instance-family CPU:RAM ratios, but amounts are game values.
- **Team and time:** engineers, Dev Hours, tech debt, Conway's/Brooks's law, upkeep, deploy windows. This is the "time and team" gap we flagged in our market analysis, and Quorum already models it.
- **Incidents:** a director attacks the weakest part (zone outage, cache stampede, retry storm, CVE). Each ends in a postmortem; handling one by hand lets you write a runbook.
- **Prestige and replay:** Exits (acqui-hire, acquisition, IPO, step down) pay Legacy, which buys Perks. **Ventures** (B2B SaaS, Fintech, Streaming, AI startup) change traffic profile and constraints (data residency, scarce GPUs, procurement, no naive retries). **Mutators** make a run harder for more Legacy. ADR 0018: Ventures, Mutators and Challenges are open from the start, not gated.
- **Outside the company:** guided Sandboxes (one mechanic each) plus a free all-unlocked Sandbox; Challenges scored on cost, tail latency and complexity, saved in the browser only.
- **Credibility:** the "Reality check" page lists every rule with the real-world claim, the simplification and a source. A rule without a row is treated as a bug.

## 5. Strengths

1. Depth and rigour: queueing theory (Little's law, M/M/1, tail amplification), metastable failures, per-runtime behaviour, with cited sources.
2. Credibility mechanism (Reality check + wiki) answers the number-trust complaint that hit other simulators.
3. Wiki doubles as free SEO/reference content and as an interview study resource.
4. Engineering quality: deterministic sim, fuzzing, ADRs, i18n, accessibility.
5. Business layer already exists: Ventures, funding, burn, runway, SLA credits, hiring.
6. Free, open, no signup.

## 6. Weaknesses and gaps

1. **Win condition is hyper-scale.** The ladder ends at 6 billion users and an IPO. Growth is rewarded and over-engineering is not penalised in the score. Staying small is not a goal.
2. **Generic company.** Ventures change constraints, but there is no "Dhaka food delivery app" or "school SaaS" with real demand shape and revenue per user.
3. **Game money.** Costs are game values, not Hetzner, Supabase, Vercel or BDT prices. The `cut-the-cloud-bill` guide teaches reading a game bill.
4. **The first Era is already "scale".** The Garage leaves at 1,000 users. There is no 10 / 100 users stage, no managed BaaS, serverless or single-VPS option as the right answer.
5. **Growth always climbs.** Users grow while Apdex holds; there is no plateau, no churn-to-zero story, no probabilistic "most products never get big" outcome.
6. **No interview bridge.** Guides exist ("design a URL shortener"), but the game does not grade an interview answer against a right-sized real-world answer.
7. **Complexity and audience.** Primary audience is working backend engineers. 38 components, 8 Eras and an idle/prestige layer is a high barrier for juniors or non-engineers.
8. **Platform:** desktop-first, WebGL board, no mobile app. Single-player (rooms are anonymous multiplayer, challenge scores are local only; server verification and leaderboards wait for accounts).
9. **Early traction is small:** 82 stars in about 7 weeks, far below Server Survival (~6.5k stars) or Breakscale (~2.6k).
10. **Maintainer bus factor:** one main developer. CONTRIBUTING says the game "does not have a fixed direction yet" and asks for an issue before any PR, so large changes may be rejected.

## 7. Licence and reuse (important)

- **GPL-3.0-or-later** (`LICENSE`, `package.json`). Any fork or derived work that is distributed, including a hosted game under most readings, must also be GPL and publish source. You cannot make a closed or dual-licensed commercial product from its code.
- A fork is fine if the product stays open. Ideas, mechanics and general design are not covered by the licence, but copied code, content, wiki text and art are. Copying the wiki prose or art into a proprietary product would be a violation.
- Check the content/art licence separately before reusing text, images or the `.qm` catalog. ADR 0018 is about unlock design, not licence.
- Not legal advice; confirm with the maintainer or a lawyer before shipping anything derived.

## 8. How it compares with our concept

| Our idea | Quorum today |
|---|---|
| Pick a real business first | Generic Company plus 4 Ventures |
| Start at 10 users | Starts at one VM, Era target 1,000 users |
| Reward cheapest design that works | Rewards growth; cost is one factor, over-engineering not penalised |
| Real provider prices (Hetzner, Supabase, Vercel, BDT) | Game values with real instance ratios |
| Growth that plateaus | Unbounded growth to billions |
| Interview answer vs real answer | Separate interview guides, no side-by-side grading |
| Time, team, migration cost | Yes: engineers, Dev Hours, tech debt, migrations |
| Incidents and resilience | Yes, strong |
| Web first, later Android | Web only, desktop-first |

Overlap is large on engine, incidents, team and economy. The real differences are the objective (right-size, not max-scale), the starting scale (10 users), real business scenarios, real prices, and the interview bridge.

## 9. Options

1. **Play it, don't build.** If the goal is interview prep, Quorum already gives more than any other free tool. Zero cost.
2. **Contribute a "Right-size" mode upstream.** A new Venture or Mutator that scores cost per user and penalises over-engineering, plus a sub-1,000-user starting Era. Fits the open-source model and gets an audience fast. Risk: the maintainer may decline, since the game has no fixed direction and the design is built around scale.
3. **Fork under GPL.** Reuse the simulation engine, add business scenarios, real price tables, plateauing growth and interview mode. Fastest route to a working product, but the result must stay GPL and you inherit a large, DSL-based codebase (Effect, Rust solver, `qmc`) with a steep learning curve.
4. **Build from scratch.** Keep it small (an analytic growth model first, as our earlier analysis recommended) and own the licence. Highest effort; the differentiators are the business, price and plateau models, not the simulator.

**Recommendation:** open an issue on Quorum proposing the Right-size mode first (cheap, tests the maintainer's appetite). If it is rejected or too limiting, decide between a GPL fork and a lean from-scratch build, based on whether you need a closed or commercial licence.

## 10. Method and limits

Read: README, CONTEXT, CONTRIBUTING, LICENSE, package.json, pnpm workspace, ADR list and ADR 0018, design chapters 1, 8, 9, 17, Reality check (first part), the "cut the cloud bill" guide, the repo tree and file counts. Not read: the simulation source in detail, the Rust solver, the backend, most wiki pages, and git history (shallow clone). Line counts and component counts come from file listings and are approximate. The game was not run, so claims about feel, balance and performance are untested.
