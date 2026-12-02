+++
title = "Keeping ADRs current for coding agents"
description = "How I would keep ADRs short, findable and current for coding agents."
date = 2026-12-01
draft = false
authors = ["Sébastien Elet"]

[taxonomies]
tags = ["Engineering", "Coding agents"]
+++

[Matt Pocock argues that ADRs help coding agents avoid recommending approaches already explored](https://x.com/mattpocockuk/status/2123860812607758629). That is what I want from an architecture decision record: enough context to understand why a choice was made, and a clear statement of the decision that applies now.

## Keep the record small

[Michael Nygard's ADR template](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) records a decision's context, status and consequences in a short text file. [Olaf Zimmermann's Y-statements](https://www.ozimmer.ch/practices/2020/04/27/ArchitectureDecisionMaking.html) offer another compact form: context, concern, choice, rejected alternatives, benefits and accepted downsides.

I would keep a short account of the constraint, the choice and the trade-off. I would include rejected options when their rejection is worth remembering.

Markdown and YAML can coexist: [MADR 4's template](https://github.com/adr/madr/blob/4.0.0/template/adr-template.md) puts optional YAML metadata above the Markdown body. I would keep context, alternatives and rationale in prose, and add YAML only when a tool needs fields such as a rule identifier, scope or check path. I would define and validate a schema for those fields; valid YAML alone would not prove that the implementation follows the rule.

Tooling is a separate choice. [log4brains](https://raw.githubusercontent.com/thomvaill/log4brains/v1.1.0/README.md) publishes Git-managed Markdown ADRs as a searchable static site. Its customizable template defaults to MADR, without imposing a Markdown structure or numbering scheme. I would start with the files and add a publishing tool when I need it.

## Keep the decision current

[Pocock's lightweight format](https://github.com/mattpocock/skills/blob/8755a4c96542ff9da36645553da16948ca9f77f1/skills/engineering/domain-modeling/ADR-FORMAT.md) can be as short as a paragraph. It reserves ADRs for choices that are costly to reverse, surprising without context and based on a real trade-off.

[His lifecycle guidance](https://github.com/mattpocock/skills/pull/1507) says to write a new ADR when the decision changes, explain the dropped approach in Considered Options and delete the old ADR, leaving its history in Git. It also removes the optional Status field because it went stale.

My choice differs: I edit the existing ADR in place. I do not create a replacement record or delete the old one. I want the file an agent opens to describe the current decision, with its reasons updated alongside it.

## Connect the record to the work

I would use [AGENTS.md](https://agents.md/) to point to the relevant ADRs and explain when to read them. That keeps navigation separate from the decisions themselves.

pstack's [`/why`](https://github.com/cursor/plugins/blob/43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9/pstack/skills/why/SKILL.md) asks agents to read commits and PR discussions, cite the authors and distinguish inference from evidence. Its [`/show-me-your-work`](https://github.com/cursor/plugins/blob/43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9/pstack/skills/show-me-your-work/SKILL.md) prescribes an append-only task journal, local by default, recording decisions, reasons, evidence and results. Neither defines an ADR format or lifecycle.

My default would be one Markdown file per decision, with a stable descriptive filename and short Context, Decision and Consequences sections. I would state each rule once and link to the check where the rule can be automated. The check should run in CI; the link alone is not evidence that the rule holds.
