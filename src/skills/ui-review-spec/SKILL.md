---
name: ui-review-spec
description: Produce an implementer-ready UI design spec or a post-build rendered design-conformance review using binding repository design sources. Use for frontend/UI design gates after a workflow has a registered artifact folder.
---

# UI Review Spec

Turn current-product evidence into the registered workflow's design specification or design-conformance review. The implementer owns the design specification. The independent QA Engineer owns the rendered design conformance review. The caller selects the operation and controls advancement.

## Workflow

1. Read `AGENTS.md`, the registered plan, approved design, implementation manifest when present, `../spec-driven-delivery/references/design-gates.md`, and the smallest relevant product/design docs set.
2. Identify binding design sources: issue-tied design artifacts or frozen references, then repository design-system docs, theme/tokens, component catalog, and established feature patterns.
3. Inspect the affected screen in a real browser using the [browser verification guidance](../../tool-instructions/shared/delivery-workflow.md#browser-qa-and-ui-validation). Use screenshots as supporting evidence. If interactive inspection is unavailable, state the limitation.
4. For an initial or implementation-time design specification, find existing components and design-system patterns before proposing changes. Prefer repository components, then approved library primitives, then justified new components. Write a new dated artifact with supersession notes instead of overwriting prior design evidence.
5. For a design conformance review, inspect the exact implementation identity and compare representative routes, states, themes, content, and mobile/desktop viewports with every binding source. Do not pass runnable UI without real rendered evidence.
6. Cover responsive behavior, accessibility, keyboard/focus, loading, empty, error, success, disabled, and validation states where relevant.
7. Write `<date>-<slug>-design.md` using [spec-template.md](./references/spec-template.md), or `<date>-<slug>-design-review.md` using [design-review-template.md](./references/design-review-template.md), in the exact `artifactFolder` recorded by the active work descriptor/registry. If the base name exists, preserve the terminal artifact type and insert deterministic `--02`, `--03`, and later sequences before `-design.md` or `-design-review.md`; never overwrite prior evidence.

Use the [artifact contract](../../tool-instructions/shared/artifact-contract.md). Ask the caller to register the work before writing when required.

Do not implement, perform code review, replace runtime QA, advance stages, or resolve a material product decision without the caller's clarification policy. Cite exact paths/tools and tie every recommendation or finding to the user goal, binding design sources, and observed rendered behavior.

Read [ui-audit-checklist.md](./references/ui-audit-checklist.md) for review coverage and [component-selection.md](./references/component-selection.md) for component choice.
