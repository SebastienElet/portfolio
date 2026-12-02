+++
title = "Keeping ADRs current for coding agents"
description = "What a small ADR benchmark tells me about reading cost, structural checks and keeping decisions current."
date = 2026-12-01
draft = true
authors = ["Sébastien Elet"]

[taxonomies]
tags = ["Engineering", "Coding agents"]
+++

I want an architecture decision record (ADR) to tell a coding agent which decision applies and why. Stale records can send it in the wrong direction: [the report behind Matt Pocock's ADR lifecycle change](https://github.com/mattpocock/skills/pull/1507) describes an agent reasoning from an outdated ADR. Recording the choice leaves a maintenance problem.

## What I measured

The measurements here come from my unpublished local report, *Quel format d’ADR pour des agents de code ?*, dated 1 December 2026, sections (a)–(d). I rendered an entirely invented corpus of 20 decisions and 20 rules in six formats. The benchmark tested rule retrieval and ADR validation, not changes to a working application.

Full reads cost the following, measured with [tiktoken 0.12.0](https://raw.githubusercontent.com/openai/tiktoken/0.12.0/README.md), encoding `o200k_base`, including file paths:

| Format in the study | Full-corpus tokens |
| --- | ---: |
| Minimal: one Markdown file per slug, structured YAML rules | 2,726 |
| Nygard, with slug-based filenames | 2,332 |
| MADR 4, full 4.0.0 template | 4,205 |
| Enriched Y-statement | 2,445 |
| Maximal: a folder and three files per decision | 3,514 |
| Sequential: Nygard body, numbered filenames | 2,388 |

Minimal cost 17% more tokens than Nygard. A generated index plus relevant active decisions saved 51.3% against minimal's full read, with the index charged on every question. That selection used exact synthetic metadata; it did not measure an agent's search ability. These lexical counts are a reading-cost proxy, not the service's complete input bill.

## Structure needs checks

With the experimental validators, minimal and maximal each detected 7/12 (58.3%) applicable planted defects. Those results belong to the format **and its checks**. The prose profiles received fewer checks, so this is not a causal comparison of Markdown templates. Without the experimental checks, no CI detection was observed.

The structured validator caught duplicate active rule keys, broken replacement links and missing confirmation files. It missed incompatible rules with different keys. A confirmation file's existence did not prove that its check ran or that the application respected the rule.

In the agent runs, minimal, Nygard and MADR 4 each scored 16/16, with 100% precision and recall. The runs used codex-cli 0.172.0, requested model `gpt-6.2-sol`, effort `low`. Y and maximal timed out at 180s and remain unscored; sequential was not launched because the usage observation was incomplete.

One run per format, one model and three formats without a usable reply cannot establish relative correctness. The corpus was small, short and repetitive, with one rule per decision. Full MADR included optional sections; the structured formats had richer validators. I cannot infer that format makes no difference to understanding.

## Different jobs need different artifacts

[log4brains](https://raw.githubusercontent.com/thomvaill/log4brains/v1.1.0/README.md) documents Git-managed Markdown ADRs, an interactive CLI, preview, a searchable static site and a timeline. Its customizable template defaults to MADR without imposing structure or numbering. I did not install or test it in this study.

[Olaf Zimmermann's Y-statement](https://www.ozimmer.ch/practices/2020/04/27/ArchitectureDecisionMaking.html) compresses context, concern, choice, neglected alternatives, benefits and accepted downsides. It has variants; the status and references in my benchmark were additions, not requirements of the form.

[AGENTS.md](https://agents.md/) is ordinary Markdown without required fields, now governed by the Agentic AI Foundation under the Linux Foundation. I would use it to direct an agent to relevant decisions, without treating instructions as technically enforced rules.

pstack's [`/why`](https://github.com/cursor/plugins/blob/43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9/pstack/skills/why/SKILL.md) asks the agent to reconstruct the rationale from commits and PR discussions, cite the authors, distinguish its own inferences and flag gaps in the record. Its [`/show-me-your-work`](https://github.com/cursor/plugins/blob/43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9/pstack/skills/show-me-your-work/SKILL.md) specifies an append-only `decisions.tsv` or `.audit/<task-slug>.tsv`: time, phase, decision, reason, evidence and result. It is local by default. These cover rationale retrieval and a task decision trail; I found no ADR format or lifecycle in that version.

## I would edit the existing ADR

[Matt Pocock argues that ADRs help agents avoid revisiting explored approaches](https://x.com/mattpocockuk/status/2123860812607758629). His [lightweight format](https://github.com/mattpocock/skills/blob/8755a4c96542ff9da36645553da16948ca9f77f1/skills/engineering/domain-modeling/ADR-FORMAT.md) uses sequential `0001-slug.md` files in `docs/adr/`; a paragraph can suffice.

[PR #1507, merged on 30 November 2026](https://github.com/mattpocock/skills/pull/1507), makes the lifecycle explicit: code is the source of truth for what the application does; an ADR adds why. When the code moves on, write a new ADR, put the dropped approach in Considered Options and delete the old ADR, retaining history in Git. It also removes Status because it went stale and deletes ADRs that fail the hard-to-reverse, surprising, real-trade-off test.

My choice differs: when an ADR becomes outdated, I edit it in place. I do not create a replacement ADR or delete the existing one. The study contains replacement chains; it did not compare these maintenance policies. Its proposed amendments also favor linked new decisions, which I am not adopting here.

I retain the report's amended minimal format as a conditional engineering compromise: stable slugs, structured rules and protected checks, without a mandatory management tool or per-decision folder. Governance and migration still need design; the proposed amendments were not measured as a complete additional format. For a reasoning archive read in full, Nygard was cheaper here. For my use, I would pay the measured overhead for explicit rules while keeping the existing decision current.
