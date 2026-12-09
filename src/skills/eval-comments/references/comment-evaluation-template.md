# PR comment evaluation template

Use one row per cause. Include the related threads, a concrete trigger and result, and the strongest evidence.

```markdown
# PR comment evaluation

[<PR title and number>](<link>) · Head <SHA> · Base <SHA>

<What needs attention and why.>

| Topic | Trigger and impact | Evidence | Verdict | Action |
| --- | --- | --- | --- | --- |
| <topic and thread links> | <realistic trigger and result> | <base comparison, observed result or inference, and source links> | <Needs work, Reply only, or No action needed> | <smallest fix, check, reply, or agreed follow-up> |

## Next action

<Specific action and any checks, replies, or decisions that affect it.>
```

For example, a thread reports that retrying an import can create two records. If the current head reuses the same request ID and a test covers the retry, confirm the base behavior and head result. Use **Reply only** while the thread still needs that evidence.
