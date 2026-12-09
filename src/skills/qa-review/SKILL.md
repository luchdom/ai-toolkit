---
name: qa-review
description: Review a pull request, Linear issue, Notion wiki page, or repository document against requirements, repository rules, and current evidence. Use for a requirements or readiness assessment. Use qa-verification to run builds, tests, or behavior checks.
---

# QA review

Give a read-only assessment with an overall verdict, evidence, and the next action. Use [Eval Comments](../eval-comments/SKILL.md) for existing PR findings and [Tech Summary](../tech-summary/SKILL.md) for a neutral explanation. Follow the [delivery quality gates](../spec-driven-delivery/references/quality-gates.md) for assigned runtime QA or independent delivery review.

1. Identify the review target and owning requirements. Use the [PR and Linear guide](references/pr-linear-review.md) or the [document guide](references/document-review.md). Use [Repo Discovery](../repo-discovery/SKILL.md) for applicable rules and nearby precedents.
2. Trace each important requirement to current code, test, or document evidence. Read the [evidence guide](references/evidence-and-traceability.md) for conflicts, freshness, and verdicts.
3. Explain what the work changes. When a diagram would help, use the embedded mode of [Tech Summary](../tech-summary/SKILL.md) with the current sources, conflicts, and access limits. Check the result against the primary evidence.
4. Refresh the target, discussions, and relevant sources before reporting. Reassess changed or unsupported findings and link any existing threads.
5. Write the [review report](references/review-template.md). Apply [Issue Verdict](../issue-verdict/SKILL.md) to actionable topics. Label any separately requested [executable QA](../qa-verification/SKILL.md) results with their commands and tested revision.

Return the review inline unless a file is requested or belongs in the active [registered artifact folder](../../tool-instructions/shared/artifact-contract.md). Follow [Publish-Ready Communications](../publish-ready-communications/SKILL.md) when preparing a review for a shared audience.
