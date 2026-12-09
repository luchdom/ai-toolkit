# QA review report

Use one report. Omit optional sections when they add no information.

```markdown
# QA review of <target title>

> **<Overall verdict>.** <Why in one sentence.>
> <Target, reviewed revision, and requirement source links>

## What changes

<Purpose, relevant behavior, and expected result.>

## Findings

### <Priority and ID> <Concern>

<Realistic trigger, impact, confidence, and evidence links.>
**<Action verdict>.** <Fix, check, decision, reply, or reason the issue is settled.>

## Requirements and checks

| Required outcome | Status | Evidence |
| --- | --- | --- |
| <requirement and source link> | <Met, Partial, Not met, or Not checked> | <code, test, or design evidence and finding ID> |

<Relevant checks, tested revision, results, and coverage.>

## Evidence limits

<Unverified claims or missing sources and which conclusions they affect.>

## Next action

<Most useful action and its owner or dependency, when known.>

<details>
<summary>Review record</summary>

<Scope, source reads and versions, independent discussion states, rules consulted, and diagram rendering status if applicable.>

</details>
```

Use the [evidence guide](evidence-and-traceability.md) for requirements and the overall verdict. Put blockers first. Give each actionable topic an [action verdict](../../issue-verdict/SKILL.md), including a requested concern the evidence settles. Refer to the relevant finding or question from its requirement row.

For a saved report, honor the requested filename or use `<date>-<target>-qa-review.md` within the selected destination. Use a safe target slug and a numbered name for a distinct collision. Link the report from the reply and surface the verdict, next action, and evidence gaps that can change it.
