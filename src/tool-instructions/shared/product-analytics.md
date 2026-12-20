# Product analytics tracking

When you build or change a user-facing flow, check its analytics tracking in the same change. This covers new screens, buttons, links, forms, and journey steps. Skip copy-only edits, renames, tooling, and server-only work. Read the project's analytics doc first and follow its event names and conventions.

For PostHog, use `$posthog` to load the relevant official skill before implementing or verifying event tracking.

## Track calls to action and every journey start

- Tag every call to action that starts or advances a journey. Use one click event, such as `cta_clicked`, with a stable `cta` name from a fixed list and the screen where the button sits. A button whose success already sends its own event can skip the click event.
- Every way to start the main journey sends the start event, including samples, demos, templates, and imports. Add a property such as `sample: true` so funnels can include or exclude them.
- Each journey step sends an event, including the first save. Check the funnel for gaps between steps.
- Keep the campaign source, such as `utm_source`, on the events so funnels can be split by acquisition channel.

## Send context with every event

Once the main object exists (an exchange, order, project, or booking), every event inside it carries the same context. Build that context with one pure helper that has unit tests, and pass it through the existing tracking calls.

- Identify the object with a one-way key, such as a short hash of its ID. Never send the raw ID when it appears in private URLs.
- Add each setting to the context as soon as the user defines it, for example the date, days until the date, the amount, and the currency.
- Add counts and state, such as the number of people, groups, items, and rules, and whether the main action is done.
- Item events (add, edit, remove, import) describe the item that changed. Send flags for its filled fields, and its text only under the rule below.
- Rule and setting events send the state after the change.

## Personal data

- By default, send counts, booleans, enums, dates, and amounts. Ask the owner before you send names, free text, or data about third parties such as participants or invitees. Explain the privacy-law impact, such as LGPD or GDPR, and where the analytics provider processes the data.
- When the owner approves, record the decision and its date in the project's analytics doc. Update the privacy policy in the same change, and note that deletion requests must include the analytics provider.
- Never send passwords, tokens, secret or private links, payment data, or results that are meant to stay secret.
- Validate every property on the server against an allowlist that checks type, enum, and maximum length. Drop unknown fields. Keep the request body size bounded.

## Verify

- Add unit tests for the context helper and the server validation.
- After deploy, click through the changed flow in a real browser. Then query the analytics tool to confirm the events arrived with the expected names and properties, for example through the PostHog MCP or SQL. Report anything you could not verify.
- Update the project's analytics doc with the event table, the properties, the call-to-action list, and an example funnel.
