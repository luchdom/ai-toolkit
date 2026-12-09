---
name: issue-verdict
description: Give an evidence-backed action verdict for a Linear issue, QA question, or pull request finding. Use when the user wants to know what to fix, reply to, or close out.
---

# Give an issue verdict

Name the concern, what you checked, and why it matters. Trace a realistic path and check whether existing guards, error handling, or recovery address the impact. Compare with the PR base when it changes attribution. Link the evidence and state any inference or missing check that could affect the decision.

End each topic with one action verdict.

- **Needs work.** Give the smallest justified fix, check, or decision and say whether it belongs in this change or a follow-up.
- **Reply only.** Share the verified result or settled decision with the open thread. A verified fix with an unanswered thread fits here.
- **No action needed.** Explain the evidence that settles the issue when no reply or further work is due.

A test result supports a verdict. Reserve blocking priority for a demonstrated requirement or impact that must be resolved before proceeding. For follow-up, check the current revision and any open thread, required check, approval, or deferral that affects the next action.

When called by another skill, use the same label and action in its report and reply. Follow the user's active authorization for any writes.
