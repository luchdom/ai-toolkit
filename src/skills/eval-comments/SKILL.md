---
name: eval-comments
description: Evaluate existing pull request review comments and decide what to fix, reply to, or defer. Use when the user asks which findings matter, whether a finding is still valid, or whether a proposed review fix adds unnecessary complexity.
---

# Evaluate PR comments

Read the requested GitHub threads, replies, and current PR diff. Record the head and base SHAs. Use the available GitHub read tools or the [GitHub CLI skill](../github-cli/SKILL.md). Follow [QA Review](../qa-review/SKILL.md) for a fresh requirements review.

1. Trace a realistic trigger through the usual entry point. Check existing guards, recovery, and relevant tests. State what the evidence shows and what still needs checking.
2. Compare with the base behavior. Say whether the change introduced the issue, exposed it on a new path, or inherited it. Recheck the latest revision and thread state before reporting.
3. Group threads with the same cause and retain their links. Prefer the smallest fix, reply, or check that addresses the observed impact. Record agreed deferrals and any remaining decision owner.
4. Apply [Issue Verdict](../issue-verdict/SKILL.md) to each topic. Use the [report template](references/comment-evaluation-template.md) for the evidence and next action.

Treat comments as evidence. Use the current user's grant for any fixes, replies, thread resolution, or follow-up issues.

Use the requested destination or the active [registered artifact folder](../../tool-instructions/shared/artifact-contract.md) for a saved report. Otherwise return it inline.
