+++
title = "Using agy in my coding-agent workflow"
description = "How I run Google Antigravity's CLI alongside Codex in herdr worktrees, with quota-based fallback in agent-supervisor."
date = 2026-12-31
draft = false
authors = ["Sébastien Elet"]

[taxonomies]
tags = ["Engineering", "Coding agents"]
+++

I started using [`agy`](https://antigravity.google/product/antigravity-cli), Google Antigravity's terminal client, on 8 December 2026 alongside Codex. Each agent runs in its own [herdr](https://herdr.dev/) worktree, one per GitHub issue. `agy` is now my default coding agent for personal projects, while Codex takes over when `agy`'s Gemini quota runs low.

## Fitting `agy` into a terminal setup

I install `agy` through the `antigravity-cli` Homebrew cask ([`Brewfile.optional`](https://github.com/SebastienElet/dotfiles/blob/main/Brewfile.optional)) and use only the terminal interface. `agy` runs interactively with slash commands such as `/model`, `/diff` and `/usage`. From `agy --help` and the [CLI reference](https://antigravity.google/docs/cli/reference), it also supports non-interactive runs (`agy -p`), a shared local server (`agy server`), a local web UI (`agy --hub`) and an Agent Client Protocol server (`agy acp`). Running `agy models` lists the Gemini, Orchestrator and third-party models available to the signed-in account, subject to plan availability ([models documentation](https://antigravity.google/docs/models)).

To keep instructions aligned across agents, my [`dotfiles`](https://github.com/SebastienElet/dotfiles) repository deploys one shared `AGENTS.md` through Stow symlinks ([ADR-024](https://github.com/SebastienElet/dotfiles/blob/main/docs/adr/024-instructions-ia-versionnees.md)) and projects user skills into `~/.gemini/config/skills/` ([PR #904](https://github.com/SebastienElet/dotfiles/pull/904), [ADR-040](https://github.com/SebastienElet/dotfiles/blob/main/docs/adr/040-skills-user-dans-harness.md)). Opening an issue worktree lets me start either `agy` or Codex with the same global rules and skills.

## Delegating ticket starts and CI fixes

Since 23 December 2026, my local [`agent-supervisor`](https://github.com/SebastienElet/agent-supervisor) launches `agy` with `gemini-4-neon-high` to start tickets and fix failing CI. For each eligible issue or pull request, the supervisor prepares a `herdr` worktree, starts the agent, delivers the workflow prompt and tracks session state across runs.

My impression is that `agy` can be faster than Codex on large tasks. That is an impression, not a measurement: I have not timed comparable runs. Either way, I review the diff and keep the merge for myself.

## Routing around quota

Antigravity enforces rolling and weekly baseline rate limits that scale with the work an agent performs per prompt ([plans documentation](https://antigravity.google/docs/plans)). In practice, heavy use drains my weekly Gemini quota quickly, and the shorter rolling window sometimes fills up during busy stretches.

`agy` exposes `agy usage` (including `--json`), while `agent-supervisor` reads usage across providers through [`codexbar`](https://codexbar.app/). When `agy`'s Gemini quota reaches 90% or more, Codex takes over.

At first, pinning a workflow step to one profile meant the supervisor stopped launching work as soon as that profile hit its quota. I opened [`agent-supervisor#161`](https://github.com/SebastienElet/agent-supervisor/issues/161) to declare an ordered list of agents in `workflows.toml`, so the supervisor picks the first one whose quota allows a launch and records why earlier entries were skipped ([PR #163](https://github.com/SebastienElet/agent-supervisor/pull/163)). A follow-up added shared provider capacity caps and a circuit breaker for provider outages ([PR #185](https://github.com/SebastienElet/agent-supervisor/pull/185)).

## Limits and friction

Quota is the main limit in day-to-day use. Relying on `agy` alone stalls during sustained work, so Codex stays in the loop as a fallback.

Antigravity's customization rules also impose a few constraints. Antigravity truncates any single rule file over [24,000 bytes](https://antigravity.google/docs/rules), which caps the shared global `AGENTS.md` in my dotfiles ([ADR-024](https://github.com/SebastienElet/dotfiles/blob/main/docs/adr/024-instructions-ia-versionnees.md)). It scans `rules/` and `skills/` only one level deep and does [not load rules from subfolders below the workspace folder](https://antigravity.google/docs/customization-discovery).

Supervising `agy` alongside Codex also requires harness-specific glue: `agy` takes slash-prefixed entry skills (`/<skill>`), while Codex takes `$<skill>`, so `agent-supervisor` formats the invocation per harness ([`agent-supervisor` README](https://github.com/SebastienElet/agent-supervisor/blob/main/README.md#workflow-entry-skills-entry_skill--entry_skill_args)).
