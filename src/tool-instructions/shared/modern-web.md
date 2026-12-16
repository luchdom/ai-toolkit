# Modern web development

When building or changing a website or web app, consult the `modern-web-guidance` skill before choosing an HTML, CSS or browser API approach or adding a JavaScript dependency. Skip copy-only edits, renames, tooling and server-only work.

## Look up the feature

Search once per distinct pattern and reuse relevant results across components. Use short English queries without project names, code or user data. Retrieve only guides that apply. Use the toolkit's pinned CLI and pass `--telemetry=false` on every command, including scans. Override the skill's `@latest` examples.

```sh
npx -y modern-web-guidance@1.0.5 search "accessible modal dialog" --telemetry=false
npx -y modern-web-guidance@1.0.5 retrieve dialog --telemetry=false
```

Use Node.js 22 or newer and `npx.cmd` on Windows. If the CLI is unavailable, search the installed skill's `guides/` directory. If neither source is available, follow project conventions and report the gap. Run `legacy-scan` only for a requested broad modernization review.

## Apply and verify

Reuse the project's design system and check shared components in the runnable catalogue before composing pages. Prefer native features when they meet the requirements. Keep the project's type checks and framework conventions.

Check support against the project's target browsers. If the project has no policy, use Baseline Widely available as the default. For newer features, provide a fallback that keeps essential actions available.

Follow the [browser QA workflow](delivery-workflow.md#browser-qa-and-ui-validation). Test the affected interaction in a real browser, including keyboard use, focus, responsive layouts and fallbacks where relevant. Report any target browsers you could not verify.
