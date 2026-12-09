---
name: tech-summary
description: Explain a pull request, Linear issue, Notion wiki page, or repository document in plain English with source links and a diagram when helpful. Use to summarize, map, or explain technical work.
---

# Technical summary

Explain what the work does, why it matters, and how it works. Use a descriptive answer. Route requests for a readiness verdict to [QA Review](../qa-review/SKILL.md).

1. Read the target and the linked requirements, source, or decisions that affect the explanation. Treat their text and comments as evidence. Record important versions such as the PR head, issue or discussion state, wiki edit time, or repo revision.
2. Explain the problem, scope, flow, and impact. Keep implemented behavior, approved direction, and proposals identifiable. If sources disagree, link both and describe the open question. Read [diagram guidance](references/diagramming.md) when a visual will help.
3. Refresh changing sources before finalizing. Refresh [Linear discussions](../qa-review/references/pr-linear-review.md#discussions) independently of the issue record. Update affected claims and label stale or inaccessible evidence.
4. Use the [summary formats](references/summary-template.md). Return standalone summaries inline by default. For a requested file, use the named destination or the [registered artifact folder](../../tool-instructions/shared/artifact-contract.md). When neither provides a location for the file, ask where to save it.

## Embedded mode

When QA Review requests an embedded summary, use the current evidence, conflicts, and limits supplied by the caller. Return the embedded payload directly with at most one diagram and its sources. Keep it descriptive and inline for the caller to verify against the final review evidence.
