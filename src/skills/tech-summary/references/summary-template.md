# Technical summary formats

## Standalone

Keep the explanation short enough to read alongside the source. Include what changes and why, and use the relevant sections below.

```markdown
# Technical summary of <target>

<What changes and why, with links to the target and requirements.>

## How it works

<Small source-backed diagram or explanation of the flow.>

## Impact

<Supported before and after behavior, affected users or systems, and any documented rollout or alternatives.>

## Open questions

<Important conflicts, inferences, or evidence gaps and what they affect.>

<details>
<summary>Sources checked</summary>

<Source links, initial and final versions, discussion completeness, and rendering result if applicable.>

</details>
```

For a requested file, use the selected filename or `<date>-<target>-tech-summary.md` with a safe target slug. Use a numbered name for a distinct collision.

## Embedded return-only

Return a small payload for the review. Keep any optional section empty when the evidence does not support it.

```yaml
mode: "embedded-return-only"
what: ["<what changes>"]
why: ["<why it matters and requirement link>"]
how:
  steps: ["<source-backed step>"]
impact: ["<affected party and supported outcome>"]
diagrams:
  - question: "<what the diagram explains>"
    mermaid: |-
      <diagram>
    sources: ["<source link>"]
    rendering: "<Verified locally or Not checked>"
unknowns: ["<material conflict or evidence limit>"]
record:
  target: "<PR, Linear issue, or document identity and link>"
  sources: ["<source link and relevant version or freshness>"]
```

Return the payload directly. QA Review owns the report and any file it saves.
