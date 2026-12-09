# Delivery workflow

Use the entry and stopping point the user requested.

| Request | Route and stopping point |
| --- | --- |
| Create a plan | Run [Spec-driven Delivery](../../skills/spec-driven-delivery/SKILL.md) `plan` and return control. |
| Run a named stage or continue a manual delivery | Run the requested or next applicable stage. Check its prerequisites and return control. |
| Fix a problem | Use Goal to Delivery for scoped working-tree changes and local checks. |
| Fix a problem and open a pull request | Use Goal to Delivery, complete the required checks, and stop at the pull request. |
| Run Goal to Delivery | Use [Goal to Delivery](../../skills/goal-to-delivery/SKILL.md) for one selected goal. |
| Assess requirements or readiness for a PR, Linear issue, or technical document | Use [QA Review](../../skills/qa-review/SKILL.md). |
| Evaluate existing PR comments or decide what to do about a finding | Use [Eval Comments](../../skills/eval-comments/SKILL.md) for threads and [Issue Verdict](../../skills/issue-verdict/SKILL.md) for a specific concern. |
| Explain technical work | Use [Tech Summary](../../skills/tech-summary/SKILL.md). |
| Prepare content for a shared audience | Use [Publish-Ready Communications](../../skills/publish-ready-communications/SKILL.md) with the destination's writing rules. |
| Decide which session learnings to keep | Use [Session Learning Review](../../skills/session-learning-review/SKILL.md). |

The [stage order](../../skills/spec-driven-delivery/references/delivery-stages.md) defines the prerequisites. Follow the repository's commands and stricter rules. Protect unrelated changes.

An external runner selects the work and manages scheduling, decisions, and issue state. It supplies a verified assignment and the allowed actions for that run. The toolkit reports the result for the assigned work.

- Save plans and evidence using the [artifact contract](artifact-contract.md).
- Check the [completion boundaries](completion-boundaries.md) before publishing.
- Follow the [worktree policy](worktrees.md) when creating, resuming, or removing a linked Git worktree.

## Browser QA and UI validation

Run the repository's browser checks when they apply. Use Playwright CLI or Playwright MCP for user flows and repeatable interaction checks. Use Chrome DevTools CLI for inspecting rendered layouts, accessibility snapshots, console output, network requests, and performance. Choose an available browser tool that covers the check and follow any tool requirement in the project instructions.

For local checks with Chrome DevTools CLI, use an isolated session and set `--workspace` to the directories needed for file tools. Record the tool, exact implementation, routes, states, and viewports. Follow the [design gates](../../skills/spec-driven-delivery/references/design-gates.md) for rendered conformance and [$qa-verification](../../skills/qa-verification/SKILL.md) for runtime behavior.
