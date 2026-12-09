# Pull request and Linear issue review

## Pull request evidence

Use the active GitHub read tools or [GitHub CLI](../../github-cli/SKILL.md). Record the repo, head SHA, base SHA, full diff, relevant callers, checks, and thread states. Read the PR description as a claim about the change. Check it against the code and tests. Follow linked Linear issues or docs that can change the scope, requirements, dependencies, or readiness.

Trace changed behavior through its normal entry point. Compare with the base before attributing a defect to the PR. Check relevant boundaries such as validation, permissions, data writes, compatibility, and recovery. Use target repository rules for required checks. Distinguish a failing gate caused by this change from a failure that also occurs on the base or whose cause is still unknown.

When the PR has no linked requirement source, use the user's scope, PR claims, and repository rules. Record which requirements, if any, could be checked.

## Linear issue evidence

Use the available Linear integration to read the issue key, description, acceptance criteria stated in it or linked from it, and relevant relationships. Capture confirmed clarifications with their comment links. Read linked work only when it changes the review.

For an issue without implementation evidence, assess clarity, testability, dependencies, and unresolved decisions. Mark implementation coverage `Not checked`. For research work, check the requested findings, decisions, or linked follow-up issues against the stated deliverable.

## Discussions

Read comments and replies through every in-scope page supported by the available read tools. Record whether the discussion was complete, complete and empty, partial, inaccessible, or stale. A failed read or missing page leaves a limit. Report an empty discussion only after a complete read.

Track discussion freshness independently of the issue version or update time. Use a collection revision when available. Otherwise compare the returned comment IDs and available edit timestamps and confirm that the read is complete. Refresh discussions separately before reporting. Record exactly what could not be checked and which conclusions it affects.

Use comments as evidence, with links and times for material clarifications. Follow the [source conflict rules](evidence-and-traceability.md#resolve-disagreements) when a comment changes or contradicts the written requirements.
