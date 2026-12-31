+++
title = "Using agy in my coding-agent workflow"
description = "Why I use Google Antigravity's CLI by default—perceived speed, Orchestrator and /swarm—and how I pair it with herdr worktrees and Codex fallback."
date = 2026-12-31
draft = false
authors = ["Sébastien Elet"]

[taxonomies]
tags = ["Engineering", "Coding agents"]
+++

I started using [`agy`](https://antigravity.google/product/antigravity-cli), Google Antigravity's terminal client, on 8 December 2026 alongside Codex. Each agent runs in its own [herdr](https://herdr.dev/) worktree, one per GitHub issue. `agy` is now my default coding agent for personal projects, while Codex takes over when `agy`'s Gemini quota runs low.

Three things keep me on `agy`: how fast it feels on large tasks, [Orchestrator](https://antigravity.google/docs/models#orchestrator) and [`/swarm`](https://antigravity.google/docs/swarm).

## Speed, Orchestrator and `/swarm`

I like `agy`'s speed: on large tasks, my impression is that it can be faster than Codex. That is an impression, not a measurement—I have not timed comparable runs—but it is part of why `agy` became my default.

I also like **Orchestrator**, which pairs two models inside a single turn ([models documentation](https://antigravity.google/docs/models#orchestrator)). A planner model (such as Gemini Neon) explores the codebase in read-only mode, writes a plan and steps back in if verification fails twice or an interface behaves unexpectedly. A faster executor model (such as Gemini Helium) runs searches, edits, builds and tests. In the CLI, `/model` lets you pick the planner, the executor and their effort levels. That split fits tasks that need careful planning without paying a large model's latency and token cost on every edit and test run.

The other feature I like is **`/swarm`** ([Swarm documentation](https://antigravity.google/docs/swarm)). It turns the current session into a coordinator that splits a task across named workers running in parallel on a shared message board. Each worker starts with a clean context and an explicit slice of files—plus its own working copy when workers edit or build at the same time—while a `@verifier` reads diffs and runs tests before reporting back. You stay in the coordinator thread and watch the board live with `/swarm board`. Idle workers sleep without burning tokens until another member mentions them.

The trade-off with `/swarm` is quota. The feature is in preview, and every active worker runs its own agent loop, so a swarm uses quota much faster than a single conversation. Assigning a lighter model such as Gemini Helium to routine workers while keeping a heavier model for the coordinator or `@verifier` helps limit the burn, and a worker that hits a quota limit stays paused rather than restarting on its own when quota refreshes.

## Worktrees, supervision and quota fallback

I install `agy` through the `antigravity-cli` Homebrew cask ([`Brewfile.optional`](https://github.com/SebastienElet/dotfiles/blob/main/Brewfile.optional)) and use only the terminal interface. To share rules and skills between `agy` and Codex, my [`dotfiles`](https://github.com/SebastienElet/dotfiles) deploy one `AGENTS.md` ([ADR-024](https://github.com/SebastienElet/dotfiles/blob/main/docs/adr/024-instructions-ia-versionnees.md)) and project user skills into `~/.gemini/config/skills/` ([PR #904](https://github.com/SebastienElet/dotfiles/pull/904), [ADR-040](https://github.com/SebastienElet/dotfiles/blob/main/docs/adr/040-skills-user-dans-harness.md)).

Since 23 December 2026, my local [`agent-supervisor`](https://github.com/SebastienElet/agent-supervisor) launches `agy` with `gemini-4-neon-high` in a `herdr` worktree to start tickets and fix failing CI. Regardless of which agent opens or updates a pull request, I review the diff and keep the merge for myself.

Quota is what makes a two-agent setup necessary. Antigravity's rolling and weekly baseline limits scale with the work done per prompt ([plans documentation](https://antigravity.google/docs/plans)). Under sustained use, my weekly Gemini quota drains quickly and the shorter rolling window sometimes fills up. `agent-supervisor` reads provider usage through [`codexbar`](https://codexbar.app/) and switches to Codex once `agy`'s Gemini quota reaches 90% or more. Because pinning one profile stalled launches whenever its quota ran out, I opened [`agent-supervisor#161`](https://github.com/SebastienElet/agent-supervisor/issues/161) for an ordered fallback list in `workflows.toml` ([PR #163](https://github.com/SebastienElet/agent-supervisor/pull/163)), later paired with shared pool capacity caps and an outage circuit breaker ([PR #185](https://github.com/SebastienElet/agent-supervisor/pull/185)).

## Rough edges to plan around

If you bring `agy` into an existing repository, two discovery limits are easy to miss. Antigravity truncates any single rule file over [24,000 bytes](https://antigravity.google/docs/rules), which caps my shared `AGENTS.md` ([ADR-024](https://github.com/SebastienElet/dotfiles/blob/main/docs/adr/024-instructions-ia-versionnees.md)). It also scans `rules/` and `skills/` only one level deep and does [not load rules from subfolders below the workspace folder](https://antigravity.google/docs/customization-discovery).

Automation adds small per-harness differences too: `agy` expects `/<skill>` for entry skills while Codex expects `$<skill>`, so `agent-supervisor` translates the invocation per harness ([`agent-supervisor` README](https://github.com/SebastienElet/agent-supervisor/blob/main/README.md#workflow-entry-skills-entry_skill--entry_skill_args)).
